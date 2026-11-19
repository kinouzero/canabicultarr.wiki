# Development and verification

The repository contains a Laravel 13 backend and a Vue 3/TypeScript frontend. PHP 8.5 and Node 26 are the configured runtimes. Composer and npm lockfiles pin dependencies; the application image supplies its PHP extensions. PostgreSQL 18 with TimescaleDB and Redis match the container configuration.

## Start a development environment

Prepare the shared root `.env` as described in [installation](https://github.com/kinouzero/canabicultarr/wiki/installation), then run:

```sh
sh scripts/bootstrap.sh --dev
docker compose -f compose.yaml -f compose.dev.yaml up --build --watch
```

Bootstrap creates `backend/.env` as a symlink to `../.env`; direct Composer/Artisan commands therefore use the same configuration. Do not replace it with another file. Commands that atomically update environment keys resolve the shared target.

This explicitly adds development dependencies, Vite and Compose Watch. Production uses `compose.yaml` alone and pulls the pinned GHCR image with compiled frontend assets. Rebuild dependency changes; do not expect a production runtime image to contain PHPUnit, Composer development packages or Node.

## Repository map

| Directory | Responsibility |
| --- | --- |
| `backend/app` | Requests, policies, services, jobs, models and commands |
| `backend/database` | Schema migrations, factories and seeders |
| `backend/routes` | Application routing |
| `backend/tests` | Domain, API, security and integration checks |
| `frontend/src/pages` | Complete screens grouped by domain |
| `frontend/src/components` | Reusable UI, feature sections and dialogs |
| `frontend/src/api` | Typed API clients and resource contracts |
| `frontend/src/lib` | Shared behavior, composables and utilities |
| `frontend/src/locales`, `frontend/src/styles` | Translations and shared presentation |
| `frontend/tests` | Unit and Playwright behavior/regression tests |
| `infrastructure/app` | Image, web server, process supervision and startup |
| `infrastructure/testing` | Isolated test container configuration |
| `scripts` | Bootstrap, focused infrastructure harnesses and import tooling |
| `docs` | User, operator and developer reference |

## Run focused checks

From `frontend`, use the package scripts:

```sh
npm ci
npm run typecheck
node --test tests/comment-template-variables.test.ts
npm run build
```

`npm run test:unit` runs all configured unit files; target one file during task iteration as shown above. Do not run `npm ci` over a workspace's externally managed dependency symlink; use its established dependency environment instead.

Run a specific backend test inside a development image with isolated settings:

```sh
docker compose -f compose.yaml -f compose.dev.yaml run --rm --no-deps \
  -e APP_ENV=testing -e DB_CONNECTION=sqlite -e DB_DATABASE=:memory: \
  -e SESSION_DRIVER=array -e CACHE_STORE=array -e QUEUE_CONNECTION=sync \
  app php vendor/bin/phpunit tests/Feature/LocationPlantsTest.php
```

Use `php vendor/bin/pint --test path/to/changed.php` for affected PHP files in that environment. Inspect PHPUnit configuration before adding test environment overrides. Tests that refresh a database must never target development or production data. PostgreSQL-specific provenance, concurrency and TimescaleDB checks require a separate disposable test database; SQLite cannot verify those semantics.

The browser harness `scripts/test-auth-e2e.sh` uses its own Compose project and disposable storage. It forwards arguments to Playwright, for example `sh scripts/test-auth-e2e.sh tests/e2e/email-change.spec.ts`. Inspect fixtures before selecting cases. Browser fixtures and provider fakes belong to test environments; real credentials and physical commands do not belong in routine checks.

## Code coverage

For an isolated PostgreSQL dashboard profile, set `DASHBOARD_SQL_PROFILE=1` while running `PlantDashboardTest::test_grouped_dashboard_handles_more_than_a_thousand_zones_without_per_group_sql_ranges`. The test retains its assertions and writes `/tmp/cana-dashboard-profile.json` inside the test container. It compares headers and cards with three samples per variant, JIT on/off and before/after `ANALYZE`, plus the slowest query's `EXPLAIN (ANALYZE, BUFFERS)` plan. Use only the disposable test database enforced by `Tests\TestCase`; profiling intentionally analyzes its tables. Copy the artifact out before removing the container. This flag has no application-runtime behavior.

Coverage complements passing behavior tests; it does not replace assertions or justify excluding difficult application code. Prioritize authorization, failure paths, concurrent updates and actual regressions. Do not add tests for exact spacing, colors or icon paths to raise the percentage.

PHP coverage requires PCOV or Xdebug in the test runtime. From `backend`, with the same isolated database/cache configuration used for tests:

```sh
composer test:coverage
```

This writes HTML, Clover XML and a native PHPUnit coverage artifact under `backend/coverage`. To combine SQLite and PostgreSQL runs of the **same source revision**, use the existing PHPUnit coverage library:

```sh
php vendor/bin/phpunit --coverage-php coverage/sqlite.cov
# Switch to a disposable PostgreSQL test database, then:
php vendor/bin/phpunit --coverage-php coverage/postgres.cov
php scripts/merge-coverage.php coverage/combined 94 coverage/sqlite.cov coverage/postgres.cov
```

The merge command fails below the supplied minimum line percentage. Only load native `.cov` files generated by trusted local/CI tests: they contain serialized PHP data. PCOV measures lines, not branches. CI enables PCOV, merges the two database runs, enforces a 94% line floor and retains the combined HTML/XML report for seven days.

For Chromium browser coverage, run from the repository root:

```sh
sh scripts/test-browser-coverage.sh
# Or select the directly affected scenarios:
sh scripts/test-browser-coverage.sh dashboard-disclosures.spec.ts
```

The wrapper builds source maps for tests, runs the isolated browser harness and writes `frontend/coverage/browser/index.html`, `coverage-summary.json` and `lcov.info`. Unloaded application chunks count as uncovered; vendor code, translation JSON and generated compiler helpers are outside the application-code report. The default full run exercises first-user activation before other flows create accounts. Coverage is opt-in and collects the standard Playwright page; explicitly created browser contexts or pages closed by a test are not captured by this fixture. Test failures still fail the command, even when coverage reports are produced. The reporter retains raw coverage after generation; use `APP_COVERAGE_APPEND=1` only to merge focused runs from the same build. A normal run resets that cache. Do not append after changing application source or rebuilding its chunks. CI retains this report and enforces a 90% V8 byte floor with `APP_COVERAGE_MIN_BYTES=90`; focused local runs have no minimum by default. These floors prevent regressions and should rise as meaningful coverage improves.

Monocart reports V8 byte coverage and source-map-derived statement/branch/line estimates. The native V8 line report also includes non-executable source text; its percentage differs from the executable-line estimate in `coverage-summary.json`. Compare like-for-like metrics and retain the report scope. `npm run test:unit:coverage` measures only modules imported by Node unit tests, not the entire Vue application.

Coverage outputs and test builds are ignored by Git and Docker. Source maps are enabled only with the generated acceptance stack's `APP_COVERAGE=1`; normal application images use `0` and do not publish them. Keep private coverage artifacts within the test environment.

## Continuous integration

`.github/workflows/ci.yml` runs the full backend suite against SQLite and PostgreSQL/TimescaleDB on separate runners. Four independent browser shards each use one worker and a disposable application/database; they exercise account activation before their assigned flows. PWA, packaged-runtime and development-proxy checks run separately. A preparation job downloads the locked Playwright Chromium build once and shares it as a tar archive, preserving executable permissions. All browser jobs restore that artifact and verify that Chromium can launch and capture a page. Linux dependencies are installed only if that check fails, avoiding redundant package updates on prepared runners; a second failed launch fails the job. The unused headless-shell download is omitted. The shards cover every browser case exactly once, apart from the necessary isolated activation bootstrap.

Native PHP and V8 coverage artifacts are merged after their respective jobs succeed. The combined reports retain the 94% executable PHP line floor and 90% browser byte floor, including unloaded application modules. Browser aggregation uses the source maps from the same revision/build; missing shard artifacts fail validation. Releases depend on both aggregate coverage gates and all other validation jobs. Local focused commands keep their existing sequential behavior. A workflow definition does not imply a published branch has passed it.

During development, run the smallest tests for the task and directly affected shared behavior. Use visual review for routine spacing/icon changes. Avoid full-suite repetition and tests that freeze cosmetic markup.

The frontend dependency audit fails CI for moderate or higher advisories and still displays low-severity findings. Quill 2.0.3 currently has the low-severity [HTML-export advisory GHSA-v3m3-f69x-jf25](https://github.com/advisories/GHSA-v3m3-f69x-jf25), with no patched release declared at the November 17, 2026 review. The application does not call `getSemanticHTML`: visual HTML is sanitized before Markdown conversion, and Markdown is sanitized again for display. Preserve both boundaries and the visual/advanced-Markdown XSS regressions when updating the editor. Do not downgrade to hide the audit finding.

## Conventions

Use existing components and typed clients, server-side policies and request validation. English is the source locale, with French translations; add user-facing strings to both locale files. Keep domain identifiers in English and timestamps in UTC. Preserve immutable event/movement history and use version checks for concurrent updates. Read [architecture](https://github.com/kinouzero/canabicultarr/wiki/architecture), [API](https://github.com/kinouzero/canabicultarr/wiki/api) and the repository's engineering instructions before changing cross-module behavior.

To rerun authentication/profile browser tests on a fresh isolated instance, set `AUTH_E2E_BOOTSTRAP=1` when passing explicit test files to `scripts/test-auth-e2e.sh`. This runs the initial activation phase first, just like the default full browser command. The harness removes its own disposable E2E database afterward; never point it at a normal instance.

Acceptance stacks are generated temporarily by `scripts/test-environment.py` from the production/development Compose files and `.env.example`. They do not read the private deployment `.env`. The harness exports the temporary configuration path to shared Docker test helpers and removes it on exit.

## Documentation submodule

`docs/` is the GitHub Wiki repository, included as a Git submodule. There is one documentation source and no copying workflow. The application pins a wiki commit so each application revision has reproducible documentation.

Clone the application with `git clone --recurse-submodules`. For an existing checkout, initialize the wiki with:

```sh
git submodule update --init --recursive
```

Edit the Markdown files and images directly in `docs/`, then commit them in the wiki repository and record its revision in the application:

```sh
git -C docs checkout master
git -C docs add .
git -C docs commit -m "Update handbook"
git add docs
```

Enable Git's native recursive push once per checkout:

```sh
git config push.recurseSubmodules on-demand
```

A subsequent application push publishes the committed wiki revision first. You can also push it explicitly with `git -C docs push origin master`. Uncommitted documentation is never published. To adopt newer pages edited on GitHub, run `git submodule update --remote -- docs`, review them and record the updated `docs` revision with the application change.

The wiki and application have independent Git histories. CI checks out the pinned documentation recursively; editing the wiki does not publish an application release or image.
