# Meridian Health — QA Automation & DevSecOps Portfolio

A complete healthcare demo application — React frontend, Express/MySQL backend — paired
with a from-scratch Playwright automation suite covering signup/login, telehealth
booking, pharmacy checkout, clinical trial matching, direct API/security testing, and
app-lifecycle behavior. Built end-to-end as a QA automation portfolio piece: not just
tests bolted onto someone else's app, but the app, the database schema, the API, and
the test suite all built and debugged together, including a real production bug (a
server crash under error conditions), a genuine CI-only Playwright/DOM race condition,
a real UX gap in browser navigation, and a real input-validation bug — all found,
root-caused, and either fixed with a regression test or documented along the way.

![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?logo=react&logoColor=white)
![Tailwind](https://img.shields.io/badge/Styling-Tailwind%20CSS-38BDF8?logo=tailwindcss&logoColor=white)
![Node](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL%208-4479A1?logo=mysql&logoColor=white)
![Playwright](https://img.shields.io/badge/E2E%20Tests-Playwright-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/Tests-TypeScript-3178C6?logo=typescript&logoColor=white)
![Allure](https://img.shields.io/badge/Reporting-Allure-FF6C37)
![Cypress](https://img.shields.io/badge/Also%20includes-Cypress%20example-17202C?logo=cypress&logoColor=white)
[![CI](https://github.com/REZAULKARIM2024/MeridianHealth-test-automation/actions/workflows/ci.yml/badge.svg)](https://github.com/REZAULKARIM2024/MeridianHealth-test-automation/actions/workflows/ci.yml)
[![DevSecOps](https://github.com/REZAULKARIM2024/MeridianHealth-test-automation/actions/workflows/devsecops.yml/badge.svg)](https://github.com/REZAULKARIM2024/MeridianHealth-test-automation/actions/workflows/devsecops.yml)
![Browsers](https://img.shields.io/badge/CI%20browsers-Chromium%20%7C%20Firefox%20%7C%20WebKit-2EAD33?logo=playwright&logoColor=white)
[![Allure report](https://img.shields.io/badge/Allure-live%20report-FF6C37)](https://rezaulkarim2024.github.io/MeridianHealth-test-automation/)
![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)
![License](https://img.shields.io/badge/License-Demo%2FPortfolio-lightgrey)

**Security results:** a DevSecOps pipeline checks every pull request. It took vulnerable npm
packages from **12 to 0**, and HIGH or CRITICAL container findings that have a fix from
**58 to 0**. See [DevSecOps Pipeline](#devsecops-pipeline).

**A 30-second look at the app** — signing up, booking a doctor's appointment, adding a
prescription item to the pharmacy cart, and getting matched to a clinical trial, live:

![Meridian Health demo](docs/screenshots/demo.gif)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Bulk Demo Data (Optional)](#bulk-demo-data-optional)
- [Project Structure](#project-structure)
- [Database Overview](#database-overview)
- [Testing](#testing)
- [Form Validation Report](#form-validation-report)
- [Test Reporting (Allure)](#test-reporting-allure)
- [CI/CD Pipeline](#cicd-pipeline)
- [Cross-Browser CI Matrix](#cross-browser-ci-matrix)
- [DevSecOps Pipeline](#devsecops-pipeline)
- [Selenium + Playwright](#selenium--playwright)
- [Performance Smoke (k6)](#performance-smoke-k6)
- [Docker Compose & Security Scan](#docker-compose--security-scan)
- [Test Automation Design Notes](#test-automation-design-notes)
- [Known Issues & QA Findings](#known-issues--qa-findings)
- [Roadmap](#roadmap)
- [License](#license)
- [Contact](#contact)

## Overview

Meridian Health is a small telehealth-style demo app: users sign up, book an
appointment with a doctor, order medicine from a pharmacy (with prescription-upload
gating on Rx items), and get matched to clinical trials by age and condition. Every
flow is backed by a real MySQL database through a real Express API — nothing is
mocked or stubbed, so the automation suite is exercising the same code path a real
user would hit.

The point of the project is the QA process as much as the app itself: **123 automated
Playwright tests across 13 spec files** — UI flows, direct API/security testing, and
app-lifecycle/browser-navigation behavior — driven through a Page Object Model,
running green in CI on every push. A real production bug, a real CI-only flake, a real
UX gap, and a real input-validation bug were all root-caused and fixed — with
regression tests checked in for each — rather than papered over (see
[Known Issues & QA Findings](#known-issues--qa-findings) and the standalone
[Form Validation Report](#form-validation-report)).

## Architecture

```mermaid
flowchart TB
    subgraph Client
        React["React 18 App (Vite)<br/>signup/login, book, pharmacy, trials"]
    end

    subgraph Backend["Node.js / Express API"]
        Routes["Routes<br/>auth / doctors / medicines / appointments / orders / trials"]
        AsyncHandler["asyncHandler wrapper<br/>(prevents unhandled-rejection crashes)"]
        Auth["JWT auth middleware"]
    end

    DB[("MySQL 8<br/>users, doctors, doctor_slots, appointments,<br/>medicines, orders, order_items, trials, trial_interests,<br/>medical_tests")]

    React -->|fetch /api/*| Routes
    Routes --> AsyncHandler
    AsyncHandler --> Auth
    AsyncHandler --> DB

    subgraph Tests["Test Automation — 123 tests / 13 spec files"]
        UI["UI flows (Playwright + POM)<br/>smoke, auth, booking, pharmacy, trials,<br/>navigation, accessibility, performance"]
        API["Direct API/Security tests<br/>(no browser — request fixture)"]
        Lifecycle["App Lifecycle & Interrupt tests<br/>(reload, browser Back/Forward, tab visibility)"]
        Cypress["Cypress example spec"]
    end

    subgraph Pipeline["CI/CD"]
        GHA["GitHub Actions<br/>MySQL service container per job<br/>Chromium / Firefox / WebKit matrix + k6 perf smoke"]
        AllureReport["Combined Allure report + Playwright traces<br/>published to GitHub Pages"]
    end

    Tests --> React
    Tests --> GHA
    GHA --> AllureReport
```

## Features

### Core App
- Signup / login with JWT auth and server-side password hashing.
- Telehealth booking — pick a doctor, pick a time slot, confirm an appointment; booked
  appointments persist to MySQL and show up on the home dashboard.
- Pharmacy — search/browse medicines, add to cart, adjust quantity, checkout with
  shipping + card details; prescription upload is required before checkout completes
  for any Rx-flagged item; out-of-stock items can't be added.
- Clinical trial matching — enter age + condition, get matched trials by eligibility
  range, express interest (idempotent — re-expressing interest doesn't error).
- Responsive mobile/desktop toggle with matching nav patterns (bottom tab bar vs. side
  nav) for the same screens.

### Backend Hardening
- Every route wrapped in an `asyncHandler` so a database error becomes a clean `500`
  JSON response instead of crashing the whole Node process — found during automation
  runs when a real error (bad DB credentials) was taking down the entire server and
  failing every subsequent test in the run, not just the one that hit the error.
- `auth.js` validates `name` length (≤120 chars) before it ever reaches the database —
  found via live testing that a too-long name previously fell through to a raw
  `500` (`ER_DATA_TOO_LONG`) instead of a clean `400`. See
  [Form Validation Report](#form-validation-report).
- Process-level `unhandledRejection` / `uncaughtException` listeners as a second line
  of defense on top of the per-route wrapper.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS |
| Backend | Node.js, Express, JWT auth |
| Database | MySQL 8, `mysql2` connection pool |
| E2E Tests | Playwright (TypeScript), Page Object Model |
| Test Reporting | Allure (`allure-playwright`) |
| Performance | k6 smoke test with SLO thresholds (nightly + on every push) |
| DevSecOps | Semgrep, Gitleaks, npm audit, and Trivy in CI; Dependabot for updates |
| Security | `helmet` response headers on the API, nginx security headers on the SPA, OWASP ZAP baseline scan in CI |
| Containers | Docker Compose full stack (MySQL 8 + Express API + nginx-served SPA) |
| CI/CD | GitHub Actions — MySQL service container, cross-browser matrix (Chromium / Firefox / WebKit), Allure + Playwright HTML reports (with traces) published to GitHub Pages |
| Also included | A Cypress example spec, for comparison |
| Dev tooling | `concurrently` (run API + frontend together), `vite preview` for a production-build test target |

## Prerequisites

- Node.js 20+ and npm
- MySQL 8.x running locally (or reachable over the network)
- A modern browser (Playwright installs its own Chromium/Firefox/WebKit binaries)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/REZAULKARIM2024/MeridianHealth-test-automation.git
   cd MeridianHealth-test-automation
   ```
2. **Create the MySQL app user and database** (run once, as root):
   ```sql
   CREATE USER 'meridian'@'%' IDENTIFIED BY 'meridian_dev_pw';
   CREATE DATABASE IF NOT EXISTS meridian_health;
   GRANT ALL PRIVILEGES ON meridian_health.* TO 'meridian'@'%';
   FLUSH PRIVILEGES;
   ```
3. **Install dependencies** (root app + server, from the project root):
   ```bash
   npm install
   npm install --prefix server
   ```
4. **Install Playwright's browser binaries** (first time only):
   ```bash
   npx playwright install
   ```

## Configuration

Copy `server/.env.example` to `server/.env` and fill in real values:

```bash
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=meridian
DB_PASSWORD=meridian_dev_pw
DB_ALLOW_PUBLIC_KEY_RETRIEVAL=true
DB_NAME=meridian_health
JWT_SECRET=change_this_to_a_long_random_string
PORT=4000
CORS_ORIGIN=http://localhost:5173
```

Generate a real `JWT_SECRET` with:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

## Running the Application

**One-click setup + test run (Windows):** double-click `run-tests.bat`. It creates
`server/.env` with working local defaults if missing, installs dependencies, frees any
stuck ports, initializes the database schema + seed data, builds the app, and runs the
full Playwright suite.

**Manual, step by step:**
```bash
# 1. Seed the database (schema + demo doctors/medicines/trials)
npm run db:init --prefix server

# 2. Run the app in dev mode (API + Vite dev server together)
npm run dev:full
# open http://localhost:5173
```

## Bulk Demo Data (Optional)

For a richer demo, load a large synthetic dataset on top of the base seed:

```bash
mysql -u meridian -pmeridian_dev_pw meridian_health < server/src/bulk_seed.sql
mysql -u meridian -pmeridian_dev_pw meridian_health < server/src/more_medicines.sql
mysql -u meridian -pmeridian_dev_pw meridian_health < server/src/medical_tests.sql
```

This adds:

| Data | Count | Notes |
|---|---|---|
| Patients (`users`) | 500 | Unique names/emails (`patient1@meridianmail.test` … `patient500@…`); all share the password `Demo1234!` |
| Doctors | 300 | Across 25 medical specialties, 4 time slots each (1,200 slots total) |
| Medicines | 1,500 | Realistic generic-drug-name/strength/form combinations, all unique, ~1/3 Rx-required |
| Medical tests | 200 | New `medical_tests` table — diagnostic/lab tests across Blood, Imaging, Cardiac, Urine/Stool, Pulmonary, and Other categories |

All three files use `INSERT IGNORE`, so they're safe to re-run without creating
duplicates. Every row was validated by actually running the SQL against a real MySQL
instance and checking row counts/uniqueness before being committed.

**Note:** `medical_tests` is currently data-only — there's no app UI or API route for
it yet (no "Tests" tab, no booking flow). It's ready for that feature to be built on
top of it.

## Project Structure

```
meridian-tests/
  src/
    MeridianHealthApp.jsx   React app — all screens, all data-testid attrs
    api.js                  fetch client, proxies /api/* to the backend
    main.jsx, index.css     Vite entry point + Tailwind
  server/
    src/
      schema.sql            8 tables (see Database Overview)
      seed.sql               idempotent demo data — 4 doctors, 6 medicines, 4 trials
      bulk_seed.sql          500 patients, 300 doctors, 500 medicines (optional)
      more_medicines.sql     +1000 more medicines, bringing the catalog to 1500 (optional)
      medical_tests.sql      new medical_tests table + 200 diagnostic tests (optional)
      initDb.js               `npm run db:init` entry point
      db.js                  mysql2 pool
      asyncHandler.js        wraps every route so DB/API errors can't crash the server
      middleware/auth.js     JWT bearer-token verification (helmet security headers in index.js)
      routes/                auth, doctors, medicines, appointments, orders, trials
      index.js               Express app, listens on :4000
    .env.example
  tests/                     Playwright spec files (TypeScript), 123 tests / 13 files
  pages/                     Page Object Model — AuthPage, NavPage, BookPage,
                              PharmacyPage, TrialsPage
  playwright.config.ts       primary config — serial workers, retries, HTML + Allure reporters
  playwright.dev.config.ts   alternate config for fast dev-mode iteration
  run-tests.bat              one-click Windows setup + test runner
  vite.config.js             dev + preview proxy: /api -> localhost:4000
  .github/workflows/ci.yml   GitHub Actions pipeline (Chromium/Firefox/WebKit matrix)
  .github/workflows/perf.yml k6 performance smoke with SLOs
  .github/workflows/devsecops.yml           Semgrep, Gitleaks, npm audit, Trivy
  .github/workflows/security.yml            Docker Compose stack + OWASP ZAP baseline scan
  .github/dependabot.yml                    weekly dependency update pull requests
  docs/DEVSECOPS.md                         scan results and accepted findings
  .github/workflows/ai-test-design.yml      manual workflow: qa-test-case-agent draft test cases
  perf/                      k6 script + SLO documentation
  ai-test-design/            user stories + notes on AI-assisted test design
  docker-compose.yml         full stack in one command (db + api + web)
  Dockerfile.web, nginx.conf SPA image: Vite build served by nginx, /api proxied, security headers
  server/Dockerfile          API image
  FORM_VALIDATION_REPORT.md  senior-QA-level form validation review, live-verified
```

## Database Overview

| Table | Purpose |
|---|---|
| `users` | Signup/login accounts |
| `doctors` | Bookable doctors (name, specialty, rating) |
| `doctor_slots` | Available time slots per doctor; `UNIQUE (doctor_id, slot_label)` so repeated seeding cannot create duplicates (`db:init` migrates older databases and removes existing duplicates) |
| `appointments` | Booked appointments, linked to `users` + `doctors` |
| `medicines` | Pharmacy catalog, incl. Rx-required flag and stock |
| `orders` / `order_items` | Pharmacy checkout, order line items |
| `trials` | Clinical trials with eligibility age range + condition |
| `trial_interests` | User interest expressions, unique per (user, trial) |
| `medical_tests` | Diagnostic/lab test catalog (data-only — see [Bulk Demo Data](#bulk-demo-data-optional)) |

## Testing

```bash
npm run test:e2e -- --project=chromium   # one browser (fastest)
npm run test:e2e -- --project=chromium --project=firefox --project=webkit
```

This runs the `pretest:e2e` hook first (`vite build`), so tests run against a real
production build served via `vite preview` — not the dev server — which removes
first-request compile latency as a source of flaky timing.

**123 tests across 13 spec files, currently 100% passing in CI:**

| File | Covers |
|---|---|
| `smoke.spec.ts` | App loads, signup, logout, re-login, nav tabs |
| `auth.spec.ts` | Client + server-side validation, negative/data-driven cases |
| `booking.spec.ts` | Happy path, per-doctor data-driven booking, dashboard reflection |
| `pharmacy.spec.ts` | Search, cart, Rx gating, checkout validation, price totals |
| `trials.spec.ts` | Matching, boundary ages, interest expression, empty states |
| `navigation.spec.ts` | Tab routing, back navigation, mobile/desktop layouts |
| `accessibility.spec.ts` | Keyboard navigation, accessible names, focus visibility |
| `performance_and_device.spec.ts` | Load time budget, network-drop tolerance, data reset |
| `api.spec.ts` | Direct HTTP tests against the real backend — signup/login/doctors/medicines/booking/trial matching, plus the `name`-length boundary (`API-11`/`API-12`) |
| `security.spec.ts` | Unauthorized access, tampered/forged/unsigned JWTs, SQL-injection and XSS safety, security response headers, no user enumeration or credential leaks, no mass assignment, malformed/wrong-typed input handling on auth, appointments and orders, password policy, per-account login lockout, injection/XSS on login, name and trial endpoints, per-user trial-interest privacy |
| `story-criteria.spec.ts` | Acceptance criteria of the booking and pharmacy-Rx user stories (error messages, optional fields, per-user data isolation) |
| `lifecycle.spec.ts` | Session behavior across a reload; browser Back/Forward and tab-visibility "interrupt" tests |
| `debug-booking.spec.ts` | A diagnostic spec (network/console dump) used during development to isolate a timing issue in the booking flow — kept in the suite as a template for future debugging |

Config highlights (`playwright.config.ts`):
- `workers: 1` — serial execution; this local stack (single Node process + single MySQL
  instance) showed real, reproducible contention at higher worker counts, not flaky
  noise. CI runs the same way for consistency with local runs.
- `retries: 2` on top of the fixes below — a safety net for real machine-load variance,
  not a substitute for fixing root causes.
- `expect.timeout: 20_000` — raised from Playwright's 10s default after observing this
  project's full-suite run time vary noticeably across different machines and background
  load.
- `reporter: [["html"], ["allure-playwright"], ["list"]]` — HTML report for local runs,
  Allure results for the richer CI report (see below).

## Form Validation Report

[`FORM_VALIDATION_REPORT.md`](./FORM_VALIDATION_REPORT.md) is a standalone,
senior-QA-level review of every form in the app — signup/login, booking, pharmacy
checkout, and trial matching — comparing client-side and server-side validation rule
by rule, field by field. Every claim in it was verified by actually running the real
server against a live MySQL instance and issuing real HTTP requests, not inferred from
reading the code alone. It's what surfaced the `name`-length bug documented below and
in `API-11`/`API-12`.

## Test Reporting (Allure)

```bash
npm run test:e2e            # writes raw results to allure-results/
npm run allure:generate     # builds the static report into allure-report/
npm run allure:open         # serves it locally and opens your browser
```

Allure's results are written to `allure-results/` on every test run (via the
`allure-playwright` reporter), separate from Playwright's own built-in HTML report.
Because the generated report is a client-side app that fetches its data as JSON,
**open it over `http://`, not by double-clicking `index.html`** — `npm run allure:open`
handles that for you, or serve `allure-report/` with any static file server.

CI generates and uploads this same report as a build artifact on every push — see
[CI/CD Pipeline](#cicd-pipeline).

## CI/CD Pipeline

Four workflows run on every push/PR to `main`:

**`ci.yml` - end-to-end tests, as a Chromium / Firefox / WebKit matrix.** Each browser is
its own parallel job (`fail-fast: false`):

1. Spins up a real **MySQL 8 service container** and creates the `meridian` app user.
2. Installs root + server dependencies, writes a CI-specific `server/.env`.
3. Initializes the database schema + seed data (`npm run db:init`).
4. Installs only that job's Playwright browser.
5. Runs the full 123-test suite against a production build
   (`npm run test:e2e -- --project=<browser>`).
6. Uploads per-browser artifacts, even on failure: the Playwright HTML report (traces),
   raw Allure results, and - on failure - raw `test-results/` (screenshots, traces,
   `error-context.md` per failure; this is what was used to root-cause the CI-only race
   and the browser-history finding described below).

A final `report` job merges the three browsers into one Allure report and publishes it,
with the per-browser Playwright reports, to GitHub Pages - see
[Cross-Browser CI Matrix](#cross-browser-ci-matrix).

**`perf.yml` - k6 performance smoke with SLOs**, also nightly - see
[Performance Smoke (k6)](#performance-smoke-k6).

**`devsecops.yml` - code, secret, dependency, and container scans**, also weekly - see
[DevSecOps Pipeline](#devsecops-pipeline).

**`security.yml` - the full Docker stack plus an OWASP ZAP scan**, also weekly - see
[Docker Compose & Security Scan](#docker-compose--security-scan).

The badge at the top of this README reflects the latest run. A full CI run — including
spinning up MySQL from scratch — currently completes in about 3–4 minutes (all three browsers in parallel), compared to
highly variable (1.5 minutes to over an hour) local run times on some Windows machines,
which is what motivated setting this up in the first place.

## Cross-Browser CI Matrix

CI runs the full suite on **Chromium, Firefox and WebKit** plus two **mobile emulations** (Pixel 7 on
Chromium, iPhone 14 on WebKit) as a five-job GitHub Actions matrix
(`fail-fast: false`, so one project failing never hides the others). Each matrix job
gets its own MySQL 8 service container, installs only its own browser, and uploads a
Playwright HTML report (traces on first retry) plus raw Allure results. A final
`report` job merges everything:

| Report | What it shows | Link |
|---|---|---|
| Combined Allure report | All five projects in one report, grouped by browser (`parentSuite` = Playwright project) | https://rezaulkarim2024.github.io/MeridianHealth-test-automation/ |
| Playwright report + traces | Per-browser HTML report; open a failed test to step through the trace | `/playwright/chromium/`, `/firefox/`, `/webkit/`, `/mobile-chrome/`, `/mobile-safari/` under the same URL |

Published to GitHub Pages from `main` only (one-time setup: Settings -> Pages -> Source:
**Deploy from a branch** -> `gh-pages` / root). Every run also writes these links to its
job summary. Locally: `npm run test:e2e -- --project=chromium --project=firefox --project=webkit`.

The mobile projects emulate a phone viewport, touch input and user agent; they are **not real devices**.
XDV-02 (desktop layout wider than 800 px) is skipped on them because a phone viewport cannot show it.

## DevSecOps Pipeline

`.github/workflows/devsecops.yml` runs on every push and pull request to `main`, and weekly.

| Check | Tool | Fails when it finds |
|---|---|---|
| Code | Semgrep | An ERROR-level rule match |
| Secrets | Gitleaks | A key or token anywhere in the branch history |
| Dependencies | npm audit | A high or critical advisory |
| Dockerfiles | Trivy | A HIGH or CRITICAL unsafe setting, such as running as root |
| Container images | Trivy | A HIGH or CRITICAL vulnerability that has a fix |

| Result | Before | After |
|---|---|---|
| Vulnerable npm packages | 12 | 0 |
| HIGH or CRITICAL image findings with a fix | 58 | 0 |
| HIGH Dockerfile findings | 2 | 0 |

Three things this work showed:

- **A clean `npm audit` is not a clean image.** It reported 0 while the images still held 58
  findings, in Alpine packages and in npm itself. Updating Alpine and removing npm from the
  running API image cleared them.
- **A security update can break the app.** The patched `mysql2` stopped logging in to MySQL 8
  without TLS. The browser tests failed on the pull request, so the problem never reached `main`.
- **Not every update should be merged.** Dependabot opened nine pull requests. Five were merged.
  Three failed to install or build, and one brought no benefit, so those four were closed.

Both containers run as non-root users. Accepted findings, with reasons, are in
[docs/DEVSECOPS.md](docs/DEVSECOPS.md).

## Performance Smoke (k6)

A separate workflow (`.github/workflows/perf.yml`) runs a **k6 smoke test with explicit
SLOs** against the real API on every push/PR and nightly. It sends 20 iterations/s for
30 s at the read paths and the login path, and fails the build (k6 exit code 99) if any
threshold is crossed:

| Scope | SLO |
|---|---|
| Error rate | < 1 % |
| Checks (status + payload) | > 99 % |
| health / doctors / trials match / search | p95 < 50 / 75 / 75 / 75 ms |
| full medicine catalog | p95 < 150 ms |
| login (bcrypt) | p95 < 250 ms |
| overall | p99 < 300 ms |

Each run writes a per-endpoint table to the job summary and uploads the raw k6 summary as
an artifact. The gate was verified to fail by tightening one threshold to 1 ms. Baseline
numbers, rationale for the thresholds and known limits are in
[`perf/README.md`](perf/README.md). Locally: `npm run perf:smoke` (needs k6).

## Docker Compose & Security Scan

**One-command full stack** (MySQL 8 + Express API + nginx-served SPA):

```bash
docker compose up --build
# web http://localhost:5173  ·  api http://localhost:4000  ·  mysql localhost:3307
```

The API container runs the idempotent schema/seed (`initDb.js`) on start, and nginx
proxies `/api` to it, so the Playwright suite can run against the compose stack as-is
(`reuseExistingServer` picks up the running app on :5173). Credentials in
`docker-compose.yml` are dev-only.

**Security checks**
- `helmet` adds standard security headers to the API; test `SEC-10` asserts
  `X-Content-Type-Options`, `X-Frame-Options`, a CSP, and that `X-Powered-By` is absent.
- The `Security scan (ZAP) + Docker stack` workflow brings the compose stack up in CI,
  smoke-checks it, then runs an **OWASP ZAP baseline** (passive, non-destructive) scan
  against the SPA. It runs on push/PR, weekly, and on demand. It is **report-only**
  (`fail_action: false`): the HTML/JSON report is uploaded as the `zap-baseline-report`
  artifact, and findings are triaged by hand rather than gating merges.
- The first ZAP baseline found 10 alerts, all missing HTTP headers on the nginx-served SPA (no CSP, no
  anti-clickjacking, no `nosniff`, no Permissions-Policy, COOP/CORP, `Server` version leak, caching).
  `nginx.conf` now sets those headers on the SPA (the API keeps helmet's), hides the nginx version and
  sends `Cache-Control: no-cache`. Re-scan: **10 alerts -> 4**.
- Second round: the inline `<style>` block moved into `src/index.css` (so the CSP no longer needs
  `style-src 'unsafe-inline'`; React `style={{}}` props go through the CSSOM, which a CSP does not block),
  which cleared that alert. The next scan then flagged the Google Fonts `<link>` (Sub Resource Integrity
  missing, and SRI is not possible for that stylesheet), so the fonts are now **self-hosted** with
  `@fontsource` packages. That also let the CSP drop every external origin (`style-src 'self'; font-src 'self'`)
  and allowed `Cross-Origin-Embedder-Policy: require-corp`. The full 123-test suite passes against the
  nginx-served build under this CSP on Chromium, with the fonts loading and no CSP violations logged
  (checked locally). **Final ZAP baseline: 10 -> 4 -> 2 alerts**, both Informational: "Modern Web Application"
  (a note that the page is a SPA) and "Storable but Non-Cacheable Content" (the intended `no-cache`). No
  Medium or Low alerts remain. This is a passive baseline scan of the SPA only, not a penetration test.

## Selenium + Playwright

I work in two UI automation frameworks and pick per project:

- **Selenium 4 (Java)** - Page Object Model with TestNG/JUnit/Cucumber, REST Assured,
  Allure and Jenkins/GitHub Actions: ParaBank, OrangeHRM, NorthFace, OpenEMR,
  Branch-Teller-POS.
- **Playwright (TypeScript)** - this project: POM, auto-waiting, traces, a real
  cross-browser CI matrix, API + UI tests in one runner.

Same practices in both: Page Object Model, API-level checks next to UI checks,
Allure reporting, CI on every push, and root-causing failures from evidence.

## Test Automation Design Notes

A few specific fixes made during development, kept here because they're the kind of
thing worth knowing about rather than hiding:

- **`asyncHandler` on every route** (`server/src/asyncHandler.js`) — Express 4 doesn't
  catch rejected promises from `async` route handlers automatically. Without this
  wrapper, a single failed query becomes an unhandled promise rejection that can crash
  the entire Node process — taking down *every* in-flight request, not just the one
  that failed.
- **`aria-pressed` on time-slot buttons** — gives the booking Page Object a genuine
  state signal to wait on before clicking "Book", instead of guessing with a fixed
  delay.
- **Production build for tests, not the dev server** — removes first-request compile
  latency as a source of flaky timing.
- **Text-based DOM waits instead of `getByTestId(...).toBeVisible()` for post-async
  content** — see the CI-only race condition writeup below.
- **Direct HTTP tests via Playwright's `request` fixture** (`api.spec.ts`,
  `security.spec.ts`) — a UI test can pass because the app quietly hides a bad API
  response; asserting on raw status codes and JSON shape directly catches things a
  browser-driven test wouldn't. This is exactly how `API-11`/`API-12` caught and now
  guard the `name`-length bug.
- **Fix-then-test loop, not just documentation:** the `name`-length finding
  (see [Form Validation Report](#form-validation-report)) went through the full
  cycle — found live, fixed in `auth.js`, re-verified live at the exact boundary
  (120 passes, 121 fails cleanly), then checked in as a permanent regression test —
  rather than being left as a comment or a report entry with no enforcement.

## Known Issues & QA Findings

Documented rather than hidden, as any real QA process would:

- **Resolved — a genuine CI-only race between React's post-fetch render and
  Playwright's `getByTestId(...).toBeVisible()`.** Three independent screens (the
  booking confirmation card, the pharmacy medicine catalog, and search-filtered
  results) all exhibited the same symptom in GitHub Actions: a CI accessibility
  snapshot captured at the exact moment of a timeout showed the correct content
  genuinely rendered on screen, while `getByTestId(...)` still reported "element(s)
  not found." Switching those specific waits to search the actual rendered *text*
  instead of the `data-testid` attribute (via a `TreeWalker` over text nodes)
  resolved every instance. Never reproducible locally — only in GitHub Actions'
  headless Chromium.
- **Documented - the app doesn't push browser history state (`INT-01`,
  `tests/lifecycle.spec.ts`).** The app manages all navigation via React state rather
  than `pushState`/client-side routing, so moving between screens adds no browser
  history entries and `history.state` stays empty. The browser's **Back** button
  therefore cannot return to a "previous screen" - it leaves the app (in Chromium a CI
  screenshot showed a completely blank page, and Forward reloaded to the login screen,
  consistent with the no-session-persistence finding in `LFC-01`). The first version of
  this test asserted on the result of `goBack()`/`goForward()`; that result is
  engine-specific and failed in Firefox once the CI matrix was added, so the test now
  asserts the root cause (history length and state unchanged across screens), which is
  identical in Chromium, Firefox and WebKit. A real, minor UX gap worth fixing in the
  app itself (e.g. adopting a router that reflects screens in the URL).
- **Resolved - wrong-typed or malformed JSON turned into HTTP 500 (`SEC-16`, `SEC-17`,
  `tests/security.spec.ts`).** Found while extending the auth/security tests: a malformed JSON
  body, or a signup/login field sent as a number, object or array (for example
  `{"password": 12345678}`), reached `.trim()`/bcrypt and came back as a generic 500 instead of a
  client error - the same class as the earlier over-long-name bug. The tests failed against the
  old server (5 red) and pass after the fix: auth routes now return 400 when a field is not text,
  and the central error handler passes through 4xx errors raised by middleware (such as body-parser)
  instead of rewriting them to 500. The other new tests (`SEC-11`..`SEC-15`) passed first time and
  lock in behaviour that was already correct: identical login failure for wrong password vs unknown
  email, no password/hash in responses, rejected unsigned and payload-tampered tokens, and ignored
  `id`/`role` fields on signup.
- **Resolved - weak passwords accepted and no brute-force protection (`SEC-18`..`SEC-20`).**
  Signup accepted any 8-character string (including `12345678`), and `/api/auth/login` could be
  hit with unlimited wrong passwords. Now: signup requires at least one letter and one number, and
  5 failed logins for one email within 15 minutes lock that email with `429` until the window ends
  (a correct password is also refused during the lock; a successful login resets the counter). The
  counter is keyed by the *attempted* email, so an unknown address locks the same way and the lock
  reveals nothing about which accounts exist. The 6 new tests failed on the old server and pass now.
  Limits, stated plainly: the counter is in memory (one process; a shared store such as Redis is needed
  behind several instances), per-account lockout lets someone deliberately lock another user out for the
  window, and the signup form's own client-side hint still says "At least 8 characters" - the stricter
  rule is enforced by the server and shown to the user as its error message.
- **Resolved - `npm run db:init` wiped the time slots of every bulk-seeded doctor (`API-13`).**
  `seed.sql` started with `DELETE FROM doctor_slots;` and then re-inserted slots only for the four base
  doctors, so on a database that also held the optional bulk data (300 doctors) each `db:init` left the
  other doctors listed with `"slots": []` - visible in the booking list but impossible to book. Found
  while reading a local test run's API output. Reproduced against the database (2 slots before, 0 after),
  fixed by limiting the delete to `d1`..`d4` (2 slots before and after, base slots still exactly 4 after
  repeated runs), and locked in by `API-13`, which asserts every listed doctor has at least one slot.
  CI never showed it because the CI database only holds the four base doctors. To restore slots on an
  existing local database, re-run the optional bulk seed.

- **Resolved - orders and appointments trusted client types, and split order lines could oversell stock (`SEC-21`..`SEC-23`).**
  Extending the wrong-typed-input tests to the remaining routes found four real defects: `null` items,
  a numeric `address`, and a missing or non-numeric `qty` all produced HTTP 500; a fractional `qty`
  (1.5) was accepted and priced; an array `doctorId` (`["d1"]`) was accepted and booked; and an object
  `reason` was stored. Worst, two lines for the same medicine were each checked against stock on their
  own, so a medicine with 24 in stock could be ordered 20 + 20 (reproduced: order accepted, stock driven
  negative). Fixed with explicit type guards (strings, integer `qty` 1..99, `reason` up to 500
  characters), and repeated lines for one medicine are merged before the stock check. Locked in by
  `SEC-21`..`SEC-23`. Input-injection tests for login, name and trial endpoints (`SEC-24`..`SEC-27`) and
  per-user trial-interest privacy (`SEC-28`, `SEC-29`) passed first time.

## Roadmap

- Fix the browser-history gap above by adopting client-side routing, so Back/Forward
  behave the way users expect instead of unmounting the app
- Investigate *why* testid-attribute matching specifically breaks for post-async
  content in GitHub Actions' headless Chromium (a genuine open question — the fix
  above works reliably, but the underlying browser/Playwright-version interaction
  isn't fully explained yet)
- Apply the same "live-test every form field" pass from the Form Validation Report to
  any new forms added in the future, before they ship
- Build an actual UI/API feature on top of the new `medical_tests` data (a "Tests" tab,
  booking flow, and corresponding Playwright coverage)
- Expand the Cypress example into a second full suite for cross-framework comparison
- Add visual regression coverage for the mobile/desktop layout toggle
- Extend the ZAP scan to the API (authenticated flows) and consider an active scan against a throwaway stack
- Run the `qa-test-case-agent` workflow (needs API credit) and compare its draft cases with the hand-reviewed ones in `ai-test-design/`
- Add a scheduled (nightly) run of the cross-browser e2e matrix (the k6 performance smoke already runs nightly)
- Paginate `GET /api/medicines` (it returns the whole catalog; fine at this size, but the first endpoint to degrade as it grows)

## License

Demo/portfolio project — not intended for production use. No real patient, doctor, or
payment data; all data is synthetic and seeded for demonstration purposes only.

## Contact

**Rezaul Karim** — QA Automation Engineer / SDET
📧 rknyc2021@gmail.com

[LinkedIn](https://www.linkedin.com/in/rezaul-karim-803a3b273)
