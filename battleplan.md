# Yafool battle plan

> A human-supervised Yahoo! Auctions listing assistant.
>
> Prepare listings outside Yahoo, use Codex and Playwright to transfer them into the website, verify everything, and stop before the final submission. The human presses **出品する**.

## 1. Goal

Reduce the repetitive clerical work involved in selling selected items on Yahoo! Auctions without turning the process into an unsafe blind bot.

The intended workflow is:

1. Stan chooses an item to sell.
2. Stan photographs it and records anything that cannot be reliably seen in the photographs.
3. Stan and ChatGPT prepare the Japanese title, description, condition notes, price idea, shipping facts, and unanswered questions.
4. The listing is saved locally in a structured, reusable format.
5. Once, manually walk through Yahoo's current listing workflow while recording the page structure, required choices, warnings, and confirmation screen.
6. Build a Playwright adapter that fills the Yahoo form from the structured listing.
7. Codex runs and maintains that adapter, diagnoses page changes, and produces a verification report.
8. Stan reviews Yahoo's final confirmation screen and presses the actual listing button.

The website should become the **delivery target**, not the place where the listing is authored.

## 2. Non-goals for the first version

- No automatic final submission.
- No CAPTCHA solving or bypassing login/security checks.
- No scraping competitors at scale.
- No automatic bidding, messaging, relisting, or transaction handling.
- No invented claims about condition or operation.
- No attempt to support every Yahoo category immediately.
- No polished GUI before the underlying workflow is proven.

A boring reliable tool beats an impressive account-locking machine.

## 3. Responsibilities

### Stan

- Selects the item.
- Takes and orders the photographs.
- Performs physical tests that photographs cannot prove.
- Confirms defects, included accessories, package size, shipping facts, and price.
- Resolves ambiguous category choices.
- Reviews the finished Yahoo confirmation screen.
- Presses the final **出品する** button.

### ChatGPT

- Helps identify what information is missing.
- Drafts conservative Japanese listing copy.
- Separates known facts from assumptions and unanswered questions.
- Helps produce the structured listing file.
- Suggests a photography or testing checklist appropriate to the item type.

### Codex

- Works inside this repository.
- Validates listing data and image files.
- Runs Playwright in visible, supervised mode.
- Repairs selectors or workflow code when Yahoo changes its page.
- Reads logs, screenshots, traces, and failed assertions.
- Never weakens a validation rule merely to make a run pass.
- Never changes listing facts without explicit human approval.

### Playwright

- Provides deterministic browser actions.
- Uses a persistent browser profile after manual login.
- Uploads photographs in the declared order.
- Fills fields and selects options.
- Reads values back from the page.
- Captures screenshots and traces.
- Stops on warnings, unknown states, login challenges, CAPTCHA, or mismatches.
- Stops at the final review/confirmation stage.

## 4. Core design principle

Separate three layers:

1. **Listing facts** — what is true about the item.
2. **Yahoo mapping** — how those facts correspond to Yahoo fields and categories.
3. **Browser adapter** — how the current Yahoo page is operated.

Yahoo will redesign its form. That should require repairing layer 3, not rewriting every listing.

## 5. Proposed repository layout

```text
Yafool/
├─ AGENTS.md
├─ battleplan.md
├─ package.json
├─ playwright.config.ts
├─ items/
│  └─ example-pentax-lens/
│     ├─ listing.yaml
│     ├─ notes.md
│     └─ photos/
│        ├─ 01-front.jpg
│        ├─ 02-glass.jpg
│        └─ 03-mount.jpg
├─ schemas/
│  └─ listing.schema.json
├─ mappings/
│  ├─ categories.yaml
│  ├─ conditions.yaml
│  └─ shipping.yaml
├─ src/
│  ├─ cli.ts
│  ├─ load-listing.ts
│  ├─ validate-listing.ts
│  ├─ prepare-images.ts
│  ├─ report.ts
│  └─ yahoo/
│     ├─ selectors.ts
│     ├─ workflow.ts
│     ├─ fill.ts
│     └─ verify.ts
├─ tests/
│  ├─ fixtures/
│  └─ listing-validation.spec.ts
└─ reports/
   └─ .gitkeep
```

Names are provisional. Do not build a cathedral around them yet.

## 6. Proposed listing format

YAML is the first proposal because it is readable by humans, easy for Codex to edit, and supports multiline descriptions.

