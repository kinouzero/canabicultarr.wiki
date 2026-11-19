# Dependency security checks

Run `npm run audit` in `frontend`. It uses the standard npm audit report, including transitive dependencies. Moderate, high, and critical advisories fail the check. Low-severity advisories remain visible in the report.

The temporary Picomatch installation patch and audit exception were removed after GitHub withdrew [GHSA-fc5q-39xc-vjpf](https://github.com/advisories/GHSA-fc5q-39xc-vjpf). The lockfile keeps the selected upstream package version.
