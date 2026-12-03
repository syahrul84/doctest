# Changelog

## Unreleased (0.1.0)

Not released yet: being tested on real projects first.

Fixes from the first long run on a real project:

- facts gives a page only the calls it makes (fingerprint v8, up-to-date guides carry over): a shared screen that
  builds its address from its props gets its own kind's route (`endpoints[role].forgot`, `` `/${kind}-permit/…` ``,
  `taxEndpoint(kind)`; without a kind prop, the kind the page's key starts with), a function guarded for another role
  (`if (props.role !== 'selfcare') return`) and names that are only imported no longer count as calls, an address
  written in code matches only routes of its call's method and prefers routes with parameters in the same places
  (`project/${id}` is not `project/business-hour`), a word against a parameter and a parameter against a word no
  longer match (`…/jobsheet/{id}` is not `…/{ticketId}/comment`), and a contract field built by a helper
  (`endpoint: unitChild('unit-owner')`) is read. Calls to `…/accept-quotation` and similar name their action (Accept,
  Confirm, Complete, Close, Assign…) instead of Add.
- cases and write_test use the test file that already holds the target's doctest rows, so replace and new rows work
  when an older doctest wrote them into a same-named test class elsewhere.
- Chrome that starts too slowly, or finds its profile locked by a crashed Chrome, is started again (3 tries, stale
  locks cleared); a profile another open Chrome still uses is named in the error.
