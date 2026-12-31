<!-- saffron:start -->
## Saffron end-to-end tests

End-to-end tests are plain-language `.feature` / `.saffron` files under
`features/`, run by Saffron (`npx saffron run`): browser UI tests, and HTTP
API tests in scenarios tagged `@api`. No step definitions exist: an AI agent
records each scenario once; later runs replay at zero tokens.

- Exact step text is the recording's identity: run `npx saffron steps` and
  reuse recorded wordings instead of inventing synonyms.
- Spell `Scenario:`, `Examples:` and the step keywords exactly: Saffron
  refuses most files whose mistyped header would drop a scenario, but a
  header in other words (`Test case:`) over a single step reads as a
  description. The run warns of most and goes on: read what it warns of,
  and check that the run lists every scenario.
- `Then` steps are never healed: write them as the verdict, last. The one
  exception: a database check's query may be healed after a schema
  change; its binds, expected rows and row count never change.
- A line or two under a scenario's name may say what it is for: the agent that
  records and heals reads them. They check nothing: that takes a `Then`.
- Never hand-edit `.saffron/cache/` or `.saffron/proposals/`; change the
  scenario text and re-run. Review with `npx saffron diff`, then
  `npx saffron accept` / `reject`; `accept --all` skips held proposals (`--include-flagged` is for a person who has read their notes, never for an agent).
  People who prefer a window use `npx saffron ui` for the same loop.
- Secrets only as `{env:VAR}` tokens, never in files or `data/`.
- Dates, captures, `{data:...}` and setup come from Saffron itself: write
  a supporting script only when it cannot express a value, as the skill
  describes, and ask first.
- Where every scenario of a `.saffron` feature needs the same sign-in, do
  it once in a `Fixture:` block above them that ends with a `Then` only a
  signed-in person's page passes.
- API tests check responses against the OpenAPI contract pinned in the
  project (`npx saffron api pin`); the `api_contract` MCP tool lists its
  operations. Refer to earlier responses by intent, never by a literal id.
- A message queue, or any system only a library reaches, is tested through a
  helper, a small program that Saffron starts and stops, or a plugin, a ready
  one from npm (`references/helpers.md` of the skill). Both are named in
  `saffron.extensions.json`. Read that page before you add either: ask
  before adding a package, and let a person answer what `saffron plugin
  add` asks.
- Settings (`saffron.config.json`): read `references/config.md` of the skill
  before you change one. Those of the recording agent, its spending limits
  included, go in the block `ai`, what a run keeps in `results`, the commands
  around a run in `hooks` (with `environments`, in the `hooks` of each one that
  needs them); saffron-ai 1.8.4 and older ignore these three. A
  setting the file already has at the top works there: change it where it
  stands, as one in both places stops every command. Run `npx saffron config
  tidy` only when a person asks.
