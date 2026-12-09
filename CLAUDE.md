# accessibility-pattern-api — Claude operating instructions

## What this repo is

A11y Context's **corpus** and **documentation site**. Two things live here, intentionally co-located:

1. **The corpus** — WCAG-derived accessibility patterns and global rules, structured for selective retrieval by AI coding agents. Source of truth lives under `patterns/<stack>/`.
2. **The documentation site** — Docusaurus 3.7 deployed to Vercel at https://a11y-context-project.vercel.app, sourced directly from `patterns/` plus hand-authored content in `website/docs/`.

What does NOT live here:

- **Installable skill artifacts** (SKILL.md files, ZIPs) live in [`a11y-context/a11y-context-skills`](https://github.com/a11y-context/a11y-context-skills). This repo's build pipeline pulls from that repo to generate per-skill ZIP downloads.
- **Experimental variants** from the 9-variant evaluation are in [`a11y-context-archive`](https://github.com/a11y-context-archive) as read-only historical artifacts.

## Repository layout

```
patterns/                            ← corpus (source of truth)
  web/react/
    patterns.json                    ← machine index (catalog)
    components/                      ← one .md per component pattern
    global_rules.md                  ← cross-cutting rules (Foundations)
    component-gallery.md             ← generated from patterns.json (prebuild)
    foundations.md
    release-notes.md
  ios/swiftui/                       ← LIVE stack (SwiftUI components, beta)
    patterns.json                    ← machine index (generated)
    components/                      ← one .md per SwiftUI component
    global/global_rules.md           ← Foundations
    component-gallery.md             ← generated from patterns.json (prebuild)
  android/compose/                   ← LIVE stack (Jetpack Compose components, beta)
    patterns.json                    ← machine index (generated)
    components/                      ← one .md per Compose component
    global/global_rules.md           ← Foundations
    component-gallery.md             ← generated from patterns.json (prebuild)
    release-notes.md
  android/compose-tv/                ← LIVE stack (Compose on Android TV, Google TV, Fire TV; Foundations only, beta)
    patterns.json                    ← machine index (generated)
    global/global_rules.md           ← TV Foundations
    release-notes.md

website/                             ← Docusaurus site (sourced from patterns/)
  docs/
    getting-started/                 ← Getting Started + AI-coding-agents branch + QA-testing branch
    troubleshooting/
  DESIGN-SYSTEM.md                   ← A11y Context design system (theme source of record)
  patternDisplayNames.json           ← id → display name per stack (presentation only; corpus title stays original)
  src/pages/index.js                 ← landing page
  src/css/custom.css                 ← theme tokens + component CSS
  src/theme/                         ← swizzled components (Navbar, CodeBlock, DocItem page-head, TOC, Footer)
  src/components/NavbarSearch/       ← search combobox
  remark/                            ← build-time markdown transforms (see § Presentation layer)
  static/                            ← static assets served at site root
    downloads/                       ← generated ZIPs (prebuild; gitignored)
  scripts/
    generate-patterns-json.js        ← prebuild: regenerates each stack's patterns.json from its .md
    generate-component-gallery.js    ← prebuild: regenerates every stack's component-gallery.md
    generate-skill-downloads.js      ← prebuild: clones skills repo, builds ZIPs
  .skills-cache/                     ← clone target for skills monorepo (gitignored)
  docusaurus.config.js
  sidebars-*.js

LICENSE                              ← Apache 2.0
CONTRIBUTING.md                      ← contributor terms + scope rules
README.md
```

## Where to write what

| Goal | File location |
|---|---|
| Add a new component pattern | `patterns/<stack>/components/<pattern-id>.md` + add an entry to `patterns/<stack>/patterns.json` |
| Revise an existing pattern | edit `patterns/<stack>/components/<pattern-id>.md` directly; bump `catalog_revision` in `patterns.json` |
| Update a global / foundational rule | `patterns/<stack>/global_rules.md` |
| Site content (Getting Started, troubleshooting, etc.) | `website/docs/<section>/...` |
| Landing-page copy | `website/src/pages/index.js` |
| Site theme / design system | `website/DESIGN-SYSTEM.md` (spec) → `website/src/css/custom.css` + `website/src/theme/` swizzles |
| Component display name (sidebar / h1 grouped label) | `website/patternDisplayNames.json` — NOT the corpus `title` |
| On-page pattern layout (Selection cards, section order, intro lines) | `website/remark/pattern-sections.js` — build-time; not authored in the `.md` |
| Build pipeline change | `website/scripts/` + wire into `website/package.json` `prebuild` |

**Do NOT hand-edit:**
- `patterns/<stack>/component-gallery.md` between the `gallery:start` / `gallery:end` markers — regenerated by `npm run gen:gallery`
- `website/static/downloads/*.zip` — regenerated by `npm run gen:downloads`

## Build pipeline

`npm run build` (from `website/`) runs Docusaurus build. Before that, the `prebuild` chain runs in order:

1. `generate-component-gallery.js` — reads `patterns.json`, regenerates the catalog table in `component-gallery.md`
2. `generate-skill-downloads.js` — clones [`a11y-context/a11y-context-skills`](https://github.com/a11y-context/a11y-context-skills) into `website/.skills-cache/`, walks `skills/<platform>/<variant>/`, reads each SKILL.md frontmatter to determine the canonical name, generates `static/downloads/<canonical-name>.zip`

Both run automatically on Vercel build. Run manually with `npm run gen:gallery` or `npm run gen:downloads`.

## Presentation layer (site theme) — build-time; do NOT author into the corpus

The site's look is a **standalone design system** — `website/DESIGN-SYSTEM.md` is the source of record — applied via CSS tokens (`custom.css`), swizzled Docusaurus components (`src/theme/`), and two **build-time remark transforms**. The key thing to understand before touching a pattern or the site:

- **`website/remark/pattern-sections.js`** restructures each component pattern's raw Markdown into the on-page layout at build time: merges `Use When` / `Do Not Use When` into "Selection" cards, injects website-only intro lines, reorders/renames sections, drops the H1 + "Pattern ID" line. **Authors write the plain 6-H2 pattern Markdown per `schema/pattern-template.md`; the site injects the presentation.** Never hand-author the on-page structure into the `.md`, and note the `.md` still carries the raw H1 / Pattern ID line (dropped only in the render).
- **`website/remark/foundation-rules.js`** transforms Foundations pages (hides each rule's `id`, renders `scope` as pills, "Don'ts" → "Donts").
- The swizzled `src/theme/DocItem/Content/index.js` renders the page-head (eyebrow / breadcrumb / H1 / summary) from front matter.

**Gotcha — register the remark plugins on EVERY platform docs instance** in `docusaurus.config.js` (`beforeDefaultRemarkPlugins`). Missing one leaves that platform's pages unstyled (raw Pattern ID, no cards) — this is how iOS was silently broken for a while. All platform instances (`web-react`, `ios`, `android`) must carry both plugins.

**Display names.** `website/patternDisplayNames.json` maps `stack → { pattern-id → display name }` (e.g. `button.basic` → "Button (Basic)"). The sidebar, the h1/breadcrumb, the browser tab title, and the generated gallery read it, falling back to the corpus `title`. **This keeps the machine-readable corpus `title` original** — never rename a pattern's corpus `title` for a display tweak; add a `patternDisplayNames.json` entry instead. The map is platform-scoped because ids repeat across stacks (web `button.basic` ≠ iOS `button.basic`).

## What never to commit

Listed in `.gitignore`, repeated here for visibility:

- `website/build/` — Docusaurus build output (Vercel builds from source)
- `website/.skills-cache/` — clone of the skills monorepo; re-fetched on every build
- `website/static/downloads/` — generated ZIPs; regenerated by prebuild
- `node_modules/`, build caches, `.DS_Store`

## Pattern format and conventions

Three canonical references — **read all three before authoring or revising a pattern**:

- **`CONTRIBUTING.md`** — license + contribution terms, scope (what fits the corpus), high-level authoring checklist, the versioning convention.
- **`schema/pattern-template.md`** — the format (frontmatter contract, section order, bare template to copy).
- **`schema/style-guide.md`** — the conventions (per-section guidance, prose rules, boilerplate formulas, Customizable typology, Golden Pattern code rules, definition of done, write-like-this examples).

**Authoring an iOS/SwiftUI pattern?** Also read **`schema/ios-component-taxonomy.md`** — the full component list, the `family.variant` naming convention, the settled button/row/link family boundaries, and where each technique lands (component vs `global.*` rule). It keeps iOS families and names consistent across the corpus.

**Authoring an `android/compose` pattern?** Also read **`schema/android-component-taxonomy.md`** — the full component list with each entry's status, the naming convention (Android follows the name an engineer would search for, usually Material's, which diverges from iOS deliberately), the settled boundaries, the wave plan, and two lists that will save a rewrite: the **verified trap list** of Compose behaviors that are not what they look like, and the **unverified claims** still awaiting a device check. Do not promote an unverified claim to a Must Have without checking it.

Its opening section carries the idea the whole stack rests on, and is the thing to read first: a pattern's unit is the smallest thing with a complete accessibility contract, which on Android is almost never one composable. It is the checkbox plus its label plus the row that owns `toggleable`.

Existing patterns under `patterns/web/react/components/` are good shape references. `button.basic.md`, `dialog.modal.md`, and `accordion.basic.md` cover the typical variations (simple component, focus-managed component, hierarchy-dependent component).

## What goes in the corpus

Patterns and rules derived from WCAG 2.2 AA, WAI-ARIA, the ARIA Authoring Practices Guide (APG), and other public accessibility standards. Golden Patterns use standard HTML, ARIA, and framework-standard primitives.

## `patterns.json` is generated

The catalog file at `patterns/web/react/patterns.json` is **regenerated** by `website/scripts/generate-patterns-json.js` from the .md files in `components/` plus the top-level `catalog-meta.json`. The generator runs in `prebuild`. **Do not hand-edit `patterns.json`** — author the .md frontmatter and body sections only.

Per-pattern `latest_version` lives in the .md frontmatter; `catalog_revision` lives in `patterns/web/react/catalog-meta.json`. Patterns with `status: draft` or `status: deprecated` are excluded from the generated catalog. New patterns are authored **`status: beta` from the start** — the unmerged PR branch (not a status flag) isolates work in progress, so `draft` is rarely needed. See `CONTRIBUTING.md` § Status ladder.

## Versioning — REQUIRED protocol for Claude

The full convention (semver rules, what counts as MAJOR/MINOR/PATCH, what doesn't bump) lives in `CONTRIBUTING.md` § Versioning. The protocol below is the **behavioral version** for any Claude session working in this repo. **Do not skip it on corpus edits.**

### On every corpus edit (under `patterns/`)

Before suggesting `git add`, `git commit`, or `git push`, surface a versioning decision for each touched pattern file. For each touched file, propose:

1. **What changed** — one-line summary
2. **Recommended `latest_version` change** — **X.Y.Z because <reason>** using the semver rules in CONTRIBUTING § Versioning (MAJOR: removed/breaking; MINOR: added Must Have / Customizable / aliases / semantic clarification; PATCH: typo/wording/clarification with no requirements change; no-bump: pure corpus-wide typography sweep)
3. **Recommended `catalog_revision` bump** — always for any commit that touches the corpus
4. **Release notes entry** — one line per changed pattern, ready to paste into `release-notes.md` under the new catalog version heading

Example proposal form:

> Before committing, recommend:
> - `dialog.modal.latest_version`: `0.1.1` → `0.2.0` (MINOR) because the Customizable section was reframed and an inline `(required)` label was removed — semantic clarification of an existing Must Have.
> - `catalog_revision`: `0.2.0` → `0.3.0`.
> - Release notes entry under `## 0.3.0 — 2026-06-28`: "Dialog (Modal) → 0.2.0 — Customizable reframed to preferred-vs-fallback; (required) labels removed."
>
> Approve?

### On contributor PRs

When reviewing pull requests from contributors that touch the corpus, check:

1. Each touched pattern's `latest_version` has been bumped appropriately for the kind of change.
2. `catalog_revision` has been bumped.
3. `release-notes.md` carries a new entry under the bumped catalog version with one line per changed pattern.

If any of these are missing or wrong-category, write a PR review comment with the specific recommendation, e.g.:

> `button.toggle.latest_version` was not bumped, but this PR adds a new Must Have. Recommend `0.2.0` → `0.3.0` (MINOR). Also add a release-notes entry under the bumped catalog version.

**Do not commit or approve corpus changes — own or contributor — until version bumps and release notes are aligned.**

## GitHub workflow surfaces

When proposing PRs or filing issues in this repo, use the templates:

- `.github/pull_request_template.md` — auto-loaded on every PR; carries the versioning + quality checklist. Make sure the version-bump items are checked off; CI catches misses but the checklist catches them earlier.
- `.github/ISSUE_TEMPLATE/bug_report.md` — for inaccuracies or technical issues.
- `.github/ISSUE_TEMPLATE/new_pattern_proposal.md` — for proposing a new component pattern; landing scope and sibling boundaries here before authoring saves rework.

CI (`.github/workflows/build.yml`) runs prebuild + build on every PR and verifies `patterns.json` and `component-gallery.md` are in sync with the `.md` sources. Contributors must run `npm run prebuild` locally and commit the regenerated files before pushing — the drift check fails otherwise.

`.github/CODEOWNERS` auto-assigns `@jsweetdude` as reviewer on every PR.

**No AI attribution in PRs or commits.** Do not add the "🤖 Generated with Claude Code" footer (or any Claude/AI attribution or Co-Authored-By line) to PR bodies or commit messages in this repo. This overrides the default Claude Code behavior of appending it.

## Cross-repo context

- **Skills monorepo:** [`a11y-context/a11y-context-skills`](https://github.com/a11y-context/a11y-context-skills) — installable rule/skill artifacts. The Downloads page pulls from here at build time.
- **Archive org:** [`a11y-context-archive`](https://github.com/a11y-context-archive) — 11 read-only repos from the original 9-variant evaluation, kept for historical reproducibility. Two carry supersession banners (`claude-rule-skill-local`, `claude-rule-skill-http`).
- **Vault (private):** John's private project tracker, decisions log, and authoring canon (style guide, workflow, improvement notes) live at `~/01 - Projects/A11y-Context-Project/` and `~/01 - Projects/A11y-Context-Project/authoring/`. Not in this repo by deliberate choice — see [decisions log entry 2026-06-04](https://github.com/a11y-context/...). May migrate to a public `authoring/` directory in this repo if multi-contributor authoring scales up (open question).

## Authoring workflow (when adding a new component pattern)

The canonical workflow currently lives in John's vault at `authoring/authoring-workflow.md` (private). The shape, summarized:

1. **Outline** — author identifies the component, its use cases, and its `Use When` / `Do Not Use When` boundaries
2. **Pattern draft** — write the pattern markdown following `schema/pattern-template.md` and the style guide
3. **AT verification** — maintainer (or author with AT access) verifies the pattern with VoiceOver / NVDA / keyboard against a working implementation. Iterates the pattern markdown until behavior is correct.
4. **Strip to golden** — reduce the verified implementation to a minimal Golden Pattern fragment for inclusion in the pattern markdown
5. **Register** — add to `patterns.json`; bump `catalog_revision`; verify the gallery rebuilds; commit

External contributors: follow [`CONTRIBUTING.md`](./CONTRIBUTING.md) and the `schema/pattern-template.md` format. Reference existing patterns for shape. AT verification is handled by the maintainer as part of PR review.

## License

Apache 2.0 — see [LICENSE](./LICENSE). Contributions are licensed under Apache 2.0 per [`CONTRIBUTING.md`](./CONTRIBUTING.md).
