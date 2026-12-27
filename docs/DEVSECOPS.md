# DevSecOps pipeline

Security checks run on every push to `main`, every pull request, and weekly.

| Check | Tool | Looks for | Blocks a merge? |
|---|---|---|---|
| Code | Semgrep | Unsafe code and configuration | Yes, on ERROR |
| Secrets | Gitleaks | Keys and tokens in the branch history | Yes |
| Dependencies | npm audit | Packages with known vulnerabilities | Yes, on high or critical |
| Dockerfiles | Trivy config | Unsafe settings such as running as root | Yes, on HIGH or CRITICAL |
| Images | Trivy image | Vulnerable packages inside the images | Yes, on HIGH or CRITICAL with a fix |
| Running app | OWASP ZAP (`security.yml`) | Missing headers and similar issues | Report only |

Dependabot opens weekly update pull requests for npm, Docker, and GitHub Actions.

## Results: 26 December 2026

| | Before | After |
|---|---|---|
| Vulnerable npm packages, frontend and tooling | 7 (3 critical, 1 high) | 0 |
| Vulnerable npm packages, API | 5 (1 critical, 2 high) | 0 |
| Semgrep ERROR findings | 1 | 0 |
| Trivy HIGH Dockerfile findings | 2 | 0 |
| Secrets in the `main` history | 0 | 0 |

All 123 Playwright tests passed on Chromium after the package updates, run locally
against MySQL 8.0.

## Image scan

The first image scan found 58 HIGH or CRITICAL entries, even though `npm audit` reported 0.
`npm audit` checks only the app's own packages. An image also holds Alpine and npm itself.

| Image | Found | Source | Fix |
|---|---|---|---|
| API | 25 | 22 in the `tar` package inside npm, 3 in Alpine packages | Remove npm after install, `apk upgrade` |
| Web | 33 (1 critical, in `brotli-libs`) | Alpine packages | `apk upgrade` |

The scan now blocks a merge on any HIGH or CRITICAL entry that has a fix.

## What changed

- **API packages:** updated `mysql2` (SQL injection advisory), `proxy-addr` (IP spoofing), `express`, `qs`, and `semver`.
- **Frontend tooling:** moved Vite from 5 to 6 and updated `shell-quote`, `source-map-js`, and others.
- **Containers:** both now run as a non-root user. nginx listens on 8080 inside the container; the site is still at `localhost:5173`.
- **Lockfile:** back in sync, so the web image uses `npm ci` for repeatable installs.

- **Database login:** the new `mysql2` refuses to log in to MySQL 8 without TLS by default.
  `DB_ALLOW_PUBLIC_KEY_RETRIEVAL=true` turns this on for local and CI databases only.

## Reviewed and accepted

- **`DB_ALLOW_PUBLIC_KEY_RETRIEVAL`:** without TLS, someone on the network path could recover the
  database password. Acceptable on one machine or a private Docker network. Use TLS anywhere else.
- **`server/src/db.js`, possible SQL injection:** the helper passes SQL and values separately to `mysql2`. Every route was checked and uses placeholders for user input.
- **`nginx.conf`, `$host` in the proxy header:** the API does not build links or make access decisions from the Host header.
- **Tokens on `gh-pages`:** test reports contain seven-day tokens for made-up users on a local test server.

## Limits

- Older workflows still use action tags rather than pinned commits.
- These tools find known patterns. They do not replace manual testing.