```yaml
schema_version: 1

item:
  id: example-pentax-lens
  name: SMC PENTAX-M 50mm F1.7
  language: ja

listing:
  title: "SMC PENTAX-M 50mm F1.7 Kマウント MFレンズ"
  category:
    key: manual_focus_pentax_lens
    yahoo_id: null
    approved_label: null
  condition:
    key: scratches_and_dirt
    notes:
      - "鏡筒に使用に伴う小傷があります。"
  description: |
    SMC PENTAX-M 50mm F1.7です。

    外観には使用に伴う小傷があります。
    詳細は写真をご確認ください。

price:
  mode: auction
  start_yen: 3000
  buy_now_yen: null

shipping:
  payer: buyer
  origin_prefecture: hokkaido
  method_key: easy_delivery_takkyubin
  package_size: 60

photos:
  - photos/01-front.jpg
  - photos/02-glass.jpg
  - photos/03-mount.jpg

facts:
  tested:
    aperture: true
    focus_ring: true
  included:
    - front_cap
  defects:
    - barrel_scratches

needs_review:
  - "Confirm whether a rear cap is included."
  - "Check for fungus with a strong light."

approval:
  facts_approved: false
  copy_approved: false
  yahoo_preview_approved: false
```

Important distinction:

- `facts` records reality.
- `listing.description` is sales copy derived from those facts.
- `needs_review` blocks browser automation until resolved or explicitly waived.

## 7. Item intake workflow

For each item:

### Step A — create the item folder

```text
items/<short-item-id>/
```

### Step B — add photographs

Use numbered filenames so order is explicit:

```text
01-overall-front.jpg
02-overall-back.jpg
03-model-label.jpg
04-defect-scratch.jpg
05-accessories.jpg
```

No reliance on filesystem ordering or EXIF dates.

### Step C — collect physical facts

A category-specific checklist should eventually ask things such as:

- Exact model and variant
- Serial number: include, obscure, or omit
- Working functions tested
- Functions not tested
- Visible damage
- Smell, stickiness, corrosion, fungus, haze, oil, leakage, or other non-obvious defects
- Included accessories
- Approximate packed size and weight
- Shipping restrictions

The system must allow `unknown` and `not_tested`. Those are legitimate facts, not errors to be hidden.

### Step D — draft copy with ChatGPT

ChatGPT should receive:

- photographs
- verified facts
- desired tone
- known flaws
- included accessories
- shipping facts

It should return:

- candidate title
- description
- condition recommendation
- missing-information questions
- claims that require human confirmation

### Step E — human approval

Only approved facts and copy move to Yahoo preview.

## 8. Recording Yahoo's workflow once

Before writing automation, manually perform a sacrificial draft listing while Playwright records the session.

Possible tools:

```bash
npx playwright codegen --save-storage=playwright/.auth/yahoo.json <listing-url>
```

However, generated code is evidence, not production code. It tends to contain fragile selectors and accidental clicks.

During the recording, capture:

- Starting URL
- Login/session behavior
- Every page or modal involved
- Required and optional fields
- Title limits
- Description editor type
- Photo upload behavior and ordering controls
- Category search and category confirmation behavior
- Condition options
- Price modes
- Auction duration/end-time controls
- Shipping payer, origin, method, size, and excluded-region controls
- Dynamic fields introduced by category choice
- Warning banners
- Draft-save behavior
- Confirmation/review screen
- Exact final submission control

Save artifacts under a dated research directory, for example:

```text
research/yahoo-workflow/2026-07-31/
├─ notes.md
├─ screenshots/
├─ trace.zip
└─ generated-codegen.ts
```

Do not commit authentication state, cookies, personal account information, addresses, or private screenshots.

## 9. Selector strategy

Preferred order:

1. Accessible role and visible label
2. Stable form name or explicit test-like attribute
3. Nearby section heading plus field role
4. Carefully documented CSS selector
5. Text position or DOM index only as a last resort

Examples:

```ts
page.getByRole('textbox', { name: '商品名' })
page.getByRole('radio', { name: 'オークション形式' })
```

Avoid giant generated CSS paths such as:

```text
#root > div:nth-child(2) > div > div:nth-child(7) ...
```

Every important selector should have:

- a meaningful name
- a comment describing the expected page region
- a failure message useful to Codex and a human

## 10. Filling strategy

Each field operation should follow this pattern:

1. Locate the expected section.
2. Assert that exactly one intended control is present.
3. Fill or select the value.
4. Wait for Yahoo's dynamic updates to settle.
5. Read the value back.
6. Compare it with the source listing.
7. Abort on mismatch.

Pseudo-code:

```ts
await fillTitle(page, listing.listing.title);
await verifyTitle(page, listing.listing.title);

await chooseCondition(page, listing.listing.condition.key);
await verifyCondition(page, listing.listing.condition.key);
```

The same function that fills a field should not be the only code verifying it. Otherwise both can share the same mistake and congratulate each other.