- Database steps (with `db` in `saffron.config.json`; SQL databases,
  MongoDB, DynamoDB and Firestore alike): a step says what should be
  stored in plain words, and the recording agent writes the query. A `Then`
  names the record by a value the scenario wrote (the step's text, an
  Examples column, a `{unique:...}` value a `Given` or `When` writes),
  never just "a customer exists"; on DynamoDB that value is the item's
  key. A `Given` seeds data only with `db.writes` on and the database
  allowlisted; a `When` acts through the app, and writes to the
  database only what the app gives no way to set. With several databases
  (`db.databases`), a step names the one it reads ("in the orders
  database"). A step that says rows eventually go ("should no longer
  exist") waits for them to go; any other absence holds for `db.timeout`.
- Accessibility (beta): `Then the page should have no accessibility
  violations` (or `the "Payment" dialog ...`, or `... no critical or
  serious accessibility violations`) is checked by Saffron itself, in
  those words only, under a `Then` of a browser scenario (never in a
  `Fixture:`). Write it in a scenario of its own, tagged
  `@accessibility-test`, never into a functional one. `saffron run` runs
  both. `saffron run --a11y` checks every page on the way too, and what
  it finds there turns no test red unless `accessibility.failTests` is
  `"always"`; `npx saffron a11y` lists what it found. Fix what it
  names. Accepting a problem (`saffron a11y accept`) and
  `accessibility.failTests` are for a person to decide: neither is a way
  to make a run pass.
- Keyboard focus: `Then the "Email" field should have keyboard focus`
  (or button, link, checkbox for a switch too, tab, list) after a step that
  moves it, in those words, under a `Then` of any browser scenario, with the
  tags your other tests have. To hold an order, press Tab and check the focus, step
  by step.
- What a screen reader reads: `Then the page should have a button with the accessible
  name "Close"`, `the "Email" field should have the accessible description "..."` or
  `the "Email" field should have the accessible error message "..."`, in those words and
  with the whole text, under a `Then` of any browser scenario. When one is red, fix the
  app, not the step.
- The drawing of the focus order: `saffron run --no-agent --filter @accessibility-test`
  runs the accessibility tests alone and draws in the report how Tab goes
  through their pages, for a person to judge. Saffron presses Tab in the app
  there, so run it only where a person asks for the drawing.
- Native apps (preview): scenarios tagged `@mobile` run on an iOS
  simulator, an Android emulator, an Android phone, an iPhone, or a device cloud's real device
  (`mobile` in `saffron.config.json`; a cloud's credentials only in the environment);
  `@ios` or `@android` beside `@mobile` restricts one to a platform (without
  `@mobile` it is a browser tag). Without a `mobile` block,
  `@mobile` runs in the browser, with a note. Tag a browser test of a
  phone-sized page `@mobile-view`, never `@mobile`; tag a native app
  test `@mobile`, never `@mobile-view`. Give each control an
  accessibility identifier: Saffron never acts on the first of several
  look-alikes, and a count reads every item of its list. Look at the
  app's screen with the Mobile MCP tools `init --mobile` registers to find
  each control's label and identifier; Saffron records through its own.
  A drag names what is dragged and where it is dropped; a link that opens
  another app is checked by naming the app in front ("Then Safari opens").
  A web page inside the app is written like any screen, by what it shows
  (no CSS selectors or URL checks). A crash is the app's defect: the red
  says so and keeps its crash report; never write steps around it.
  Several people (`As "name"`) on a device each act on a device of their
  own, so list as many in `devices` as the scenario has people.
- A red scenario: before you run it again, ask why with the
  `explain_failure` MCP tool (or `npx saffron trace "<scenario>" --explain`).
  Ask about every red one first: a run of whole files replaces the
  evidence of all of them. It runs nothing and costs no AI.
  `trace_page` (or `--page <n>`)
  shows the page after step n. Say what you conclude from it, give the
  person the command in its `open`, and never change a `Then` to make it
  pass.
- `npx saffron eject` writes the recordings as Playwright specs the team
  owns from then on (`playwright/`), and `@mobile` scenarios as
  Mobilewright Test specs (`mobilewright/`); run it only when a person
  asks, since the team then maintains those files.
- In a Scenario Outline, a step that acts on a row's value names its
  column (`When I choose the <plan> plan`, never `When I choose the
  recommended plan` when the row decides it). Recording refuses a click,
  tap, drag, switch, checkbox, radio button or option picked by a row's value
  no step so far names. A `Then` about the row's plan names it too.
- Run a subset with `--filter "@smoke and not @wip"`: the operators are
  the words `and`, `or` and `not`.

When asked to create, translate, or edit Saffron scenarios in `.saffron`
or `.feature` files, or to add a helper or a plugin, load the `saffron`
skill and follow its authoring workflow: inspect the relevant UI (or the API's contract for `@api`),
reuse recorded vocabulary, name captures explicitly, and use observable
waits and final assertions.
A working test requires reviewing its verified proposal and passing
the affected scenarios with `--no-agent`. For draft-only requests or
unavailable execution, report the validation still needed.

This authoring workflow does not apply to ordinary application changes
or requests only to run tests, inspect reports, review proposals, or
configure Saffron otherwise. Never hand-edit generated caches or proposals to
make a test pass.
<!-- saffron:end -->
