# Code review: merging a branch into `staging` (dealer-site-template)

Use this for every branch headed for `staging` in this repo. It answers one question: **is the
branch safe to merge?** "Safe" means more than "Git can merge it". This repo is the **engine**
every dealer brand site runs on (`WEBSITE_ENGINE_REPO=base-template` in every environment).
A renderer change here ends up in every dealer's site. It is also drawn in the dashboard's
canvas and checked by Vendure's AI contract, and the storefront wraps itself in its chrome.

The review has five steps:

1. Record the branch facts, and work out **who the change reaches** (§2).
2. Classify the branch: **Functional**, **UI/UX** or **Mixed**.
3. Run the checks for that type, comparing against plain `staging`.
4. Check the gates, then score each parameter out of 10.
5. Give a verdict and the list of fixes.

Rules come from [`CLAUDE.md`](../CLAUDE.md), [`README.md`](../README.md) and the platform docs in
the `vendure` repo. Read:

- [`02-invariants.md`](../../vendure/docs/02-invariants.md): invariants 5–9 are about this repo;
- [`06-website-builder.md`](../../vendure/docs/06-website-builder.md): engine sync, branches, publishing;
- [`07-block-model-reference.md`](../../vendure/docs/07-block-model-reference.md);
- [`13-shift-digital.md`](../../vendure/docs/13-shift-digital.md) for analytics.

---

## 1. Branch facts

```bash
git fetch --all
git rev-list --left-right --count origin/staging...origin/<branch>        # behind / ahead
git log --format='%h %an %ad %s' --date=short origin/staging..origin/<branch>
git diff --stat origin/staging...origin/<branch>
git merge-tree --write-tree --name-only origin/staging origin/<branch>    # exit 0 = no conflicts
git diff --name-only origin/staging...origin/<branch> | cut -d/ -f1 | sort | uniq -c   # which areas
```

Then run these checks:

- **Silent merge resolutions.** If the branch has merged `dev` or `staging` into itself, read `git diff <merge>^1 <merge>` for each such merge. This has happened here: merge `6af0729` dropped `renderer/display-time.mjs` and its spec changes from `29439db`.
- **Renderer version.** `git diff origin/staging...origin/<branch> -- renderer/index.mjs | rg RENDERER_VERSION` shows whether the version moved.
- **Env and secrets.** `git diff --name-only origin/staging...origin/<branch> | rg '(^|/)\.env'` must be empty. Analytics identities in committed files stay `REPLACE_…`.

## 2. Who the change reaches

Work this out before scoring; it sets how careful the rest of the review must be.

| Path changed | Reaches | How |
|---|---|---|
| `renderer/`, `scripts/`, `ai/`, `vercel.json` | **Every existing dealer, in every environment**, once it is on the engine's default branch (`main`) | `syncPlatformFiles` copies these prefixes from GitHub (`PLATFORM_SYNC_PREFIXES`, vendure `website-builder/constants.ts`). **Preview** syncs every time. **Publish** syncs only when `RENDERER_VERSION` differs (`needsPlatformSync`). Files the template dropped are deleted from dealer repos |
| `platform/*.schema.json` | Dealers pinned to a branch of this repo only | Copied with a pinned engine branch; added or updated, never pruned |
| `site/`, `public/`, `dealer.config.json` | **New dealer repos only** | Copied once at creation. Never synced to existing dealers |
| `site/chrome/*`, `site/reset.css` | New dealer repos, **and the storefront's chrome for those dealers** | Served as `/partials/chrome.css` and `/partials/reset.css` |
| `dealer.config.schema.json` | Nobody automatically | It is not in the sync list, although `CLAUDE.md` calls it synced |

What this means for `staging`:

- **`staging` here is not deployed anywhere.** Merging into it reaches no dealer, but merging `staging` into `main` reaches all of them at their next preview: dev, staging and production dealers alike.
- **So review a branch as if it were going to `main`**, and test it on a real dealer repo pinned to it (§3.1).
- **A renderer change with no version bump** is synced on preview but **not on publish**, so live sites drift from what the editor shows.

## 3. Classify the branch