## 11. Category handling

Category selection is one of the dangerous parts because it may:

- change available condition values
- introduce additional attributes
- affect fees or shipping options
- be silently suggested by Yahoo
- change when Yahoo reorganizes categories

Initial proposal:

- Listings reference a local semantic key such as `manual_focus_pentax_lens`.
- `mappings/categories.yaml` maps that key to a Yahoo category ID and the last approved visible breadcrumb.
- Automation verifies both ID and displayed breadcrumb where possible.
- If the displayed label changes, stop for human approval.
- Never silently accept Yahoo's first automatic suggestion.

Example:

```yaml
manual_focus_pentax_lens:
  yahoo_id: "PLACEHOLDER"
  approved_breadcrumb: "家電、AV、カメラ > カメラ、光学機器 > レンズ > ..."
  approved_at: null
```

## 12. Image handling

First version should do very little automatically:

- Verify that every declared image exists.
- Verify supported file types.
- Reject duplicate paths.
- Preserve declared order.
- Optionally warn about very large files or suspicious dimensions.
- Upload the files.
- Verify the displayed thumbnail count and order.

Later possibilities:

- Make web-sized copies without touching originals.
- Strip location metadata.
- Rotate based on EXIF.
- Detect likely duplicates.
- Generate a contact sheet for review.

No AI object removal or cosmetic defect hiding. We are selling old gear, not laundering evidence.

## 13. Verification report

Every preview run should produce a report, ideally both Markdown and JSON.

Example:

```text
READY FOR HUMAN REVIEW

PASS  8 photographs uploaded in declared order
PASS  title matches listing.yaml
PASS  condition matches approved mapping
PASS  auction start price is ¥3,000
PASS  buyer pays shipping
PASS  origin is Hokkaido
PASS  package size is 60
WARN  category mapping was last approved 91 days ago
STOP  final submission not attempted
```

Artifacts may include:

```text
reports/<timestamp>-<item-id>/
├─ report.md
├─ report.json
├─ confirmation-page.png
├─ trace.zip
└─ browser-console.log
```

Reports may contain private account data, so `reports/` should normally be ignored by Git.

## 14. Hard safety rules

These belong in both code and `AGENTS.md`:

1. Never click the final Yahoo submission button.
2. Never bypass CAPTCHA, login challenges, identity verification, or warnings.
3. Never infer successful operation from photographs alone.
4. Never invent missing facts to satisfy validation.
5. Never alter price, shipping payer, condition, quantity, or category to recover from an error.
6. Never dismiss warning dialogs automatically unless that exact warning has been explicitly classified as safe.
7. Stop if Yahoo displays an unexpected page, modal, or banner.
8. Stop if the category breadcrumb differs from the approved mapping.
9. Stop if the confirmation page cannot be read back reliably.
10. Save evidence before returning control to the human.
11. Authentication material must never enter Git.
12. A selector failure is a maintenance event, not an invitation to click approximately nearby.

## 15. Authentication proposal

Use a persistent local Chromium profile or Playwright storage state created through manual login.

Rules:

- Stan logs in manually.
- The project does not store username, password, recovery codes, or 2FA secrets.
- Auth files live outside Git or in ignored local directories.
- Browser runs headed, not invisibly, during early development.
- On session expiration, stop and ask for manual login.

Possible ignored paths:

```gitignore
playwright/.auth/
user-data/
reports/
research/**/private/
```

Whether Yahoo tolerates a persistent automation profile must be tested conservatively. Do not hammer pages or run parallel sessions.

## 16. Codex operating model

Codex should receive bounded commands, for example:

```text
Validate items/example-pentax-lens/listing.yaml.
Do not modify factual fields.
Resolve only schema or code errors.
Then run the Yahoo workflow in preview mode.
Stop at the confirmation page and report every mismatch.
Never submit the listing.
```

Useful Codex tasks:

- Generate an initial listing file from approved notes.
- Validate listings before browser launch.
- Run unit tests.
- Diagnose failed selectors using traces and screenshots.
- Update the Yahoo adapter after a page change.
- Add a regression fixture for each repaired failure.

Dangerous Codex task:

```text
Make it work and list everything.
```

Do not use that.

## 17. Proposed CLI

First interface can be plain commands:

```bash
# Validate facts, schema, and files only
npm run yafool -- validate items/example-pentax-lens

# Open Yahoo and fill the form, but do not submit
npm run yafool -- preview items/example-pentax-lens

# Inspect a previous run
npm run yafool -- report reports/<run-id>
```

Possible explicit stages:

```text
draft -> facts-approved -> copy-approved -> yahoo-previewed -> manually-listed
```

The tool should refuse to skip required approval stages.

