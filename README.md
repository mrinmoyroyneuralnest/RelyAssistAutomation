# Rely Assist — Login & dashboard automation (Cucumber BDD + Playwright)

End-to-end and regression tests for [Rely Assist](https://dev.relyassist.reverely.ai/) using **Cucumber (Gherkin)**, **JavaScript**, and **Playwright**.

- Login suite: [`features/login/login_regression.feature`](features/login/login_regression.feature)
- Dashboard suite: [`features/dashboard/dashboard_regression.feature`](features/dashboard/dashboard_regression.feature) (valid credentials only)
- Mobile suite: [`mobile/`](mobile/) — Rely Assist Android app (`com.rely_nursing`) via Maestro + Cucumber

## Prerequisites

- Node.js 18+ (npm)
- Network access to your target environment (e.g. dev)

## Quick start

1. Copy [`.env.example`](.env.example) to `.env` and set:

   | Variable | Description |
   |----------|-------------|
   | `BASE_URL` | App root with trailing slash, e.g. `https://dev.relyassist.reverely.ai/` |
   | `TEST_EMAIL` | Valid **User ID** (email-style login) |
   | `TEST_PASSWORD` | Password for that user |
   | `HEADLESS` | `true` / `false` — run browser headless or headed |

   Login and dashboard URLs are built from `BASE_URL` in [`config/env.js`](config/env.js) (`…/login`, `…/dashboard`).

2. Install dependencies (Chromium is installed via `postinstall`):

```bash
npm install
```

3. Run the suite:

```bash
npm test                    # all login regression scenarios
npm run test:dashboard      # RelyAssist /dashboard regression (6 cases, no CRM)
npm run test:smoke          # smoke only (@smoke)
```

## npm scripts

| Command | What runs |
|---------|-----------|
| `npm test` / `npm run test:login` | Full [`login_regression.feature`](features/login/login_regression.feature) |
| `npm run test:regression` | Same file, tag `@regression` |
| `npm run test:smoke` | `@smoke` — login → **Go to Assist** → dashboard checks |
| `npm run test:positive` | `@positive` |
| `npm run test:negative` | `@negative` |
| `npm run test:validation` | `@validation` |
| `npm run test:ui` | `@ui` — UI & spelling on login page |
| `npm run test:dashboard` | Full [`dashboard_regression.feature`](features/dashboard/dashboard_regression.feature) |
| `npm run test:dashboard:regression` | Dashboard file, tag `@regression` |
| `npm run mobile:check-device` | Verify one Android device via `adb` |
| `npm run mobile:smoke` | Maestro launch + smoke-home flows |
| `npm run mobile:bdd` | Full mobile Cucumber suite (3 cases) |
| `npm run mobile:bdd:smoke` | Mobile `@smoke` only |

After a run:

| Output | Location |
|--------|----------|
| Cucumber HTML (login) | [`reports/cucumber-report.html`](reports/cucumber-report.html) |
| Cucumber HTML (dashboard) | [`reports/cucumber-report-dashboard.html`](reports/cucumber-report-dashboard.html) |
| **Login QA Excel** | [`reports/Login_RelyAssist_QA_Reports.xlsx`](reports/Login_RelyAssist_QA_Reports.xlsx) |
| **Dashboard QA Excel** | [`reports/Dashboard_RelyAssist_QA_Reports.xlsx`](reports/Dashboard_RelyAssist_QA_Reports.xlsx) |
| **Mobile QA Excel** | [`mobile/reports/Mobile_RelyAssist_QA_Reports.xlsx`](mobile/reports/Mobile_RelyAssist_QA_Reports.xlsx) |

The terminal prints the matching `QA Excel report: …` path after each full suite.

Mobile setup: copy [`mobile/.env.example`](mobile/.env.example) to `mobile/.env` (Maestro, `adb`, doctor credentials). See [`mobile/README.md`](mobile/README.md).

### QA Excel report (`.xlsx`)

- **Format** matches [`21Dec2026_RelyAssit_QA_Test_Case_Management_Template.xlsx`](21Dec2026_RelyAssit_QA_Test_Case_Management_Template.xlsx): same column headings from row 8 (**Test Case ID** through **Notes / Defect ID**).
- **Sheet:** `Test Cases` — one row per automated login case (22 rows); **Test Steps** lists each Gherkin step on its own line (`1. …`, `2. …`).
- **Column G (Test Steps)** is filled for every row (numbered Gherkin steps from [`config/qaReportSteps.js`](config/qaReportSteps.js)).
- **Each full run** (`npm test`) appends **one** Status column (from **N**) with date/time — no second column from the same process.
- **Tagged partial runs** (e.g. `npm run test:smoke`) skip Excel updates so you do not get extra columns for cases that did not run.
- Column **K (Status)** and **J (Actual Result)** update on full runs with **Passed** or **Failed** only; row **6** **Not Run** is **0** on full runs.

Open after `npm test`:

```powershell
Start-Process .\reports\Login_RelyAssist_QA_Reports.xlsx
```

Metadata: [`config/qaReportCatalog.js`](config/qaReportCatalog.js) and [`config/qaReportSteps.js`](config/qaReportSteps.js).

### Dashboard QA Excel report

- **File:** [`reports/Dashboard_RelyAssist_QA_Reports.xlsx`](reports/Dashboard_RelyAssist_QA_Reports.xlsx) — same template column layout as login.
- **Rows:** **TC-ASST-DASH-001** … **TC-ASST-DASH-006** (Assist `/dashboard` only; login regression is separate).
- **Setup:** `BeforeAll` logs in once and opens **Go to Assist** (not CRM); dashboard auth is saved under `reports/.auth/` (gitignored).
- **Tear-down:** `AfterAll` closes the browser and removes stored auth; per-scenario `After` closes page/context.
- **Full run only:** `npm run test:dashboard` appends one Status column; partial tags skip Excel updates.
- Metadata: [`config/dashboardQaReportCatalog.js`](config/dashboardQaReportCatalog.js), [`config/dashboardQaReportSteps.js`](config/dashboardQaReportSteps.js).

**Coverage:** spelling/labels, summary cards, **See All** popup (search, pagination, close), sub-tabs (Dashboard / Occupancy / Billing / Inventory via tablist), Last 7 / Last 30 day filter, inventory date range (equal / invalid / valid), critical **View by category** link. Numeric summary checks are UI-level; backend parity needs an API fixture.

## Smoke flow (`@smoke` / `@e2e`)

Maps to Excel cases **TC-AUTH-001** and **TC-AUTH-003** (template: `21Dec2026_RelyAssit_QA_Test_Case_Management_Template.xlsx`).

1. Open `/login`
2. Log in with `TEST_EMAIL` / `TEST_PASSWORD`
3. Assert Platform Selection (CRM + Assist)
4. Click **Go to Assist**
5. Assert RelyAssist dashboard:
   - URL equals `{BASE_URL}dashboard` (e.g. `https://dev.relyassist.reverely.ai/dashboard`)
   - Logo text **RelyAssist**
   - Subheading **Assisted Living Operations**
   - Dashboard shell (**Dashboard**, **Resident Status Overview**)

## Suite sections (single feature file)

| Section | Tags | Scope |
|---------|------|--------|
| Smoke | `@smoke` `@e2e` | Full path to dashboard (above) |
| Positive | `@positive` `@login-page-only` | Base URL → login, show/hide password |
| Negative | `@negative` `@login-page-only` | Invalid credentials, bad User ID outline |
| Validation | `@validation` `@login-page-only` | Empty/partial fields, whitespace, retained input |
| UI & spelling | `@ui` `@spelling` `@login-page-only` | Title, labels, placeholders, typo patterns |
| Regression | `@regression` | Entire feature (all sections) |

Scenarios tagged `@login-page-only` never navigate past `/login`.

## Project layout

```
config/
  env.js              # .env loading; baseUrl, loginUrl, dashboardUrl
  loginCopy.js        # Expected login UI strings & error messages
  dashboardCopy.js    # Dashboard smoke strings
  qaReportCatalog.js  # Login test case IDs for Excel
  dashboardQaReportCatalog.js
  dashboardQaReportSteps.js
features/login/
  login_regression.feature
features/dashboard/
  dashboard_regression.feature
pages/
  LoginPage.js
  PlatformSelectionPage.js
  DashboardPage.js
step_definitions/
  login.steps.js
  navigation.steps.js
  dashboard.steps.js
support/
  hooks.js                # Login Playwright lifecycle + Login Excel
  hooks.dashboard.js        # Dashboard suite setup + Dashboard Excel
  authSetup.js              # Shared login → platform → dashboard for BeforeAll
  qaReportCollector.js
  dashboardQaReportCollector.js
  world.js                  # Cucumber world + page objects
utils/
  qaExcelReport.js          # Factory + login report writer
  dashboardQaExcelReport.js
cucumber.js                 # `default` (login) and `dashboard` profiles
```

## Tech stack

- [@cucumber/cucumber](https://github.com/cucumber/cucumber-js)
- [Playwright](https://playwright.dev/)
- [dotenv](https://github.com/motdotla/dotenv)

## Notes

- Auth errors often appear in **Sonner** toasts (`[data-sonner-toast]`), e.g. `Invalid username` or `Invalid username or password`.
- Do not commit `.env`; use `.env.example` as a template.
- CRM (**Go to CRM**) is never exercised in the dashboard suite. Standalone `/billing` or `/inventory` sidebar routes are out of scope; tests use **dashboard sub-tabs** on `/dashboard`.#   R e l y A s s i s t A u t o m a t i o n  
 