| Type | The branch changes… | Examples |
|---|---|---|
| **Functional** | `renderer/` logic (nodes, validation, data sources, ops, widgets, consent, analytics), `scripts/` (build, validate, export-schemas), `ai/` (the AI prompt contract), `vercel.json`, `platform/` schemas, the block model | A new block, a prop, a data source, a build output, a validator rule |
| **UI/UX** | Only presentation: `renderer/blocks.css`, `site/chrome/*`, `site/reset.css`, demo `site/` content, markup that changes no data or contract | A spacing fix, a header style, a demo page |
| **Mixed** | Both, or presentation that changes the editor's canvas, the storefront's chrome, or SEO and analytics output | A new block with its CSS; a header markup change the storefront wraps |

Any change under `renderer/` or `scripts/` affects the whole fleet. Score it as **Functional** at
least, even when it is a CSS-only edit to `renderer/blocks.css`.

**When in doubt, call it Mixed.**

## 4. Checks

### 4.1 Always: baseline, merged tree, and real dealer repos

Score against plain `staging`, not against nothing. A branch is responsible only for **new** failures.

```bash
SP=<scratch directory>          # outside the repo
git worktree add --detach $SP/wt-base  origin/staging
git worktree add --detach $SP/wt-merge origin/staging
git diff origin/staging...origin/<branch> | git -C $SP/wt-merge apply
for d in wt-base wt-merge; do ln -s "$PWD/node_modules" $SP/$d/node_modules; done
```

In **each** tree:

```bash
npm run check                                   # validate → test → build
npm run schemas && git diff --exit-code renderer/block-schemas.json
```

**Existing content** is what a renderer change can break, so validate and build at least one
real dealer repo against **both** trees and compare the output. For example, use
`../sunsate_international_v3`, which has many blocks, components and custom widgets:

```bash
node scripts/validate.mjs --root <dealer-repo> > ../$(basename $PWD).validate.out 2>&1
```

- Real repos already carry errors and notes against today's renderer. Diff the two outputs; don't expect zero.
- Then build the dealer repo with each tree's renderer and diff `dist/`. Unexplained differences in pages the branch didn't mean to touch are regressions.

**The sibling copies must match after the change:**

```bash
# dealer-dashboard's canvas copy
(cd ../dealer-dashboard && node scripts/sync-renderer.mjs --check --template ../dealer-site-template)
# vendure's AI-contract block catalogue
(cd ../vendure && node scripts/sync-block-catalogue.mjs --check --template ../dealer-site-template)
# the storefront's analytics head emitter (renderer/analytics-bootstrap.mjs)
(cd ../bznrd-vendure-subsite && node scripts/sync-analytics.mjs --check --template ../dealer-site-template)
```

A branch that changes a vendored file opens the matching sync branch in each repo. List them in
the PR. Vendure's sync is `website-builder:sync-catalogue`; the dashboard's is
`renderer:sync`; the storefront's is `analytics:sync`. All three read the template from disk.
**Dealers read it from GitHub**, so nothing reaches a dealer until the branch is pushed (`06`).

**Test on a real site.** In dev or staging, apply this repo's branch to a test dealer from the
Templates picker. That writes `platform/engine.json` and pins the dealer to the branch. Then
preview and check the result:

- in the dashboard canvas;
- on the preview URL;
- under `/store` (the storefront wearing this branch's partials).

Remove the pin afterwards: re-apply the default branch, or run `websiteSyncPlatformFiles(branch: "main")`.

When done: `git worktree remove --force $SP/wt-base $SP/wt-merge && git worktree prune`.

### 4.2 Functional checks

**Saved-content compatibility.** Saved node trees live in dealer repos and are migrated only when read.

- [ ] No block type is removed or renamed. An unknown type fails `validate`, and the dashboard refuses the repo or opens it with holes.
- [ ] No prop is renamed or removed without migration code in `renderer/nodes.mjs` or an alias. An unknown prop is only a warning and is **dropped**, so its content quietly disappears from every dealer at their next preview.
- [ ] New props are optional with defaults, so existing trees render exactly as before.
- [ ] Node tree rules hold: `version: 2`, ids never renumbered, `row` holds only columns totalling 12, widgets have no children, exactly one `contentArea` per template, and an `entireSite` or `allPages` template exists.

**Engine propagation:**

- [ ] `RENDERER_VERSION` (`renderer/index.mjs`) is bumped for any change under `renderer/`. Without it, publish doesn't sync.
- [ ] `renderer/block-schemas.json` is regenerated (`npm run schemas`) and committed.
- [ ] Deleting a file under a synced prefix is intended. The sync deletes it from every dealer.
- [ ] A change only new sites should get goes in `site/`, `public/` or `dealer.config.json`. One every site needs goes in a synced prefix. The PR says which and why.

**Platform rules:**

- [ ] The builder writes only `site/`, `public/` and `dealer.config.json` (invariant 5). Nothing in `renderer/` or `scripts/` expects a hand-edited dealer file elsewhere.
- [ ] The canvas draws the node tree through this renderer (invariant 6). Every layout has a **no-JS, in-flow state**, because the canvas runs no site JS.
- [ ] Published sites stay static (invariant 8). Nothing finds a site from `x-forwarded-host` (invariant 9).
- [ ] Libraries, not literals:
  - every lead uses `{"type":"form","formId"}`, and no lead button opens a built-in form;
  - buttons are `ctaId`s and nav uses `menuId`;
  - locations, hours and inventory come from widgets or data sources;
  - colours and sizes come from tokens;
  - news uses `postsList`.
- [ ] Menus use `page` + slug, and `type:"inventory"` with a `ref`. Never write `/store/...` as a URL.
- [ ] No hand-written `data-bz-*` attributes. `customHtml` only when unavoidable, with the reason in the PR. Coded widgets carry no `<script>`, `<iframe>`, `<form>` or inline handlers, and use token variables only.
- [ ] Forms: a live form has `notifications`, and specific rules come before the catch-all. `pdpContext` only on product-page forms. `roleId` uses the stable codes.
- [ ] Redirects come from Admin. No hand-edited redirects in `vercel.json`.

**Partials contract** (the storefront consumes these: `bznrd-vendure-subsite/app/utils/partials.server.ts`):

- [ ] Every file under `/partials/` keeps its name, and `manifest.json` keeps `contractVersion`, `rendererVersion`, the route→chrome table, `brand` and `icons`. Files: `header.html`, `footer.html`, `header--<tpl>.html`, `footer--<tpl>.html`, `tokens.css`, `reset.css`, `blocks.css`, `chrome.css`, `chrome.js`, `widgets.js`, `analytics.js`, `consent.js`, `consent-gate.js`, `fonts.txt`.
- [ ] A change to the shape of a partial bumps `contractVersion`, and the storefront handles both versions.
- [ ] `chrome.css` and `chrome.js` don't break the storefront: check `/store` PLP, PDP and checkout on the test dealer. Selectors stay scoped, and nothing styles the storefront's `[data-app-root]`.
- [ ] Phone numbers and emails are linked once, never inside another link (`contact-links.mjs`).

**Analytics and consent:**

- [ ] No provider names in `renderer/` or `scripts/`; everything comes from `platform/analytics.json`. To check: build with no `analytics.json` and consent off, then `rg 'shiftdigital|__BZ_SD__|googletagmanager' dist/` must find nothing.
- [ ] Shift Digital names come only from `vendure/src/plugins/bznrd-shift-digital/sd/`.
- [ ] With no `platform/consent.json`, the build output is unchanged.
- [ ] A production build (`BZ_DEPLOY_ENV=production`) still refuses a `REPLACE_` analytics identity.
- [ ] A change to `renderer/analytics-bootstrap.mjs` is synced to the storefront in the same release.

### 4.3 UI/UX checks

- [ ] **Widths.** Check the test dealer at **320, 390, 480, 640, 1024, 1100, 1280 and 1920px**, either side of the 480, 640 and 1100px breakpoints. Mega menus collapse below 1100px. No sideways scroll at 320px.
- [ ] **Both surfaces.** Check the published page and the dashboard canvas, which must match (`surface:diff` / `canvas:shape` in the dashboard's review doc), plus `/store` wearing the chrome.
- [ ] **Tokens.** Colours, sizes and fonts come from tokens. No literals in `blocks.css` that a dealer can't theme.
- [ ] **Accessibility.**
  - `prefers-reduced-motion` and `focus-visible` rules are kept.
  - Images keep `alt`, `width` and `height` (`html.mjs` `image()`).
  - Headings stay in order and landmarks stay in place.
  - Menus and widgets work by keyboard.
  - Contrast at least 4.5:1.
- [ ] **SEO.**
  - `<html lang>`, canonical and `og:*` are present.
  - Draft pages are `noindex`.
  - The business and rooftop JSON-LD still validates.
  - `sitemap.xml`, `robots.txt` and `llms.txt` list the right URLs.
- [ ] **Performance.**
  - No new render-blocking resources, and fonts listed in `fonts.txt`.
  - Image sizes set, so nothing shifts as it loads.
  - Partials stay small, since the storefront fetches them (`max-age=300, swr=86400`).
- [ ] **Demo content.** A change to demo `site/` content in this repo affects only new dealers. It still has to pass `validate`.

### 4.4 Mixed

Do both lists. Then check the seam: what the block model accepts is what the canvas draws, what
Vendure's AI contract allows, and what the storefront's chrome expects.

## 5. Gates

**Any one of these makes the verdict "Don't merge"**, whatever the scores add up to.

| Gate | Applies to |
|---|---|
| Merge conflicts not resolved on the branch | All |
| A new `validate`, `test` or `build` failure, or a `block-schemas.json` diff after `npm run schemas` | All |
| More `validate --root` errors on a real dealer repo, or unexplained `dist/` changes, than the baseline | Functional, Mixed |
| A block type removed or renamed, or a prop renamed or removed, without migration in `nodes.mjs` | Functional, Mixed |
| A `renderer/` change without a `RENDERER_VERSION` bump | Functional, Mixed |
| A vendored file (renderer, block catalogue, analytics emitter) changed with no sync branch in the consuming repo | Functional, Mixed |
| A partial renamed or removed, or a manifest field changed, without a `contractVersion` bump and storefront support | Functional, Mixed |
| A provider name in `renderer/` or `scripts/`, or an invented Shift Digital name | Functional, Mixed |
| A lead button that opens a built-in form, or a hand-written `data-bz-*` attribute | All |
| A layout with no no-JS, in-flow state | UI/UX, Mixed |
| Any `.env*` file, a credential, or a real analytics identity in the diff | All |

## 6. Scorecard

### 6.1 What a score means

| Score | Meaning |
|---|---|
| **10** | No concern, and you verified it |
| **8–9** | Minor; fine to merge, fix later |
| **6–7** | Fix soon; merge only if the fix is tracked |
| **4–5** | Fix before merging |
| **1–3** | Serious; the branch needs rework |
| **0** | Broken |
| **N/A** | Does not apply to this branch; leave it out of the average |

Score only what you checked. Put the evidence in the "Why" column. A score backed only by
reasoning gets an **(R)**.

### 6.2 Parameters and weights

The weight says how much a parameter counts for each branch type: 3 = critical, 2 = important,
1 = minor, — = usually N/A.

| # | Parameter | What it asks | Functional | UI/UX | Mixed |
|---|---|---|---|---|---|
| 1 | Merge mechanics | Does it merge into current staging without conflicts? How far behind is it? Did a merge on the branch silently drop work? | 1 | 1 | 1 |
| 2 | Build and test safety | Any new `validate`, `test`, `build` or `schemas` failures against the baseline? | 3 | 3 | 3 |
| 3 | Saved-content compatibility | Do existing dealer trees validate and render the same? Is there migration for renames? | 3 | 2 | 3 |
| 4 | Fleet propagation | Version bump, sync prefixes, intended deletions, new-repo vs fleet placement | 3 | 2 | 3 |
| 5 | Copy sync | Dashboard renderer, Vendure catalogue and storefront analytics emitter in step, with their sync branches | 3 | 1 | 3 |
| 6 | Partials contract | Storefront chrome files and manifest unchanged, or versioned and supported | 2 | 2 | 3 |
| 7 | Behaviour changes | Do existing sites look and work the same, or as announced? | 3 | 3 | 3 |
| 8 | Correctness and intent | Does it do what the branch set out to do, including edge cases? | 3 | 2 | 3 |
| 9 | Editor fidelity | The canvas matches the published page; no-JS in-flow state; nothing the editor can't draw | 2 | 3 | 3 |
| 10 | Security | No secrets, static output, safe coded widgets, no `x-forwarded-host`, safe headers in `vercel.json` | 2 | 1 | 2 |
| 11 | Analytics and consent integrity | Data-driven providers, Shift Digital names, consent gating, production identity guard | 2 | 1 | 2 |
| 12 | UX and design consistency | Tokens, breakpoints, widths, chrome under `/store` | 1 | 3 | 3 |
| 13 | Accessibility | Reduced motion, focus, alt and dimensions, keyboard, contrast | 1 | 3 | 2 |
| 14 | SEO | Meta, canonical, JSON-LD, sitemap, robots, `llms.txt`, `noindex` on drafts | 1 | 2 | 2 |
| 15 | Performance | Page weight, render-blocking resources, layout shift, partial size | 2 | 2 | 2 |
| 16 | Maintainability | Fits the renderer's modules, no duplicate mechanisms, no `customHtml` where a block exists, accurate comments | 2 | 2 | 2 |
| 17 | Test coverage | `renderer.spec.mjs` cases for new behaviour and migrations; validator rules for new constraints | 3 | 1 | 3 |
| 18 | Documentation | `CLAUDE.md` and README rules, `vendure/docs/06`, `07` and `02` (invariant 7 version) updated together | 2 | 1 | 2 |
| 19 | Commit, PR hygiene and rollback | Clear messages; the PR names who it reaches; can it be reverted before `main`, and how a bad engine is rolled back across dealers | 2 | 1 | 2 |

**Overall score** = sum(score × weight) ÷ sum(weight), over the parameters that apply. Round it to one decimal place.

### 6.3 Verdict

| Overall score | Gates | Verdict |
|---|---|---|
| ≥ 8.0, and no parameter below 6 | All pass | **Merge** |
| ≥ 6.0, or one or more parameters below 6 | All pass | **Merge after fixes**: list them, then re-review the fixes only |
| < 6.0 | — | **Don't merge**: rework |
| Any | Any gate fails | **Don't merge** |

---

## 7. Report template

Copy this into the PR or the review thread.

```markdown
## Review: `<branch>` → `staging` (dealer-site-template)

**Type:** Functional | UI/UX | Mixed — <one line on why>
**Reaches:** every dealer (synced prefixes) | new repos only | pinned dealers only
**Verdict:** Merge | Merge after fixes | Don't merge — **<overall>/10**

### Branch facts
- Ahead / behind staging: <n> / <n> · authors and dates: <…>
- Files changed by area: renderer <n> · scripts <n> · site <n> · public <n> · other <n>
- RENDERER_VERSION: <old> → <new> | unchanged
- Test merge: clean | conflicts in <files>
- Merges on the branch reviewed for dropped work: <yes / n/a>

### Evidence
| Check | Baseline (staging) | Merged |
|---|---|---|
| `npm run check` | | |
| `schemas` diff | | |
| `validate --root <dealer-repo>` errors / notes | | |
| dealer `dist/` diff | — | <pages changed> |
| dashboard `renderer:check` | | |
| vendure catalogue `--check` | | |
| storefront `analytics:check` | | |
| pinned test dealer: canvas / preview / `/store` | — | |

### Sync branches
| Repo | Sync command | Branch / PR |
|---|---|---|
| dealer-dashboard | `renderer:sync` | |
| vendure | `website-builder:sync-catalogue` | |
| bznrd-vendure-subsite | `analytics:sync` | |

### Gates
- [ ] <each gate that applies>: pass | **fail** — <why>

### Scorecard
| # | Parameter | Weight | Score | Why |
|---|---|---|---|---|
| 1 | Merge mechanics | | | |
| … | … | | | |
| | **Overall** | | **x.x** | |

### Fixes before merge
1. <specific change, with file and line>

### Not checked
- <anything you could not test, and why>
```

---

## Appendix: known state of `staging` (2026-11-10)

Re-check these; they go out of date. A branch is not marked down for them.

- **This repo's own checks are clean.** `npm test` passes 220/220, and `validate` passes with one note (the `REPLACE_` placeholders).
- **`staging` is 9 commits ahead of `main`**, so all of them reach the fleet at the next `staging → main` merge.
- **`RENDERER_VERSION` has been `4.25.0` since `4e76d64` (Oct 1).** Later renderer changes did not bump it, including the consent and contact-links work.
- **The dashboard's vendored renderer has drifted:** `blocks.css`, `contact-links.mjs`, `index.mjs`, `shell.mjs` and `widgets.mjs`.
- **The storefront's analytics emitter has drifted** (its `analytics:check` exits 1). The storefront's pre-commit hook runs `prettier --write` on staged `.js` files and reformats the vendored copy. Until that file is excluded from Prettier, every commit to it breaks the byte-for-byte check.
- **There's no CI.** Every check above is manual.
- **Stale docs and paths:**
  - `vendure/docs/02-invariants.md` still says "verified at 4.24.0";
  - `CLAUDE.md` calls `dealer.config.schema.json` synced, which it isn't;
  - the sibling scripts' default template paths (`../template-1`, `../base-template`) don't exist in this workspace.
- **Known SEO gaps:**
  - `llms.txt` hard-codes `/blog/` while the sitemap uses `blogBase`;
  - `robots.txt` always says `Allow: /`;
  - `dealer.config.json` points to `/logo.svg` and `/og-default.jpg`, which are not in `public/`.