## 18. Testing proposal

### Unit tests

- Listing schema validation
- Price rules
- Required review blockers
- Image ordering and duplicate detection
- Mapping lookup
- Confirmation-value normalization

### Adapter tests

Because testing against Yahoo constantly is risky and brittle:

- Save sanitized HTML fixtures where legally and technically reasonable.
- Build tiny local fixture pages representing important controls.
- Test selectors and fill/verify logic against those fixtures.
- Use live Yahoo only for deliberate supervised checks.

### Failure injection

Test that the tool stops when:

- title is truncated
- price differs
- category label changes
- one image fails to upload
- a warning banner appears
- the session expires
- two matching controls appear
- the confirmation page lacks an expected field

Stopping correctly is a feature.

## 19. First milestones

### Milestone 0 — research and decisions

- [ ] Confirm development machine and browser choice.
- [ ] Choose TypeScript/Node or Python Playwright.
- [ ] Decide whether YAML remains the listing source format.
- [ ] Add `.gitignore` for secrets, reports, traces, and auth state.
- [ ] Create `AGENTS.md` with hard safety rules.

### Milestone 1 — one complete manual listing package

- [ ] Choose one real low-risk item.
- [ ] Photograph it.
- [ ] Create its facts and notes.
- [ ] Draft and approve Japanese copy.
- [ ] Produce the first valid `listing.yaml` manually.

No browser automation yet.

### Milestone 2 — record Yahoo workflow

- [ ] Manually create a draft listing.
- [ ] Record screenshots, notes, and Playwright trace/codegen.
- [ ] Identify required fields and dynamic dependencies.
- [ ] Mark the final submission boundary explicitly.
- [ ] Sanitize and commit only safe research notes.

### Milestone 3 — local validator

- [ ] Define `listing.schema.json`.
- [ ] Validate required facts.
- [ ] Validate image existence/order.
- [ ] Block unresolved `needs_review` entries.
- [ ] Print a clear human-readable report.

### Milestone 4 — first Yahoo preview

- [ ] Launch headed browser with manual authentication.
- [ ] Fill title and description.
- [ ] Upload images.
- [ ] Fill one known category, condition, price, and shipping combination.
- [ ] Stop before final submission.
- [ ] Capture confirmation screenshot and report.

### Milestone 5 — independent verification

- [ ] Read every important value back from the confirmation page.
- [ ] Compare against source YAML.
- [ ] Fail closed on differences.
- [ ] Add traces and structured reports.

### Milestone 6 — repeatability

- [ ] Run a second item without changing core workflow code.
- [ ] Extract reusable category and shipping mappings.
- [ ] Document the human preparation routine.
- [ ] Measure which steps still waste time.

Only after this should we discuss a GUI or multiple-item queue.

## 20. Open questions

1. **Language/runtime:** TypeScript is likely the easiest Playwright path, but Python may fit Stan's existing projects better. Which environment will this primarily run on: Windows 11 or the Debian Beelink?
2. **Browser profile:** Dedicated Chromium profile, installed Chrome, or Playwright-managed Chromium?
3. **Draft behavior:** Should preview runs save a Yahoo draft, or leave the form open without saving? Saving is useful but is itself a remote write action.
4. **Description format:** Plain text only initially, or does Yahoo currently expose formatting worth preserving?
5. **Image preprocessing:** Keep originals untouched and generate upload copies, or upload originals directly?
6. **Serial numbers:** Define per-category rules for showing, partially masking, or omitting them.
7. **Price research:** Keep completely manual initially, or later add an optional research helper that never changes the listing automatically?
8. **Shipping:** Start with one known method and package size family, then expand?
9. **Categories:** Begin with camera gear only, since that is familiar and easier to verify?
10. **Remote side effects:** Apart from final submission, which actions require explicit confirmation: saving drafts, deleting drafts, uploading photos, or changing existing drafts?

## 21. First proposed technical choice

Unless the first Yahoo investigation reveals a reason not to:

- Node.js + TypeScript
- Playwright Test as the browser and assertion framework
- YAML listings validated through JSON Schema
- Zod or Ajv for runtime validation
- Headed Chromium using a dedicated persistent local profile
- No GUI
- One item per run
- Final submission structurally unreachable from normal code

The final submission control should not merely be avoided by convention. The automation should stop before navigating into any function capable of clicking it. If a future manual helper highlights that button, it should live in separate code that is not called by the preview command.

## 22. Immediate next action

Prepare one real item folder with:

```text
items/<item-id>/
├─ notes.md
└─ photos/
```

Then use the real item to design `listing.yaml`. Real dirt exposes bad schemas much faster than imaginary clean examples.
