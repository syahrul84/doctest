# Changelog

## [Unreleased]

## [0.1.1] - 2026-12-10

- `write_test` no longer rolls back camelCase test methods (`test_getAllChecklistItems_route`) whose rows pass: they
  are matched to PHPUnit's printed name ("get all checklist items route").
- `run_tests` with no filter runs doctest's tests a few files at a time instead of one filter of every method, which
  PHPUnit answered with "No tests found".
- Locks use the system's file locks: a doctest that was killed no longer leaves lock files that make later
  `write_test` calls wait.
- Windows (x86-64) download in the release.

## [0.1.0] - 2026-12-04

First release. doctest keeps a Laravel + Vue 2/3 project's user guide, system document and PHPUnit tests current,
with Claude doing the writing over MCP. It never calls an LLM itself: it works out what is missing or stale, gives
Claude the facts (from [codemap](https://github.com/syahrul84/codemap)), checks what Claude writes against the real
page, takes the screenshots, runs the tests and builds the HTML. Tested on a 1,500-page Laravel + Vue app before
release.

- **User guide:** one page per screen in each configured language, one guide per portal (admin, tenant, vendor…),
  static HTML under `document/guide/` that stands alone so the server can publish it. Inner pages a list page opens
  (a record's detail, its variations) sit under that page in the menu and contents.
- **Facts for each page:** its real labels, texts, menu path, the API calls it makes with their validation rules,
  permissions and messages, and the actions they give (Add, Edit, Delete, Approve…). `write_doc` refuses bold UI
  names the page does not have.
- **Screenshots:** headless Chrome with each portal's own sign-in (`doctest login`, OTP is fine), every page's
  opening shot in parallel (`shoot_pages`), action shots from a spec, real data masked.
- **System document:** `document/index.html` with installing on a real server from scratch, architecture,
  configuration, API, database, jobs and one page per module.
- **PHPUnit tests:** one parameterised test per route or method with a data provider row per case (`ok`, `guest`,
  `forbidden`, `not_found`, `invalid:<field>:<rule>`, …), never a case twice (hand-written and laravel-parity tests
  count). Several targets written and run in one test run; `[tests] parallel` runs tests side by side, each with its
  own database. Failing rows are removed with PHPUnit's message, or kept as `doctest-bug` when the app is wrong.
- **Staying current:** `status` and `plan` list what is missing or stale since the last run, on the branch, or in the
  whole system; a guide goes stale only when its own page changes. `accept` marks guides changed by something global
  up to date again when they still pass `check`.
- **Checks:** `check` for CI and pre-commit, `verify` for a change (affected tests, doctest's tests, problems on the
  changed lines), code to fix as `file:line — problem: reason. Fix: …` (N+1 queries, missing indexes, `env()` outside
  config, `v-for` without `:key`…).
- **Several Claude sessions at once:** work items are claimed, so parallel workers do not repeat each other.
- **Problems with doctest itself** are kept on your machine (`doctest reports`) and sent as a GitHub issue only when
  you choose to. `doctest update` installs the latest release after checking its SHA256SUMS.
- Ready-made programs for macOS (Apple Silicon, Intel) and Linux (x86-64, ARM64), or build with Cargo.