- Guide site: inner pages a list page opens (no menu entry of their own, e.g. a lease-out's detail and variation) sit
  under that page: nested in the side menu and on the contents page in its chapter, and listed with links under
  "Pages inside this page" at the end of the parent's guide. Related guides names that are a guide's title become
  links. Nothing in the guide sources changes.
- The page-facts cache survives doctest updates: it is keyed on the facts format (fingerprint version), not the build.
- `accept` (MCP and `doctest accept`): guides listed as changed that pass check against their page as it is now are
  marked up to date again and leave the queue; the rest stay, with their first error. For guides marked changed by
  something global (a locale file, a new fingerprint version), not by their page.
- Fixes from the next irems run: test names PHPUnit's printer cut at the terminal width no longer make passing rows
  "did not run" (a `docker exec` run line gets `-e COLUMNS=250`, local runs COLUMNS, and a cut name still counts for
  the one row it can be); `doctest login` counts a sign-in that only gives a stored token a new value, sees httpOnly
  cookies, and accepts a session already stored when the sign-in page sends the window on; a locale change no longer
  makes every guide stale or every page be read again (a page is read again only when the texts of its own i18n keys
  changed; fingerprint v7, up-to-date guides carry over); validation rules are read from the class's helper methods
  the action calls and from a `$rules` variable (`Validator::make($request->all(), $rules)`), never from the messages
  argument, and an endpoint whose rules cannot be read leaves its invalid:/boundary: rows alone; write_test can remove
  a method's only row and add its replacement in one call.
- Speed: codemap's answers are kept between tool calls and between doctest processes while git sees no code change
  (facts 20 s → under a second, cases 4 s → 0.1 s on a 1,500-page app); each test file's coverage is read once until
  it changes. write_test takes `tests: [...]`: several targets written and run in ONE test run. `[tests] parallel =
  N` lets N test runs go at once, each with its own `{slot}` database (doctor warns without `{slot}`). write_doc takes
  `markdown_file`; facts takes `brief: true`. run_tests repairs empty data providers older versions left. doctest's
  own unit tests no longer write into ~/.doctest (reports, caches).
- Tests: each row is judged by its own data set in the run (coloured output is read, a key printed with spaces
  for underscores is still matched); a row that did not run is not kept, and a run where no row ran (an invalid
  data provider, a file that does not parse) rolls the write back; a removed row says why (file:line and
  PHPUnit's message). The run loads only the target's test file, the write and run hold the test runner, and test
  files are written whole, so another worker's half-written file cannot break a run; `{filter}` inside
  `sh -c '…'` is quoted for the inner shell. A target with only bug rows keeps its method as a helper (no empty
  data set); a row sent again with or without `bug` moves between the two providers; removing every row and
  replacing the body in one call writes the method anew; `method_php` loses any DataProvider attribute of its
  own and is refused with a second function. Same-named controllers get their own test files (by namespace).
- Test work: a route parameter needs a not_found case only when the action looks a record up with it (a bound
  model, find/findOrFail…), not for flags or labels; extra rows (returns:<value>, state:, filter:, a rule doctest
  does not list) are not called obsolete; package routes (controllers outside the app's composer namespaces, like
  Passport's oauth/*) are not test targets; `write_test skip` and `[tests] exclude` take targets out; claiming
  again hands back unworked items to the end of the queue, claims last an hour and `renew` keeps them; cases and
  write_test read coverage the way status does.

- check: `--changed` (guides git sees changed) and route keys or guide paths narrow it; page facts are built once per
  page and cached between runs; the progress line says about how long is left. A missing action section is an
  error only for the page's own call whose control is on screen (disabled controls do not count), otherwise a
  warning; a bold name that is a text of the app but not seen on the page is a warning.
- write_doc rebuilds only the pages a save touches (the page, its side-menu neighbours, its other languages, the
  indexes and search), not the whole site.
- `retake` takes stored screenshots again in parallel (all, by page pattern or ids); a shot whose element appears
  late is tried twice. `doctest login` succeeds only after the window leaves every sign-in page and the app stored a
  session. Report pages pick their definition from the kind they pass (`downloadReport('asset-fsr')`).

- Shared screens: a route's props (`kind`) flow down to the components that pass them on; template parts and script
  branches for another kind (`v-if="kind === 'x'"`, `kind === 'x' ? a() : b()`) and what a parent's boolean props
  hide (`<List approval />`, `:new-to="approval ? null : …"`) are left out; components only those parts render are
  not followed; the running router's component wins over the route files'.
- Endpoints: a shared API module's call counts only when the page calls that function or method
  (`customerApi.list`); a composable function the page never uses adds nothing; a call matched to a route by its
  URL's ending is a guess and gives way to the page's own contract, and an address under another kind's contract base
  is not the page's; base functions (`${base(id)}/x`) and optional parts (`${editing ? `/${id}` : ''}`) are read.
- Button evidence comes from what the page's templates show (not script strings or generic list shells, which count
  only through the action props they are given).

- Pages from the running app's router: routes that helper functions build (`...pair({...})`) are pages too, and
  every page gets its route props (`{kind: "department"}`), which pick a shared screen's API. Read once with headless
  Chrome and cached until a route file changes; `[app] live_routes = false` turns it off.

- claim: `kinds` narrow the queue instead of widening it (`shot`/`shots` both mean screenshot items); a page's
  screenshot item waits only for its own guide and translations; an empty answer rebuilds the queue once; an item
  whose page doctest no longer lists leaves the queue; writing a process guide answers the process suggestion.
- Screenshots: any portal's sign-in page counts as signed out; shoot_pages refuses identical images for different
  pages; Chrome gets a free debugging port (never the app's); a fixed colour scheme (`[screenshots] color_scheme`,
  light by default); a page that does not finish loading is opened again; params may be numbers.
- Pages: a route whose path an earlier route already uses is not a page; module names that differ only in
  punctuation share one folder; frames that wrap content are followed further for labels; i18n keys named anywhere in
  a page's code count as labels; API paths built at run time are read from the contract object that names the page,
  `${kind}` paths and the functions a page imports (as possible calls).
- Actions: a POST to a delete path (or with a "deleted" message) is Delete, a GET is never Post, a create call on a
  page with no Add is Edit; success messages are expected in the guide only when the page shows the API's message.
- Translations: their own words for the template lead-ins (**What you should see:**) are accepted, and a link to a
  translation not written yet is a warning. The jobs page gets the queued jobs, commands and schedule from the app.

- Text first, screenshots after: guides are written without screenshots (a `<!-- shot -->` line marks each place);
  `shoot_pages` takes every page's opening screenshot in parallel without the AI and puts it in every language's
  guide; `shots:<page>` items ask for the action screenshots once the writing is done. A guide short of
  screenshots is a warning, not a refusal, and screenshots do not make translations stale.
- Screenshots no longer hang for 15 minutes: Chrome calls time out after 60 s, a shot after 90 s, page dialogs are
  answered, and route containers (`<router-view/>` only) are not pages. `shoot` returns the image only with
  `show: true`; crops below the fold of a layout's scroll box work, and a blank image is refused.

- A shot that lands on the sign-in page no longer says "session expired" when it is not: it names the request the
  server refused (401/419) or safe mode refused, and the worker's browser starts again from the saved session, so
  later shots keep working (before, every later shot of that worker failed).
- Calls to another portal's API reached through shared code (an admin layout reaching selfcare endpoints) are not
  the page's actions.

- A page's actions come only from its own components; actions reached through shared screens, layouts or API
  modules are listed as possible and are not required unless the page shows the button.
- Fewer required screenshots: the page, one form shot for Add and Edit, one per other action; `<!-- no-data -->`
  for pages with no records.
- Safe mode for screenshots (on by default): saves are refused while shooting; `allow_saves` and `[screenshots]
  allow` to opt in.
- Chrome: restarted when its connection drops; Chromes left behind are stopped; `doctor` loads a real page.
- Masks: `hide`, shadow roots, re-applied on re-render, regex `(?i)`, a note for masks that matched nothing.
  Steps: `wait_text`, `scroll`; `fill` clears the field. `shoot` accepts a flat spec and says when it retook a
  stored one.
- Work queue: `queue` (guides or tests) and `portals` filters on `claim`, `status` and `plan`, applied when an item
  is handed out; page facts cached between runs, so a repeat `status` reads only changed pages.
- A page's fingerprint covers only what its guide depends on, so upgrading doctest no longer marks every guide stale
  (guides checked with the old format carry over).
- Content checks: bold labels may hold ">" (a menu path is split only at " > "); form fields count by their name
  (Name, Code); column headers and dialog texts set in scripts count as screen text; messages given as i18n keys are
  shown as their text; only sentence-like success messages are expected in the guide.
- System document: module facts list the endpoints the module's pages call (controller, permissions, fields), the
  controllers, the tables of their models, the jobs they dispatch and the menu permissions; the server block is only
  in the start page, configuration and architecture facts.
- Translations reuse the primary language's screenshots (`[screenshots] per_language = true` retakes them per
  language from the stored specs in one call); screenshots are saved as lossless WebP (same pixels, about 70%
  smaller than PNG on a real project) and `doctest shrink` converts existing PNGs and updates the guides that
  reference them.

- MCP server and CLI for Laravel + Vue 2/3 projects, built on codemap.
- User guide per page and per language, one guide per portal, checked against the real screen (labels, buttons,
  messages), with a section per action and screenshots; published alone from `document/guide` (e.g. at `/docs`).
- System document: start page with server setup from scratch, architecture, configuration, API, database, jobs,
  modules.
- PHPUnit tests with data providers, one row per case; cases already covered by existing tests are never written
  again; obsolete rows flagged; failing rows removed or kept as known bugs.
- Code points to fix: N+1 queries, missing indexes, unoptimised queries and Vue code, failing tests.
- `verify` validates a change; scopes `changes`, `branch`, `all`; progress percentages; parallel AI workers via
  `claim`.
- Problem reports (`doctest reports`, MCP `report_problem`) filed as GitHub issues only after confirmation;
  `doctest update` from GitHub releases; `doctest doctor`.
