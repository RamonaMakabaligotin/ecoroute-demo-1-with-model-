# EcoRoute AI – Playwright E2E Test Suite

End-to-end tests for [EcoRoute AI](https://ecorouteai.com), the waste-collection route planner for
Barangay Talamban, Cebu City. Written in Playwright + TypeScript and organised after the
[deanbarquio/playwright-automation](https://github.com/deanbarquio/playwright-automation) reference
(page objects, fixtures, specs, `.env.test`, guide comments).

**47 automated test cases** (TC-01 to TC-47) across 8 spec files, plus one opt-in live-account smoke test (TC-LIVE).

## How the suite talks to EcoRoute

| Kind of test | Talks to | Why |
| --- | --- | --- |
| Logged-out pages (login, sign-up, forgot password, route guard) | The live site | Real UI, real validation, real 401 for bad credentials |
| Logged-in pages (dashboard, route planning, trips, waste data, settings, onboarding) | The live front end + a **mocked backend** (`utils/mock-api.ts`) | EcoRoute is a production system with real municipal data. Mocking `/api/**` keeps tests repeatable, isolated and parallel-safe, and guarantees no test ever creates, edits or deletes real records |
| TC-LIVE (optional) | The live site with your real account | Skipped unless `ECOROUTE_USERNAME` / `ECOROUTE_PASSWORD` are set in `.env.test` |

The mock is stateful **per test only**: starting an operation, finishing a truck or saving a profile is
remembered for that test (so reload/persistence can be tested) and thrown away when the test ends.

## Setup

Requires Node.js 20+.

```bash
npm install
npx playwright install chromium
cp .env.example .env.test        # Windows: copy .env.example .env.test
```

`.env.test` is git-ignored. `BASE_URL` defaults to `https://ecorouteai.com`.

## Running

| Command | What it does |
| --- | --- |
| `npm test` | Whole suite, headless, in parallel |
| `npm run test:auth` / `test:routes` / `test:trips` / `test:profile` | One functional area |
| `npx playwright test -g "TC-30"` | One test case by id |
| `npm run test:headed` | Visible browser, one worker |
| `npm run test:ui` | Playwright UI mode (watch, time-travel, pick locators) |
| `npm run report` | Open the last HTML report |
| `VIDEO=on npm test` | Record a video of every test (default: only on failure) |
| `npm run typecheck` | TypeScript check |

On failure Playwright keeps a **screenshot, video and trace** in `test-results/`; the HTML report is in
`playwright-report/` and a JUnit file is written to `test-results/junit.xml` for CI.

## Project structure

```
playwright-ecoroute/
├── tests/
│   ├── e2e/
│   │   ├── auth/                    login, session/route guard, sign-up & recovery
│   │   ├── routes/                  route planning: start/cancel operation, search, trucks, calendar
│   │   ├── booking-or-trips/        trip (route) metrics, details panel, finish truck, history, reload
│   │   └── profile-or-settings/     account profile, CSV imports, API errors, responsive layout
│   └── fixtures/index.ts            page-object fixtures, mockApi, loggedIn, third-party blocking
├── pages/                           page objects (locators + actions, no assertions)
│   └── components/                  sidebar / mobile nav, toast, KPI summary card
├── utils/
│   ├── mock-api.ts                  fake EcoRoute backend for /api/**
│   ├── session.ts                   seeds / reads the logged-in session (localStorage)
│   └── env.ts                       optional live credentials from .env.test
├── test-data/
│   ├── ecoroute.data.ts             users, areas, routes, vehicles, waste summary
│   └── csv/                         historical-waste-data.csv (1,224 rows) + invalid CSV samples
├── playwright.config.ts
├── tsconfig.json
├── .env.example
└── package.json
```

## Conventions

1. **Page Object Model.** Locators live in `pages/`; specs read like user stories (`routePlanningPage.viewRoute('#02')`).
   Page objects never assert.
2. **Fixtures for setup.** A test asks for what it needs: `loggedIn` starts it signed in with the mocked backend,
   `mockApi` lets it change one endpoint (`mockApi.on('GET', '/Users/me', { status: 500 })`) or wait for a request
   and check its payload (`mockApi.waitFor('PUT', '/Users/account')`).
3. **User-facing locators first:** `getByRole`, `getByLabel`, `getByPlaceholder`, `getByText`. CSS is used only where
   the app exposes no role or label (KPI cards, the hidden file input, unlabeled profile inputs), and each such
   place is commented.
4. **Web-first assertions only** (`await expect(locator)…`). No `page.waitForTimeout()` anywhere.
5. **Independent tests.** Fresh context and fresh mock state per test; every test passes alone, in any order and in
   parallel (verified with `--repeat-each=3` and `--workers=6`).
6. **Descriptive names** that state scenario and expected outcome, prefixed with the test case id.

## Test Case Matrix

| ID | Title | Module / Feature Area | Priority | Spec File |
| --- | --- | --- | --- | --- |
| TC-01 | Login page renders username, password, remember-me and Log In controls | Authentication › Login | High | `tests/e2e/auth/login.spec.ts` |
| TC-02 | Password visibility toggle reveals and re-masks the password | Authentication › Login | Low | `tests/e2e/auth/login.spec.ts` |
| TC-03 | Submitting an empty form shows a required-field error and stays on /login | Authentication › Login | High | `tests/e2e/auth/login.spec.ts` |
| TC-04 | Invalid credentials are rejected by the server with an error message | Authentication › Login | High | `tests/e2e/auth/login.spec.ts` |
| TC-05 | Valid credentials log the user in, store the session and open the dashboard | Authentication › Login | High | `tests/e2e/auth/login.spec.ts` |
| TC-06 | An account with two-factor enabled is sent to the verification code screen | Authentication › Login | Medium | `tests/e2e/auth/login.spec.ts` |
| TC-07 | /dashboard redirects an unauthenticated visitor to /login | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-08 | /waste-data redirects an unauthenticated visitor to /login | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-09 | /route-planning redirects an unauthenticated visitor to /login | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-10 | /settings/account redirects an unauthenticated visitor to /login | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-11 | Logout clears the stored session and protected pages stay locked afterwards | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-12 | An expired session (401 on session check) is cleared and the user is sent to /login | Authentication › Session & route guard | High | `tests/e2e/auth/session.spec.ts` |
| TC-13 | Sign-up with an empty form asks for the full name first | Authentication › Sign-up & recovery | Medium | `tests/e2e/auth/account-recovery.spec.ts` |
| TC-14 | Sign-up with mismatched passwords is blocked with a mismatch error | Authentication › Sign-up & recovery | Medium | `tests/e2e/auth/account-recovery.spec.ts` |
| TC-15 | Forgot password rejects a malformed email address | Authentication › Sign-up & recovery | Medium | `tests/e2e/auth/account-recovery.spec.ts` |
| TC-16 | Before an operation starts the page shows an empty plan with zeroed metrics | Route Planning › Search, planning & operation | High | `tests/e2e/routes/route-planning.spec.ts` |
| TC-17 | Starting the operation generates one optimised route per truck | Route Planning › Search, planning & operation | High | `tests/e2e/routes/route-planning.spec.ts` |
| TC-18 | A failed operation start shows the server error and keeps the plan empty | Route Planning › Search, planning & operation | High | `tests/e2e/routes/route-planning.spec.ts` |
| TC-19 | Searching by collection area narrows the route list to matching trucks | Route Planning › Search, planning & operation | Medium | `tests/e2e/routes/route-planning.spec.ts` |
| TC-20 | A search with no matching area shows the "No routes found" fallback | Route Planning › Search, planning & operation | Medium | `tests/e2e/routes/route-planning.spec.ts` |
| TC-21 | Cancelling the operation asks for confirmation, then marks every route Cancelled | Route Planning › Search, planning & operation | Medium | `tests/e2e/routes/route-planning.spec.ts` |
| TC-22 | Keeping the operation in the cancel dialog leaves all routes active | Route Planning › Search, planning & operation | Medium | `tests/e2e/routes/route-planning.spec.ts` |
| TC-23 | Truck management lists the fleet available for routing | Route Planning › Search, planning & operation | Low | `tests/e2e/routes/route-planning.spec.ts` |
| TC-24 | The history calendar only enables today and dates with a past operation | Route Planning › Search, planning & operation | Medium | `tests/e2e/routes/route-planning.spec.ts` |
| TC-25 | Summary metrics total the active routes, trucks, distance and collection window | Trips › Route details & actions | High | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-26 | Each route row shows its truck, predicted waste, stops, distance, status and ETA | Trips › Route details & actions | High | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-27 | Viewing a route opens its details with capacity, timing and collection sequence | Trips › Route details & actions | Medium | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-28 | Closing the route details panel hides it and keeps the route table | Trips › Route details & actions | Low | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-29 | Finishing a truck route asks for confirmation and marks only that route Completed | Trips › Route details & actions | High | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-30 | A started operation and its routes persist after a page reload | Trips › Route details & actions | High | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-31 | Choosing a past date in the calendar loads that day's completed routes | Trips › Route details & actions | Medium | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-32 | The dashboard summarises today's routes and deployed vehicles | Trips › Route details & actions | Medium | `tests/e2e/booking-or-trips/trip-details.spec.ts` |
| TC-33 | Account page shows the signed-in user's profile details | Account › Profile settings | High | `tests/e2e/profile-or-settings/account.spec.ts` |
| TC-34 | Saving an edited full name sends the update and confirms success | Account › Profile settings | High | `tests/e2e/profile-or-settings/account.spec.ts` |
| TC-35 | Cancelling an edit discards unsaved changes | Account › Profile settings | Low | `tests/e2e/profile-or-settings/account.spec.ts` |
| TC-36 | A rejected profile update shows the server's validation message | Account › Profile settings | Medium | `tests/e2e/profile-or-settings/account.spec.ts` |
| TC-37 | Importing the historical CSV validates every record and imports it | History › Waste data import (CSV) | High | `tests/e2e/profile-or-settings/waste-data-import.spec.ts` |
| TC-38 | A CSV with the wrong columns is rejected and cannot be imported | History › Waste data import (CSV) | Medium | `tests/e2e/profile-or-settings/waste-data-import.spec.ts` |
| TC-39 | A non-CSV file is rejected with a file-type error | History › Waste data import (CSV) | Medium | `tests/e2e/profile-or-settings/waste-data-import.spec.ts` |
| TC-40 | Onboarding import validates the historical CSV and continues to the trucks step | History › Waste data import (CSV) | High | `tests/e2e/profile-or-settings/waste-data-import.spec.ts` |
| TC-41 | Onboarding import rejects rows for areas outside Talamban | History › Waste data import (CSV) | Medium | `tests/e2e/profile-or-settings/waste-data-import.spec.ts` |
| TC-42 | A 500 from the session check sends the user to login with a session-check error | Resilience › API errors & responsive | High | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-43 | A 500 from the waste summary API falls back to "No data" cards instead of crashing | Resilience › API errors & responsive | Medium | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-44 | An empty waste history response shows no collection rows | Resilience › API errors & responsive | Medium | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-45 | Recent collections list shows the records returned by the API | Resilience › API errors & responsive | Low | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-46 | On a mobile viewport the bottom navigation replaces the sidebar links | Resilience › API errors & responsive | Medium | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-47 | On a desktop viewport the sidebar navigation is shown and the mobile bar is hidden | Resilience › API errors & responsive | Low | `tests/e2e/profile-or-settings/error-and-responsive.spec.ts` |
| TC-LIVE | Real test account can log in to the live site | Authentication › Login | Medium (opt-in) | `tests/e2e/auth/login.spec.ts` |
### Coverage summary

| Area | Test cases | Count |
| --- | --- | --- |
| Authentication & session handling | TC-01 – TC-15 | 15 |
| Route search, planning & operation | TC-16 – TC-24 | 9 |
| Trip details & actions | TC-25 – TC-32 | 8 |
| Account, history, API errors & responsive | TC-33 – TC-47 | 15 |
| **Total** | | **47** (+ TC-LIVE opt-in) |

## Notes and known limits

- EcoRoute's "fastest/cheapest vs eco route" choice is not a user option in the app: it always plans with
  *P90 safety planning*. The route tests therefore cover what the app does expose: starting and cancelling an
  operation, per-truck routes, search by area, finishing a truck route, truck management and the history calendar.
- The CSV used by the import tests is `test-data/csv/historical-waste-data.csv`. Its dates run to 2026-11-10, so the
  mocked "today" is `2026-11-12` (the app refuses records dated today or later).
- Map tiles (OpenStreetMap) and the Cloudflare analytics beacon are blocked during tests so runs do not depend on
  third-party services.
