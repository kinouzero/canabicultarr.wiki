# Dependency security checks

In `backend`, run `composer install` to synchronize local packages with the lockfile. Run `composer audit` to check installed versions and `composer audit --locked` to check the versions used for builds. CI checks the lockfile even when a developer's local installation differs.

CI also scans the checked-out files and documentation with Gitleaks before creating environment files. The scan redacts findings and uses the repository's `.gitleaks.toml` configuration. It covers the current checkout only.

Run `npm run audit` in `frontend`. It uses the standard npm audit report, including transitive dependencies. Moderate, high, and critical advisories fail the check. Low-severity advisories remain visible in the report.

The temporary Picomatch installation patch and audit exception were removed after GitHub withdrew [GHSA-fc5q-39xc-vjpf](https://github.com/advisories/GHSA-fc5q-39xc-vjpf). The lockfile keeps the selected upstream package version.
