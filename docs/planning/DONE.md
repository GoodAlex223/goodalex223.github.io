# DONE

**Last Updated**: 2026-12-28 (Name, headline and intro)

Completed tasks for the portfolio project.

---

## 2026-12-28

### Name, headline and intro

**Plan**: [docs/archive/plans/2026-12-28_name-and-headline.md](../archive/plans/2026-12-28_name-and-headline.md)
**PR**: [#79](https://github.com/GoodAlex223/goodalex223.github.io/pull/79) — **MERGED** `ce3e7bd` (2026-12-28)
**Summary**: The site now says "Oleksii Minakov, Python Developer · AI-assisted development with Claude Code", as the resume and the GitHub profile do. Brief 1 of 2; the project cards, skills and resume download are brief 2.
**Key Changes**:
- `index.html`, `404.html`, `site.webmanifest`: name, headline, tagline, About, page title, share tags and JSON-LD; expected values in `tests/seo/meta-tags.spec.js` changed first
- `og-image.svg` / `og-image.png`: new name and headline, no Backend / IoT / Web row, rendered with Inter
- LinkedIn link off the site and out of the docs until the profile is ready (BACKLOG 🔵 has the return item)
- Two dead links that failed `check-links` and so blocked every deploy: the dropshipping source link is removed (private repo), Media Viewer points at `media-viewer-public`
- `.github/workflows/deploy.yml`: `test` job pinned to `ubuntu-24.04`, because Playwright 1.58.2 cannot install its browsers on the new `ubuntu-latest`
**Verification**: `main` run `52282886056` passed all 6 jobs including `deploy`; the live page, share picture and `projects.json` were checked at desktop and phone width. The owner refreshed the LinkedIn and Telegram previews (both show the new name and picture) and asked Google to index the page again
**Task-completion EXTRACT**: 1 new 🔵 (LinkedIn back), 1 new 🟡 (Playwright upgrade), 4 new 🟤 (old wording outside the brief; no render script for the share picture; WebKit modal axe flake; WebKit card-link flake)

---

## 2026-06-20

### deploy.yml PR Trigger (Monday — Group D)

**Plan**: [docs/archive/plans/2026-06-20_deploy-pr-trigger.md](../archive/plans/2026-06-20_deploy-pr-trigger.md)
**Spec**: [docs/archive/specs/2026-06-20_deploy-pr-trigger-design.md](../archive/specs/2026-06-20_deploy-pr-trigger-design.md)
**PR**: [#78](https://github.com/GoodAlex223/goodalex223.github.io/pull/78) — **MERGED** `9309015` (2026-06-20); PR CI verified green (gate ✅, `deploy` skipped on the PR event)
**Summary**: Monday Group D — run first and isolated because CI-workflow edits carry deploy blast radius. Added a `pull_request: branches: [main]` trigger so the full gate (`lint → build → check-links + test + lighthouse`) runs on PRs to main, closing the `statusCheckRollup: 0` gap where PRs #65/#66/#68/#69/#70 had no checks attached and regressions surfaced only post-merge. The naive "just add `pull_request:`" was avoided two ways: an explicit `deploy`-job guard (so it never deploys from a PR/feature branch) and ref-scoped concurrency (so PR runs stop sharing the serialized `pages` deploy lane). brainstorm→spec→plan→inline execution; the change is self-verifying because `pull_request` runs the workflow from the PR's merge ref, so the new trigger fires on its own PR.
**Key Changes**:
- `.github/workflows/deploy.yml` — three coordinated hunks: (1) `pull_request: branches: [main]` added to `on:`; (2) `concurrency` ref-scoped to `${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` (main deploys stay serialized and are never cancelled mid-flight; PR runs are independent and a new push cancels the stale run); (3) `if: ${{ github.ref == 'refs/heads/main' && github.event_name != 'pull_request' }}` guard on the `deploy` job (belt-and-suspenders alongside the unversioned `environment: github-pages` gate).
**Verification**: PR #78 run `27870530329` (`event: pull_request`) — `lint`/`build`/`check-links`/`test`/`lighthouse` all ✅ and `deploy` **skipped**; the PR's `statusCheckRollup` is now populated (the gap is closed). Workflow YAML parsed locally via `js-yaml`; `actionlint` had no runnable npm executable, so it was skipped per the plan (live PR run is the authoritative gate). Post-merge confirmed: push-to-`main` run `27880179591` (merge `9309015`) ran all 6 jobs green including **`deploy: success`** — the guard does not over-block.
**Task-completion EXTRACT**: 2 new 🟤 — scope `pages: write`/`id-token: write` down to the `deploy` job so PR runs are least-privilege (conf 40); mark the new PR checks **required** on the `main` branch-protection rule so a red PR can't merge (conf 45, repo-settings action). Out-of-scope by design: no `paths-ignore`, no permissions refactor, no `node-version` bump.

---

## 2026-06-17

### Archived-Doc Dead-Link Cleanup `[batch]` (Cleanup Week #1 — Group E)

**Plan**: [docs/archive/plans/2026-06-17_archived-doc-dead-links.md](../archive/plans/2026-06-17_archived-doc-dead-links.md)
**Spec**: [docs/archive/specs/2026-06-17_archived-doc-dead-links-design.md](../archive/specs/2026-06-17_archived-doc-dead-links-design.md)
**PR**: pending (branch `docs/archived-dead-links`)
**Summary**: Friday Group E (the week's light buffer day) — repaired every dead `docs/superpowers/` navigational pointer in the archived plans and added a repo-local CI/pre-commit guard so they can't recur. Brainstorming widened the WEEKLY scope from the 2 named files to a comprehensive 8-file sweep (the same defect existed in 6 more archived plans) and reframed the un-shippable item-3 ("fix the upstream `writing-plans` template" — plugin cache, out of repo) into `scripts/check-archived-links.js`. Surgical rule: fix navigational pointers (`**Spec:**` header, footer `Spec:`/`Plan:`/`Pass 1:`, `**Design spec**:` cross-ref) only; leave historical command text, the validator denylist literal, the external `rating_bot` ref, and the `2026-03-27` migration record untouched. Subagent-driven execution (4 tasks, two-stage spec+quality review each); opus whole-branch review returned Ready-to-merge. Verification was manual reproduction (no `scripts/` test harness — Group C/D precedent): guard RED (19) → GREEN across the sweep. A finishing-phase gap check (prompted by an open PR #73 BACKLOG item) caught one wrapped pointer the line-anchored guard missed (`2026-06-10:15`, a `## Spec` header with the link on the next line); the guard was hardened to catch markdown-link label/href forms and the miss fixed.
**Key Changes**:
- New `scripts/check-archived-links.js` — scans `docs/archive/**/*.md` (working-tree read) and fails on dead `docs/superpowers/` pointers in three forms: `NAV_POINTER` (a `Spec:`/`Plan:`/`Pass 1:`/`Design spec:` label at line start), `LINK_LABEL` (a markdown link whose label is a `docs/superpowers/(specs|plans)/` path — catches pointers wrapped onto a continuation line), and `LINK_HREF` (a markdown link whose href targets `superpowers/`). Two-entry `ALLOWED_FILES` allowlist (the `2026-03-27` migration record + this cleanup's own plan, which quotes dead-link examples). Wired into `package.json`, the CI `lint` job, and the husky pre-commit hook (`if/fi`, fires on staged `docs/archive/` files) — mirroring `validate-backlog`/`check-backlog-structure`.
- Swept 20 navigational pointers across 9 archived plans: 19 across 8 plans in the main pass (`2026-04-05`, `2026-04-16`, `2026-04-20` [label-only], `2026-04-28`, `2026-05-02`, `2026-05-09`, `2026-05-16`, `2026-06-07`) plus 1 wrapped pointer in `2026-06-10_backlog-drain-cleanup-week.md:15` caught in the finishing-phase gap check. Each retargeted to the real archived file (hyphen→underscore dates, markup preserved).
- `CLAUDE.md`: new "Archived-Doc Link Hygiene" Key-Patterns subsection (rule, 3 detection forms, allowlist, wiring) + sibling-enumeration consistency edits (build-commands table, CI/CD summary, `scripts/` architecture line). Plus a base `chore:` commit finishing the orphaned auto-memory marker/config removal (pre-existing working-tree edits, user-approved bundling).
**Resolved BACKLOG items**: 3 closed in 🟤 — the PR #73 `2026-06-10` stale-label item (fixed + guard hardened to catch the wrapped-pointer class), the restructure-docs cross-ref item (navigational pointers fixed; historical bash commands + the design-spec's intentional refs preserved by design), and the `2026-04-28` test-stability cross-ref item.
**Task-completion EXTRACT**: 2 new 🟤 follow-ups — guard reads the working tree vs. the git index the sibling guards use (cross-guard consistency, conf 35); upstream `superpowers` templates still emit `docs/superpowers/` hyphen-date paths so the root cause recurs each task (conf 40, can't fix in-repo). Net 🟤: 3 resolved − 2 new = −1.

---

## 2026-06-16

### Documentation Accuracy Sweep `[batch]` (Cleanup Week #1 — Group B)

**Plan**: [docs/archive/plans/2026-06-16_doc-accuracy-sweep.md](../archive/plans/2026-06-16_doc-accuracy-sweep.md)
**Spec**: [docs/archive/specs/2026-06-16_doc-accuracy-sweep-design.md](../archive/specs/2026-06-16_doc-accuracy-sweep-design.md)
**PR**: pending (branch `docs/accuracy-sweep`)
**Summary**: Thursday Group B of Cleanup Week #1 — a verify-first documentation-accuracy pass over the five planned items. Ground-truth verification (2026-06-16) showed the list was a mix: 3 genuinely-real `ROADMAP.md` edits, plus 4 items closed without edit (1 already-done, 2 sync-owned/accurate, 1 obsolete). Only `ROADMAP.md` received content edits; CLAUDE.md AUTO-MANAGED regions were left to `/auto-memory:sync` by design (no real drift remained — the `check-backlog-structure` sync already landed in `687940a`).
**Key Changes**:
- `docs/planning/ROADMAP.md`: removed the duplicate trailing `*Last updated*` footer (the `**Last Updated**` header field is retained as the single date); added a v1.5/v1.1 parallel-development footnote (v1.5 feature commits date to 2026-01-28, predating v1.1's 2026-02-10 Bing item, despite the later "Completed 2026-03-21" label); switched the Quality & Hardening cross-links to bare-name form (`[WEEKLY.md](WEEKLY.md)`) and added an HTML comment documenting the in-progress→completed phase-header transition convention.
**Resolved BACKLOG items**: 9 closed across the 🟤 bucket — 5 DONE (`check-backlog-structure` sync via `687940a`; v1.5 footnote; duplicate footer; cross-links; transition comment), 3 WON'T-DO (DONE "zero extra" verified correct in scope — it describes migration parity, with the 3 EXTRACT follow-ups documented separately in the same entry; 2× Shell Gotchas reword sync-owned + accurate), 1 OBSOLETE (checkout@v4→v6 target observability item pruned in Group A).
**Task-completion EXTRACT**: 2 new 🟤 follow-ups — tracking-doc item bodies citing absolute line numbers drift (conf 50); pruning an item can leave a dangling self-referential tracker (conf 40, `[possible-dup-of: Prevent prune-on-audit backlog re-accumulation]`). Net 🟤: 9 resolved − 2 new = −7.

---

## 2026-06-14

### Script Robustness & Observability `[batch]` (Cleanup Week #1 — Group C)

**Plan**: [docs/archive/plans/2026-06-14_script-robustness.md](../archive/plans/2026-06-14_script-robustness.md)
**Spec**: [docs/archive/specs/2026-06-14_script-robustness-design.md](../archive/specs/2026-06-14_script-robustness-design.md)
**PR**: pending (branch `chore/script-robustness`)
**Summary**: Wednesday Group C of Cleanup Week #1 — six small defensive/observability edits across two standalone CI scripts, **no happy-path behavior change**. Verification was manual reproduction (stray-file `dist`, non-git temp dir, isolated git fixture repo) since the repo has no `scripts/` test harness; all 5 CI gates green (lint, build, check-assets 29/0, validate-backlog OK, check-backlog-structure OK). Low-confidence item 4b (spec-targeted fix-guidance, conf 30) was kept in-scope per brainstorming rather than deferred as a Cleanup-Week won't-do. Subagent-driven execution with two-stage (spec + quality) review per task; final whole-branch review returned Ready-to-merge.
**Key Changes**:
- `scripts/check-assets.js`: `checkDistPreflight()` now wraps `readdirSync` in try/catch so a missing, non-directory (stray file), or empty `dist/` all yield the clean "dist/ missing or empty" message instead of a raw `ENOTDIR` stack trace (Edit B); the redundant `existsSync` pre-check was dropped and the JSDoc/message reconciled to "missing or empty" (was "incomplete", Edit C); added a `YELLOW` color constant and recolored the recoverable stale-hash `Hint:` label RED→YELLOW (Edits A + E); `extractJsonRefs()` JSDoc now documents the non-object guard (Edit D).
- `scripts/validate-backlog-paths.js`: `console.warn` on the inner-catch (git-entirely-unavailable) working-tree fallback so the silent degradation is observable in CI logs (Edit F); per-violation subtree detection that suggests `docs/archive/specs/` vs `docs/archive/plans/` from the offending path, with the documented `[matched: <path>]` substring preserved verbatim so CLAUDE.md stays accurate and no docs files were touched (Edit G).
- Spec + plan archived to `docs/archive/{specs,plans}/` (underscored-date convention); the plan's spec cross-link updated to the archived path to avoid a fresh `docs/superpowers/` dead link.
**Resolved BACKLOG items**: 6 checked off in 🟤 Auto-Generated — fix-guidance for spec-targeted violations (Edit G), `console.warn` on `readBacklog()` fallback (Edit F), `checkDistPreflight()` non-directory guard (Edit B), `checkDistPreflight()` JSDoc-vs-message wording (Edit C), `extractJsonRefs()` JSDoc non-object guard (Edit D), restyle stale-hash hint label (Edit E).
**Task-completion EXTRACT**: 3 new 🟤 follow-ups — EACCES bare-`catch` swallow (conf 30); cross-file `→`/numeric-escape style nit (conf 20); `FORBIDDEN_ORIGIN_PATHS` comment subtree note (conf 25). Net 🟤: −6 resolved / +3 new.

---

## 2026-06-12

### Test Infrastructure Cleanup `[batch]` (Cleanup Week #1 — Group D)

**Plan**: [docs/archive/plans/2026-06-12_test-infra-cleanup.md](../archive/plans/2026-06-12_test-infra-cleanup.md)
**Spec**: [docs/archive/specs/2026-06-12_test-infra-cleanup-design.md](../archive/specs/2026-06-12_test-infra-cleanup-design.md)
**PR**: pending (branch `test/infra-cleanup`)
**Summary**: Tuesday Group D of Cleanup Week #1 — drained the remaining fixed-timeout smells from the Playwright suite, added an automated guard for the test↔production IntersectionObserver constant contract, and tied off PR #71 lineage/consistency debt. All 6 spec items delivered (4 planned + 2 approved scope extensions). After this branch the only `waitForTimeout` calls left in `tests/` are the documented-intentional ones (`setTheme` 400ms ×3 POMs, the 50ms pre-delay in `waitForAnimationComplete`). The design-spec §5 hypothesis of a reduced-motion modal close-button focus gap was investigated with a throwaway probe and found **not real** — `transitionend` still fires under reduced motion because `css/main.css:244` forces `transition-duration: 0.01ms !important`, so the focus handler runs and the close button receives focus; no entry filed.
**Key Changes**:
- `tests/utils/timing.js`: removed unused `getAnimationDuration()`/`getStaggerDelay()`; exported `SCROLL_OBSERVER_THRESHOLD`/`SCROLL_OBSERVER_ROOT_MARGIN_BOTTOM` (single-sourced into `waitForScrollAnimations`'s `page.evaluate` arg); added generic `waitForOpacity(locator)`; restored the stagger-budget JSDoc lineage.
- `tests/utils/timing-guards.spec.js` (new): 2 guards — runtime `IntersectionObserver`-intercept asserting the production config matches the mirror constants (exactly one observer); filter-hidden regression that `waitForScrollAnimations` resolves while hidden cards are in-viewport (precondition asserts the hang condition is genuinely present). Both mutation-checked.
- `tests/pages/ModalPage.js`: `expectOpen()` and `clickCard()` now use `waitForOpacity` (dropped the fixed 300ms wait + the hand-rolled inline poll).
- `tests/{modal,form,filter}/axe-scan.spec.js` + `tests/filter/reduced-motion.spec.js`: added `waitForScrollAnimations(page)` to reduced-motion paths for structural consistency (add-the-call decision, superseding the planned comment-the-omission nit).
- `tests/modal/url-hash.spec.js`: replaced 2× `waitForTimeout(500)` in the negative tests with deterministic waits (`Promise.all([waitForResponse(projects.json), goto])` + JS-init signal; init signal + `waitForAnimationComplete`).
- Validation: full lint clean; `npm test` 603 passed / 4 skipped (only environmental WebKit-OOM-under-4-worker failures — green single-worker, and CI pins `workers: 1`); flake-confidence repeat runs 270 + 288 passed, zero flakes. Subagent-driven execution with two-stage (spec + quality) review per task; final whole-branch review returned Ready-to-merge.

---

## 2026-06-10

### Backlog Drain & Cleanup-Week Bootstrapping 🏆 (Weekly Challenge — Cleanup Week #1)

**Plan**: [docs/archive/plans/2026-06-10_backlog-drain-cleanup-week.md](../archive/plans/2026-06-10_backlog-drain-cleanup-week.md)
**Spec**: [docs/archive/specs/2026-06-10_backlog-drain-cleanup-week-design.md](../archive/specs/2026-06-10_backlog-drain-cleanup-week-design.md)
**Log**: [docs/planning/cleanup-week-log.md](cleanup-week-log.md)
**PR**: pending (branch `chore/backlog-drain-cleanup-week`)
**Summary**: Monday Group A of the first-ever Cleanup Week. Audited the 31 "prune-on-audit candidate" rows pinned in the restructure classification artifact's Audit sign-off (line 376) — items written `- [ ]` but shipped without being checked off — against current code/file state + DONE.md + git. Pruned 31 verified-done items (🟤 24 · 🔵 5 · 🟡 2), including the 2 restructure follow-ups that described this drain task itself; kept 2 genuinely-open items (annotated). Recorded Cleanup Week #1 in a new durable `docs/planning/cleanup-week-log.md` with a post-drain baseline (🟤 130 / 62% of 211 open) for the 2–3-week threshold-recalibration window; threshold number deferred to a ~2026-06-30 recheck.
**Key Changes**:
- `docs/planning/BACKLOG.md`: pruned 31 verified-done rows across 5 domain clusters (modal, feature/perf, lint/commit tooling, validator, asset-checker) plus the 2 self-referential restructure follow-ups; removed 10 emptied `### From …` sub-headers; "Last Updated" bumped. Bucket counts 🔵 72→67 · 🟡 16→14 · 🟤 154→130 · total 242→211.
- `docs/planning/cleanup-week-log.md` (new): Cleanup Week #1 entry — trigger state, pre/post-drain counts, the SP-vs-item-count trigger-units observation, recheck ~2026-06-30. Indexed in `docs/README.md`.
- Kept 2 genuinely-open items, annotated in BACKLOG: the `.gitignore` trailing-newline nit (confidence 0 — audit confirmed it is still present, so NOT pruned) and the asset-checker extractor extension (row 197 — not shipped).
- `CLAUDE.md`: the auto-memory commit hook synced the AUTO-MANAGED build-commands/architecture/conventions regions to document the `check-backlog-structure` guard (commit `687940a`). This pre-empts the CLAUDE.md portion of Thursday's Group B "check-backlog-structure drift" item — Group B should verify and close that item's remaining parts (Shell Gotchas wording, BACKLOG `@v6` parenthetical).
- Scope held to the sign-off candidates + the 2 self-tracking entries; no code/doc *fixes* (Groups B–E own those). Plan + spec archived to `docs/archive/`.
- Task-completion EXTRACT: 2 new 🟤 follow-ups added (Cleanup-Week trigger-units calibration; prevent prune-on-audit re-accumulation), so net 🟤 130 → 132 / total 211 → 213.
**Resolved/Pruned BACKLOG items**: 31 — rows 1–5, 10, 11, 22, 87, 105, 115, 126, 127, 129, 148, 178, 181–187, 193–196, 198, 199, plus the 2 "From Backlog Restructure (2026-06-08)" self-tracking follow-ups. Kept open (annotated): row 122 (.gitignore newline, conf 0) and row 197 (extractor extension). Pruned lines remain recoverable via git history.
**Lessons Learned**: 22 of the 24 pruned 🟤 were already-shipped PR-review follow-ups (PRs #66–#72) never checked off — confirming the source-split's premise that the bulk of 🟤 was backlog-hygiene lag, not unaddressed debt. The audit also caught a candidate that was NOT actually done (`.gitignore` newline), validating the "verify, don't assume" discipline. The auto-memory commit hook resolved adjacent CLAUDE.md drift as a side effect — useful, but it means a Cleanup-Week branch absorbs a little Group B doc-sync work; flagged for Thursday.

---

## 2026-06-08

### Backlog Restructure — Source-Split + Weekly Quotas + Lossless-for-Open Migration

**Plan**: [docs/archive/plans/2026-06-07_backlog-restructure.md](../archive/plans/2026-06-07_backlog-restructure.md)
**Spec**: [docs/archive/specs/2026-06-07_backlog-restructure-design.md](../archive/specs/2026-06-07_backlog-restructure-design.md)
**Classification (Pass 1, user-audited)**: [docs/archive/specs/2026-06-07_backlog-restructure-classification.md](../archive/specs/2026-06-07_backlog-restructure-classification.md)
**PR**: pending (branch `chore/backlog-restructure`)
**Summary**: Restructured the 990-line `docs/planning/BACKLOG.md` from a topical+origin hybrid into a source-split file — a pinned `## 📌 Process Rules` block plus three source buckets (🔵 User-Flagged / 🟡 Operational / 🟤 Auto-Generated) — encoding hard weekly SP quotas (≥50% 🔵, ≤25% 🟡, ≤1 group + ≤25% 🟤, Cleanup Week every ~3 weeks). Adapted from the `rating_bot` planning restructure but tailored to this project: per-item classification (not per-section), completed items pruned (lossless only for OPEN items), and `**Origin**` lines preserved so `validate-backlog-paths.js` stays green. Migration was a reviewed two-pass: a user-audited classification artifact (one row per open item) gated the mechanical rewrite, which passed four no-loss checks. Added a `## Backlog Intake Rules` section to `CLAUDE.md` and a new `scripts/check-backlog-structure.js` guard wired into husky + npm + CI.
**Key Changes**:
- `docs/planning/BACKLOG.md` rewritten (990 → 678 lines): pinned 📌 Process Rules + 🔵/🟡/🟤 buckets, `### From … (date)` sub-headers grouped newest-first, `**Origin**` lines retained. No-loss verification vs baseline: open-item set parity exact (234 baseline ∪ 3 promotions = 237; zero dropped, zero extra), 117 completed/struck items pruned, all retained-section Origins present, exactly 4 required `##` headers.
- 3 plain-`-` prose bullets promoted to tracked `- [ ]` items (Project Detail Pages, Blog Section, Resume PDF download — all 🔵).
- `CLAUDE.md`: new `## Backlog Intake Rules` section (between Code Conventions and Key Patterns & Gotchas) cross-referencing the authoritative 📌 Process Rules — routing defaults, no-merge-on-intake + `[possible-dup-of]` rule, `**Origin**` archive-path convention, 🟤 PR-review rate limit.
- `scripts/check-backlog-structure.js`: new ~70-line guard mirroring `validate-backlog-paths.js` (git-index read + working-tree fallback, optional path arg, ANSI errors). Asserts the 4 required headers survive. Wired into `package.json` (`check-backlog-structure`), `.husky/pre-commit` (same `if/fi` BACKLOG-staged guard as validate-backlog), and the CI `lint` job (closes `--no-verify` bypass). Positive + negative tests verified.
- Subagent-driven execution with two-stage review (spec compliance + code quality) per task; a user audit gate sat between the classification (Pass 1) and the rewrite (Pass 2). Reviews caught: ~12 wrong `[possible-dup-of]` cross-refs in the classification (off-by-N), and a `$'`-in-replacement string-corruption bug during the rewrite (caught by the open-item parity check — exactly its purpose).
**Resolved BACKLOG items**: 0 directly; 3 new 🟤 follow-ups extracted (verify-and-prune the ~25 shipped-looking "prune-on-audit candidates", calibrate the Cleanup-Week threshold + declare the first Cleanup Week, fix stale `docs/superpowers/` cross-refs in the archived restructure docs). 2 out-of-repo follow-ups added to TODO (weekly-prompt verification, first weekly-plan Quota Check).
**Lessons Learned**: The mechanical open-item set-parity check earned its keep — it caught a silent string-corruption bug a human skim would have missed. Per-item classification of 234 items was feasible for a single capable subagent when anchored to a verifiable baseline count and clear tie-breaker rules. The restructure exposed that ~63% of the backlog is 🟤 tech debt, so the quota system will trigger a Cleanup Week immediately — the structure is now in place to drain it deliberately rather than let it crowd out feature work.

---

## 2026-05-17

### Scroll Animation Deterministic Polling 🏆 (Weekly Challenge)

**Plan**: [docs/archive/plans/2026-05-16_scroll-animation-deterministic-polling.md](../archive/plans/2026-05-16_scroll-animation-deterministic-polling.md)
**Spec**: [docs/archive/specs/2026-05-16_scroll-animation-deterministic-polling-design.md](../archive/specs/2026-05-16_scroll-animation-deterministic-polling-design.md)
**PR**: pending (next available — likely #71)
**Summary**: Replaced the 700ms fixed-timeout `waitForScrollAnimations()` POM helpers (duplicated 3x across `FilterPage`, `ModalPage`, `FormPage`) with a single deterministic polling helper in `tests/utils/timing.js`. The helper went through three correctness iterations during execution — each surfaced by cross-browser testing — converging on: opacity-based polling (not class-based, to cover the 400ms transition) + viewport check aligned to the production IntersectionObserver's threshold + rootMargin (`js/main.js:583-587`) + explicit `.project-card--hidden` class skip + reduced-motion short-circuit. Migrated all 15 POM call sites in the three axe-scan suites, restored a comment-only-omitted call at `tests/filter/axe-scan.spec.js:108`, deleted the 3 POM duplicates. Cross-browser `--repeat-each=5` stress run: Chromium 234, Firefox 247, WebKit 235 — zero flakes.
**Key Changes**:
- New `waitForScrollAnimations(page, { timeout = 5000 } = {})` export in `tests/utils/timing.js` — joins the existing `waitForAnimationComplete()` pattern from PR #62. Polls computed opacity for every `[data-animate]` element whose visible fraction meets the observer's 10% threshold (with the same -50px bottom rootMargin); short-circuits under `prefers-reduced-motion: reduce`; skips `.project-card--hidden` cards via class check; documents filter-animation sequencing contract; DRIFT RISK comment marks `ROOT_MARGIN_BOTTOM`/`THRESHOLD` constants as manual mirrors of `js/main.js:585-586`.
- Three helper-correctness fixes during implementation, each caught by cross-browser testing rather than pre-impl analysis: (1) v1→v2 — class-based polling resolved at the START of the 400ms opacity transition, so WebKit axe sampled mid-transition and produced flaky color-contrast failures (~2/3 runs); switched to computed-opacity polling. (2) v2→v3 — `.project-card--hidden` uses `visibility: hidden + position: absolute` (not `display: none`), so the `r.width > 0` guard didn't skip filter-hidden cards; added explicit class check mirroring `js/main.js:595`. (3) v3 final — WebKit's `clickSubmit()` → focus → programmatic scroll left `contact__intro` 8% visible, below the observer's 10% threshold; the helper's accept-any-overlap viewport check made it hang indefinitely on an element the observer would never fire for. Aligned the viewport check with the observer's threshold + rootMargin.
- Migrated 15 call sites across three axe-scan suites:
  - `tests/filter/axe-scan.spec.js`: 10 sites (line 12 in vertical-slice Task 1; lines 21, 27, 33, 39, 46, 57, 65, 85, 101 in Task 2) + 1 net-new call at line 114 to restore the previously comment-only-omitted reduced-motion `beforeEach` wait (the stale comment "No waitForScrollAnimations() — animations are disabled under reduced motion" was replaced with a comment documenting the helper's free short-circuit under reduced motion).
  - `tests/modal/axe-scan.spec.js`: 1 site at line 18.
  - `tests/form/axe-scan.spec.js`: 4 sites at lines 14, 23, 32, 41 (form reduced-motion test on line 55-59 intentionally NOT modified per spec scope — same omission documented in CLAUDE.md as an intentional pattern).
- Deleted the duplicated POM methods (16 lines removed total): `FilterPage.js:53-57`, `ModalPage.js:228-231`, `FormPage.js:204-207`. Verified zero remaining `.waitForScrollAnimations` callers anywhere in `tests/` via grep before deletion; full axe-scan cross-browser suites 53/53 green confirms no hidden POM-call regression.
- Synced CLAUDE.md Testing section across three docs-alignment commits — each one followed an implementer-discovered correctness iteration of the helper. Updated "Scroll animation wait" bullet to document opacity polling + observer-threshold matching + class-skip + reduced-motion short-circuit + zero-dimension guard. Updated "Reduced-motion axe pattern" bullet to reflect new helper signature. Updated "Form axe-scan suite" bullet to reflect new helper signature in both bare references. Spec and plan amended in parallel.
- Five-task vertical-slice execution: Task 1 added the helper + migrated one call site (caught the v1→v2 issue); Task 2 migrated 9 filter sites + restored line-108 (caught the v2→v3 filter-hidden issue); Task 3 migrated 1 modal site; Task 4 migrated 4 form sites (caught the v3 observer-threshold issue); Task 5 deleted the 3 POM duplicates; Task 6 ran `--repeat-each=5` cross-browser stress verification.
- Subagent-driven development with two-stage review (spec compliance + code quality) after each implementation task; surfaced and fixed minor issues inline (trailing newline in timing.js, filter-animation sequencing JSDoc, drift-risk comment, two-line CLAUDE.md staleness, spec acceptance count off-by-one) before final-review handoff.
- Zero production code changes confirmed by `git diff main..HEAD -- js/ css/ index.html 404.html data/` returning empty. The helper observes existing production behavior without introducing any marker classes, custom events, or production-side coupling.
**Resolved BACKLOG items**: 1 (the standing 2026-04-11 Test Robustness item). 4 new follow-ups extracted to BACKLOG (DRIFT RISK automated guard, modal expectOpen polling helper, form/modal reduced-motion variant consistency, targeted regression test for class-skip behavior).
**Lessons Learned**:
- Vertical-slice validation is high-ROI for test-infrastructure changes — Task 1's single-call-site migration surfaced the WebKit mid-transition flake before 14 other sites were touched. Pure bulk migration would have made the same fix three commits later and harder to bisect.
- Cross-browser testing AT EACH TASK (not just at the end) caught two correctness gaps the spec missed (`.project-card--hidden` vs `display: none`; observer-threshold mismatch). Both gaps were invisible to single-browser local testing because Chromium/Firefox masked them with different scroll behaviors.
- Pre-implementation specs can under-specify viewport semantics. The original spec said "elements in the viewport" without defining "in the viewport" relative to the IntersectionObserver's `rootMargin` and `threshold`. The mid-task corrections + docs-alignment commits kept spec/code synchronized through implementation.
- For test-helper config that mirrors production config: an explicit DRIFT RISK comment is the minimum bar; an automated guard test (read `js/main.js`, assert constants match) is the right follow-up. Added to BACKLOG.

---

## 2026-05-10

### CI Deadline & Docs

**Plan**: [docs/archive/plans/2026-05-09_ci-deadline-docs.md](../archive/plans/2026-05-09_ci-deadline-docs.md)
**Spec**: [docs/archive/specs/2026-05-09_ci-deadline-docs-design.md](../archive/specs/2026-05-09_ci-deadline-docs-design.md)
**PR**: [#70](https://github.com/GoodAlex223/goodalex223.github.io/pull/70)
**Summary**: Four-deliverable bundled PR closing the 2026-06-02 Node 24 GitHub Actions deprecation deadline alongside three documentation-drift items. Bumped 7 distinct action references in `deploy.yml` to their latest Node-24-compatible majors (skipping multiple intermediate versions where they had shipped — `upload-artifact` v4→v7, `download-artifact` v4→v8), restructured the stale version-ladder ROADMAP into a phase-based timeline elevating "Quality & Hardening" as current, elevated the `&&` vs `if/fi` shell gotcha from a buried Pre-commit-hook bullet into a discoverable top-level CLAUDE.md subsection, and cleaned up `docs/superpowers/` (moved 2 unarchived specs to `docs/archive/specs/`, removed 3 byte-identical duplicates) — closing a recurring PR #61/#62/#63 review item.
**Key Changes**:
- `.github/workflows/deploy.yml`: bumped `actions/checkout` v4→v6 (6 jobs), `actions/setup-node` v4→v6 (5 jobs), `actions/upload-artifact` v4→v7 (3 steps), `actions/download-artifact` v4→v8 (4 steps), `actions/configure-pages` v4→v6, `actions/upload-pages-artifact` v4→v5, `actions/deploy-pages` v4→v5; added `include-hidden-files: true` to the lighthouse-report upload step because `.lighthouseci/` is hidden-by-convention and upload-artifact v7 excludes hidden files by default. `node-version: '20'` deliberately unchanged (separate concern, queued as future modernization).
- `docs/planning/ROADMAP.md`: replaced version-ladder structure with phase-based timeline (v1.0 / v1.1 / v1.5 / Quality & Hardening / v2.0). Phase markers ✅ Completed / 🔧 In Progress / 📋 Planned. Cross-links to WEEKLY.md and DONE.md instead of enumerating PRs. Drop "Resume PDF download" from v2.0. v1.1 completion date refined to 2026-02-10 (SEO-005 Bing Webmaster — last listed-bullet item) per code-review finding.
- `CLAUDE.md`: new top-level "Shell Gotchas" subsection under "Key Patterns & Gotchas", containing the elevated `&&` vs `if/fi` entry with the gotcha pattern (grep exits 1 on no-match; `&&` short-circuits) plus the `if/fi` fix and a cross-reference back to the Pre-commit hook bullet. Bidirectional link added to the existing Pre-commit bullet.
- `docs/superpowers/` cleanup: `git mv` 2 stragglers (`2026-04-05_automated-link-checking-design.md`, `2026-04-09_ci-hardening-design.md`) into `docs/archive/specs/`; `git rm` 3 byte-identical duplicates (`2026-04-09_ci-hardening.md` plan, `2026-04-10_firefox-test-audit.md` plan, `2026-04-10_firefox-test-audit-design.md` spec). Preserved `.gitkeep` files so the directory remains as Superpowers staging.
- Three per-task code-review fixups in the same branch: (1) `docs/planning/DONE.md` lines 141/172 had stale `docs/superpowers/specs/` hyperlinks pointing to specs that D4 just moved — updated to canonical `../archive/specs/` form; (2) ROADMAP.md v1.1 date 2026-02-13 (SEO-006 — not a listed bullet) → 2026-02-10 (SEO-005 Bing Webmaster — last listed bullet); (3) `scripts/validate-backlog-paths.js` inline comment `actions/checkout@v4` → `actions/checkout@v6` to match the bumped action version.
- Discovered process gap during Task 5: the workflow's `on: push: branches: [main]` only trigger means CI does NOT run on feature branches or PRs. Past PRs #65/#66/#68/#69 all had `statusCheckRollup: 0` for the same reason. Captured as a high-confidence BACKLOG follow-up ("add `pull_request:` trigger to deploy.yml") — Task 5 reduced to local smoke checks (lint + validate-backlog + build + YAML parse, all green) instead.
**Resolved BACKLOG items**: 1 (the standing `CI: Upgrade GitHub Actions to Node.js 24` item from 2026-03-12 — affected 7 actions). 8 new follow-up items extracted from per-task and final code reviews + the Task 5 process gap (Shell Gotchas wording tightening x2, ROADMAP parallel-development annotation, ROADMAP dual Last Updated, ROADMAP cross-link convention, ROADMAP transition convention, BACKLOG @v4 parenthetical refresh, deploy.yml `pull_request:` trigger gap).

---

## 2026-05-07

### BACKLOG Validator Hardening

**Plan**: [docs/archive/plans/2026-05-06_backlog-validator-hardening.md](../archive/plans/2026-05-06_backlog-validator-hardening.md)
**Spec**: [docs/archive/specs/2026-05-06_backlog-validator-hardening-design.md](../archive/specs/2026-05-06_backlog-validator-hardening-design.md)
**PR**: pending (next available — likely #69)
**Summary**: Five-item hardening of the BACKLOG Origin path validator (originally a 32-line script introduced in PR #57). Extended denylist to catch `docs/superpowers/` references (recurring bug class), switched read source from working tree to git index via `git show :path` with a two-level fallback (`rev-parse --is-inside-work-tree` probe distinguishes "in repo, file absent" → skip from "git unavailable" → working-tree read), tightened pre-commit grep regex to anchored basename match, added `npm run validate-backlog` discoverability script, and wired a CI gate into the `lint` job — closing the `--no-verify` bypass.
**Key Changes**:
- Rewrote `scripts/validate-backlog-paths.js` (32 → 79 lines): extensible `FORBIDDEN_ORIGIN_PATHS` denylist (`['docs/planning/plans/', 'docs/superpowers/']`); auto-detect read source via `git show :path` → on failure, probe `rev-parse --is-inside-work-tree` to distinguish in-repo-absent (skip with "skipped" message) from no-git (working-tree fallback); anchored detection regex `/^\s*(?:[-*+]\s+)?\*\*Origin\*\*/` matches column-0 and bullet-prefixed Origin lines while rejecting mid-line backtick mentions; success message `BACKLOG Origin paths: OK`; failure message annotates each violation with `[matched: <path>]`.
- Added `npm run validate-backlog` to `package.json` (alphabetically grouped with `check-links`, `check-assets`).
- Tightened `.husky/pre-commit` regex from `grep -q 'BACKLOG.md'` to `grep -qE '(^|/)BACKLOG\.md$'` (anchored basename, escaped literal dot — rejects `OLD_BACKLOG.md`, `BACKLOG.md.bak`); switched invocation to `npm run validate-backlog` for single source of truth.
- Added `Validate BACKLOG Origin paths` step to the `lint` job in `.github/workflows/deploy.yml` — closes the `--no-verify` bypass and fails fast before `build`/`test`/`lighthouse` run.
- Spec was amended twice during implementation (1a6d206, 0c10ada) to incorporate two implementer-discovered bug fixes: anchored detection (a loose `includes('**Origin**')` false-positives on BACKLOG.md line 913) and the two-level git fallback (a single-level `fs.existsSync` fallback misbehaved on `git rm --cached` because the file remains on disk).
- Code review caught a latent miss on bullet-prefixed `**Origin**` lines (no current BACKLOG entry uses one, but the convention isn't formally locked down) — fixed in 835a496 by upgrading to the regex form.
- Added inline comment in validator near `git show :path` documenting CI dependency on `actions/checkout@v4` index population (commit 3fcfb3a) — guards against silent degradation if a future sparse-checkout or blob-filter is added to the lint job.
- Synced CLAUDE.md across multiple iterations (Build Commands, Commits, BACKLOG Origin Paths sections, CI/CD pipeline summary) to reflect the regex detection, two-level fallback, denylist, three invocation modes, and tightened grep.
**Resolved BACKLOG items**: 5 (the original Wednesday group: docs/superpowers/ denylist extension, git-index read with staged-deletion handling, pre-commit grep tightening, npm run validate-backlog script, success output message) + 1 closed during the same PR (CI checkout dependency code comment from final code review). 2 new follow-up items extracted from per-task code reviews (validator fix-guidance for spec-targeted violations, npm-overhead per pre-commit invocation).

---

## 2026-05-02

### Asset Checker Polish & PR #65 Follow-ups

**Plan**: [docs/archive/plans/2026-05-02_asset-checker-polish.md](../archive/plans/2026-05-02_asset-checker-polish.md)
**Spec**: [docs/archive/specs/2026-05-02_asset-checker-polish-design.md](../archive/specs/2026-05-02_asset-checker-polish-design.md)
**PR**: pending (next available — likely #68)
**Summary**: Six-item polish PR closing all PR #65 review follow-ups for the internal asset checker. Highest-impact change: rewrote `assetExists` to use `fs.realpathSync.native()` for full-path canonicalization, catching wrong-cased directory segments (not just basenames) on macOS/Windows before they would fail Linux CI. Other items: hybrid `dist/` UX (preflight + stale-hash hint), JSON walk hardening, CI error wording, output-format alignment with `check-links.js`, and a bundled HTML-regex JSDoc note.
**Key Changes**:
- Rewrote `assetExists()` from basename-readdir match to `fs.realpathSync.native()` canonical-path comparison; documented macOS (`realpath(3)`) / Windows (`GetFinalPathNameByHandle`) behavior + Linux fallback semantics + BACKLOG fallback ref. Smoke-tested on Windows: a mis-cased `Images/projects/cleanspark.webp` is now caught locally.
- Added `checkDistPreflight()` — fast-fails when `dist/` is missing or empty before scanning; one-time stale-hash hint inside print loop when first `dist/` ref fails (routed to stderr to match other failure-adjacent output).
- Added `typeof-object-or-null` guard at top of `extractJsonRefs()` inner loop against degenerate JSON shapes (`null`, scalar entries).
- Improved startup-file "not found" error wording to cover both wrong-cwd and missing-CI-artifact scenarios in one message.
- Switched success/failure print-line sources from `(parens)` to `[brackets]` to match `check-links.js` convention (`[]` always means source files; `()` always means HTTP status).
- Added JSDoc note above `extractHtmlRefs()` documenting the regex's scope (matches inside `<script>` blocks, JSON-LD payloads, HTML comments — no false positives today, flagged for future JSON-LD additions).
- Synced CLAUDE.md "Internal asset check" bullet across three iterations to describe the new behaviors.
- Reframed the existing "Memoize `readdirSync` per-directory in `assetExists()`" BACKLOG entry as a "Per-segment `readdirSync` walk fallback" since the rewrite removed the original basename-readdir code.
**Resolved BACKLOG items**: 5 (PR #65 review follow-ups: case-sensitivity tightening, dist/ preflight, JSON walk hardening, CI error wording, output format alignment) + 1 bundled item from the original Internal Asset Link Checking code review (HTML-regex scope JSDoc). 5 new follow-up items extracted from per-task and final code reviews (hint label tone, CLAUDE.md bullet density, dead regex prefix, stdout/stderr ordering, hint regex scope).

---

## 2026-04-28

### Test Stability Investigations

**Plan**: [docs/archive/plans/2026-04-28_test-stability-investigations.md](../archive/plans/2026-04-28_test-stability-investigations.md)
**Spec**: [docs/archive/specs/2026-04-28_test-stability-investigations-design.md](../archive/specs/2026-04-28_test-stability-investigations-design.md)
**PR**: [#66](https://github.com/GoodAlex223/goodalex223.github.io/pull/66)
**Summary**: Resolved the long-standing WebKit "shows loading state during submission" flake via a new `mockFormspreeDeferred()` FormPage POM helper that holds the route response open until the test releases it — eliminates the click→assert race window structurally. Investigated the Firefox "tabindex updates when filter changes" flake with diagnostic instrumentation (`page.evaluate()` checkpoints + `test.info().attach()` traces) and concluded NOT_REPRODUCING after 150 local Firefox iterations and 80+ recent CI runs all green; flake likely resolved by `waitForAnimationComplete` migration in PR #62.
**Key Changes**:
- Created `mockFormspreeDeferred({ status, body })` on `tests/pages/FormPage.js` — returns a `releaseRoute` callback the test calls to send the response after asserting intermediate states
- Migrated `tests/form/submission.spec.js:36` "shows loading state during submission" to the new helper, replacing the inline `setTimeout(resolve, 500)` race window
- Investigated Firefox flake: instrumented test with four-checkpoint per-button state capture (tabindex attribute + IDL property + aria-pressed + active class + activeElement), ran `--repeat-each=50` then `--repeat-each=100` on Firefox (150/150 green), searched 80+ recent CI workflow runs (zero failures of the test on any engine), removed instrumentation cleanly
- Updated BACKLOG: WebKit entry closed; Firefox entry kept open with NOT_REPRODUCING findings + reversal trigger
- Updated CLAUDE.md FormPage POM patterns to document `mockFormspreeDeferred` usage and the hang-on-forgotten-release gotcha
**Resolved BACKLOG items**: 1 (WebKit submission flake). 1 deferred with findings (Firefox tabindex flake, NOT_REPRODUCING). 3 follow-up items extracted to BACKLOG (instrumentation Heisenbug gotcha, audit other setTimeout-based route mocks, reversal trigger for Firefox flake).

---

## 2026-04-20

### Internal Asset Link Checking 🏆 (Weekly Challenge)

**Plan**: [docs/archive/plans/2026-04-20_internal-asset-link-checking.md](../archive/plans/2026-04-20_internal-asset-link-checking.md)
**Spec**: [docs/archive/specs/2026-04-20_internal-asset-link-checking-design.md](../archive/specs/2026-04-20_internal-asset-link-checking-design.md)
**Summary**: New CI-gated checker (`scripts/check-assets.js`) that verifies every internal asset reference in `index.html`, `404.html`, and `data/projects.json` exists on disk. Complements the existing external URL checker to close the gap where broken local image/font/CSS paths only surfaced as visual regressions.
**Key Changes**:
- Created `scripts/check-assets.js` — extracts `href`/`src` attrs from both HTML files and `screenshots[].src` values from `data/projects.json`, deduplicates into `Map<ref, Set<source>>`, resolves each against the repo root, verifies existence via `fs.existsSync` + a `readdirSync` basename case match (catches case-mismatch refs that pass on macOS/Windows but fail on Linux CI)
- Exclusions: external URLs (`http(s)://`, `//`), `mailto:`/`tel:`, `data:` URIs, in-page anchors (`#foo`), and homepage navigation (`/`, `/#foo`)
- Added `npm run check-assets` npm script
- Updated `.github/workflows/deploy.yml` `check-links` job: `needs: build` (was `needs: lint`), added `npm ci` + `Download build output` steps, runs both `npm run check-links` and `npm run check-assets` sequentially
- Renamed CLAUDE.md "Link Checker" section to "Link Checkers" with internal-asset documentation + combined CI job description
**Resolved BACKLOG items**: 1 (internal asset link checking — weekly challenge follow-up from PR #59)

---

## 2026-04-16

### Code Quality

**Plan**: [docs/archive/plans/2026-04-16_code-quality.md](../archive/plans/2026-04-16_code-quality.md)
**Spec**: [docs/archive/specs/2026-04-16_code-quality-design.md](../archive/specs/2026-04-16_code-quality-design.md)
**Summary**: Three independent code quality improvements — automated BACKLOG Origin path validation via pre-commit hook, removed `checkBatch` callback indirection in check-links.js, and documented eager `currentFilter` update contract in `filterProjects()` JSDoc.
**Key Changes**:
- Created `scripts/validate-backlog-paths.js` — blocks commits when `BACKLOG.md` `**Origin**` lines reference `docs/planning/plans/` instead of `docs/archive/plans/`
- Added conditional validator invocation to `.husky/pre-commit` using `if/fi` pattern (avoids grep exit-code propagation bug)
- Short-circuited `npx lint-staged` with `|| exit 1` to prevent validator running after lint failure
- Archived 3 stale plan files (`2026-02-03_perf-003-bundle-css.md`, `2026-02-03_feat-003-enhanced-filter-animations.md`, `2026-02-16_perf-006-inline-critical-css.md`) and fixed corresponding Origin paths
- Inlined `checkBatch` batching loop directly into `main()` in `scripts/check-links.js` (removed callback-parameter indirection)
- Added JSDoc bullet to `filterProjects()` documenting BUG-004 eager `currentFilter` update contract
**Resolved BACKLOG items**: 3 (BACKLOG Origin validation automation, `checkBatch` callback removal, `filterProjects()` JSDoc update)

---

## 2026-04-11

### Test Robustness

**Plan**: [docs/archive/plans/2026-04-11_test-robustness.md](../archive/plans/2026-04-11_test-robustness.md)
**Spec**: [docs/archive/plans/2026-04-11_test-robustness-spec.md](../archive/plans/2026-04-11_test-robustness-spec.md)
**Summary**: Replaced raw `page.evaluate` calls in modal accessibility tests with Playwright locator-based assertions and optimized reduced-motion axe-scan suites by removing redundant `waitForScrollAnimations()` delays.
**Key Changes**:
- Replaced 3 `page.evaluate` calls in focus trap tests with `mp.dialog.locator()` queries and web-first assertions (auto-retry, proper scoping)
- Removed redundant 700ms `waitForScrollAnimations()` from form axe-scan reduced-motion test
- Added reduced-motion WCAG scan block to filter axe-scan suite (2 new tests, fills coverage gap matching modal/form pattern)
**Resolved BACKLOG items**: 2 (page.evaluate in modal a11y tests, reduced-motion waitForScrollAnimations optimization)

---

## 2026-04-10

### Firefox & Test Audit

**Plan**: [docs/archive/plans/2026-04-10_firefox-test-audit-plan.md](../archive/plans/2026-04-10_firefox-test-audit-plan.md)
**Spec**: [docs/archive/plans/2026-04-10_firefox-test-audit-spec.md](../archive/plans/2026-04-10_firefox-test-audit-spec.md)
**Summary**: Eliminated Firefox flaky filter tests by replacing fixed-timeout waits with DOM state polling, audited test files for hardcoded project counts.
**Key Changes**:
- Added `waitForAnimationComplete()` — Playwright web-first assertions polling for animation class removal (replaces ~1210ms fixed timeout)
- Migrated all 6 callers across 5 files (FilterPage POM + 4 spec files), removed deprecated `waitForFilterAnimation()`
- Added 50ms initial delay to ensure click handler setTimeout callbacks fire before polling
- Added `toPass()` retry wrapper for inherently racy "interrupting animation mid-exit" test
- Audited hardcoded project counts: filter tests clean (CATEGORY_COUNTS), modal tests intentionally specific
**Resolved BACKLOG items**: 3 (Firefox filter a11y flaky test, Firefox rapid-click flaky test, hardcoded project counts audit)

---

## 2026-04-09

### CI Hardening

**Plan**: [docs/archive/plans/2026-04-09_ci-hardening.md](../archive/plans/2026-04-09_ci-hardening.md)
**Spec**: [docs/archive/specs/2026-04-09_ci-hardening-design.md](../archive/specs/2026-04-09_ci-hardening-design.md)
**Summary**: Three independent CI/build improvements from PR #57 and #59 code reviews.
**Key Changes**:
- Added `cache: 'npm'` to `check-links` CI job's `setup-node` step for consistency with the other 4 jobs
- Added `lighthouserc.js`, `playwright.config.js`, `postcss.config.js` to ESLint `ignores` array — eliminated 10 false-positive `no-undef` errors
- Added file-level JSDoc comment to `scripts/check-links.js` matching the `serve.js` pattern
**Resolved BACKLOG items**: 0 (task sourced from WEEKLY.md review findings)

---

## 2026-04-08

### Form & A11Y Polish

**Plan**: [docs/archive/plans/2026-04-08_form-a11y-polish.md](../archive/plans/2026-04-08_form-a11y-polish.md)
**Spec**: [docs/archive/specs/2026-04-08_form-a11y-polish-design.md](../archive/specs/2026-04-08_form-a11y-polish-design.md)
**Summary**: Fixed three consistency gaps from PR #56 code review — SVG accessibility, input color transition, and backlog cleanup.
**Key Changes**:
- Added `aria-hidden="true"` to both decorative SVGs in `showFormStatus()` — now consistent with all other inline SVGs in codebase
- Added `color var(--transition-fast)` to `.contact-form__input` transition — input text now animates on theme switch instead of snapping
- Verified `test.expect()` → `expect()` migration was already completed in prior commit `0f751f2`
- Cleaned up CLAUDE.md pending notes and BACKLOG.md items
**Resolved BACKLOG items**: 3 items (all from PR #56 code review section)

---

## 2026-04-05

### Automated Link Checking in CI (Weekly Challenge)

**Plan**: [docs/archive/plans/2026-04-05_automated-link-checking.md](../archive/plans/2026-04-05_automated-link-checking.md)
**Spec**: [docs/archive/specs/2026-04-05_automated-link-checking-design.md](../archive/specs/2026-04-05_automated-link-checking-design.md)
**Summary**: Added zero-dependency Node.js script (`scripts/check-links.js`) that extracts all external URLs from `index.html` and `data/projects.json`, checks each with HEAD→GET fallback and retry logic, and integrated as a parallel CI job.
**Key Changes**:
- Created `scripts/check-links.js` — URL extraction, HEAD-then-GET fallback, 3 retries with 2s delay, 5-URL concurrent batching
- Added User-Agent header (Wokwi blocks bare fetch) and LinkedIn skip-list (returns 999 for all bots)
- Added `npm run check-links` script and `check-links` CI job parallel with `build` after `lint`
- Updated deploy job to gate on `check-links` alongside `build`, `test`, `lighthouse`
**Resolved BACKLOG items**: 1 item (automated link checking from CONTENT-002)

### Test Quality Improvements

**Plan**: [docs/archive/plans/2026-04-05_test-quality-improvements.md](../archive/plans/2026-04-05_test-quality-improvements.md)
**Spec**: [docs/archive/specs/2026-04-05_test-quality-improvements-design.md](../archive/specs/2026-04-05_test-quality-improvements-design.md)
**Summary**: Fixed 3 test quality issues — replaced `page.evaluate` with web-first assertions, optimized reduced-motion test setup, added missing screenshot assertion.
**Key Changes**:
- Replaced 4 `page.evaluate(() => document.activeElement.id)` with `expect(locator).toBeFocused()` in `accessibility.spec.js`
- Fixed 2 `test.expect()` → `expect()` for consistency in `submission.spec.js`
- Removed redundant `ModalPage` re-creation and `waitForScrollAnimations()` in reduced-motion `beforeEach` of `modal/axe-scan.spec.js`
- Added `expectScreenshotsCount(2)` to rule-indicators test in `basic-modal.spec.js`
**Resolved BACKLOG items**: 3 items (reduced-motion efficiency ×2, expectScreenshotsCount)

---

## 2026-04-03

### Code Quality & Lint Fixes

**Plan**: [docs/archive/plans/2026-04-03_code-quality-lint-fixes.md](../archive/plans/2026-04-03_code-quality-lint-fixes.md)
**Summary**: Fixed lint-staged JS glob bypassing ESLint ignores; verified and marked 2 backlog items as already-resolved.
**Key Changes**:
- Scoped lint-staged from `"*.js"` to `"{js,scripts,tests}/**/*.js"` — prevents root config files from being passed to ESLint during pre-commit
- Confirmed CLAUDE.md duplicate JS linting descriptions already consolidated (Build System section removed)
- Confirmed "Adding New Projects" template already includes `data-animate` attributes
**Spawned Tasks**: 2 items added to BACKLOG.md (flaky Firefox filter test, ESLint ignores for root configs)

---

## 2026-03-28

### Contact Form Accessibility Hardening

**Plan**: [docs/archive/plans/2026-03-27_a11y-contact-form-hardening.md](../archive/plans/2026-03-27_a11y-contact-form-hardening.md)
**Spec**: [docs/archive/specs/2026-03-27_contact-form-a11y-hardening-design.md](../archive/specs/2026-03-27_contact-form-a11y-hardening-design.md)
**Summary**: Fixed 7 accessibility and quality issues in the contact form — 3 WEEKLY items (6 pts) + 4 BACKLOG items from CHALLENGE-003 code review.
**Key Changes**:
- Added focus management: `showFormStatus()` focuses action button, `resetForm()` focuses first field
- Aligned form input focus-visible pattern with reset.css convention (base transparent outline + outline-color only)
- Fixed CSS cascade conflict: removed `.contact-form__input` from theme transition group, added `.contact-form__status`
- Replaced Unicode status icons (✓/✗) with inline SVG (stroke-based checkmark/X)
- Replaced `page.evaluate` focus check with web-first `toBeFocused()` assertion + 2 new focus tests
- Fixed reduced-motion axe test to use POM `goto()` instead of direct `page.goto()`
**Spawned Tasks**: 2 items added to BACKLOG.md (Firefox rapid-click flakiness, extend focus-visible pattern to other components)

---

## 2026-03-27

### Archive Cleanup: Documentation Debt & Archive Cleanup

**Plan**: [docs/archive/plans/2026-03-27_archive-cleanup.md](../archive/plans/2026-03-27_archive-cleanup.md)
**Summary**: Consolidated `docs/superpowers/` into the standard `docs/archive/` directory structure. Cleaned up accumulated documentation debt from prior task completions.
**Key Changes**:
- Deleted 4 duplicate files from `docs/superpowers/` (already existed in archive)
- Archived 4 unique files from `docs/superpowers/` to `docs/archive/` (with underscore naming fix)
- Moved 3 misplaced design specs from `archive/plans/` to `archive/specs/`
- Updated stale spec references in 8 archived plan files
- Added `specs/` directory to `docs/archive/README.md` index
- Added `.gitkeep` files to preserve empty `docs/superpowers/` structure
**Spawned Tasks**: 2 items added to BACKLOG.md (automate consolidation, enforce naming convention)

---

## 2026-03-25

### CONTENT-004: Update Project Information

**Plan**: [docs/archive/plans/2026-03-24_content-004-update-project-info.md](../archive/plans/2026-03-24_content-004-update-project-info.md)
**Summary**: Full audit and update of all 8 portfolio projects against their GitHub repos. Updated descriptions, tech stacks, dates, and modal data based on GitHub API findings.
**Key Changes**:
- Audited all 8 repos via GitHub API for commit dates, tech stacks, and README content
- Rewrote card descriptions to highlight strongest aspects of each project
- Expanded card tech stacks to match `projects.json` (all 8 projects had missing items)
- Updated `data-updated` dates to reflect actual last meaningful commits
- Fixed svg-processor tech stack: CairoSVG → svglib (code uses svglib, not CairoSVG)
- Updated dropshipping tech stack with 3 additional technologies (Next.js, PostgreSQL, Stripe)
- Updated modal test assertions for changed `techPillsCount` values
- Verified all external links live, flagged status mismatches for user review
**Spawned Tasks**: 5 items added to BACKLOG.md (screenshots, rating_bot showcase update, social-stats showcase, svg-processor README fixes)

---

## 2026-03-23

### CONTENT-003: Add CleanSpark to Portfolio

**Plan**: [docs/archive/plans/2026-03-23_content-003-cleaning-site.md](../archive/plans/2026-03-23_content-003-cleaning-site.md)
**Summary**: Added CleanSpark (multi-theme cleaning business website) as the 8th portfolio project card with full modal detail data, 5 theme screenshots, and repo rename fix.
**Key Changes**:
- Renamed GitHub repo `clening-test` → `cleaning-test` via API
- Added project card to `index.html` (Web category, Tier 3 speed build)
- Added modal data to `data/projects.json` (3 descriptions, 6 highlights, 5 screenshots)
- Created 6 webp images (1 thumbnail + 5 modal screenshots, one per theme)
- Updated test constants (`FilterPage.js`, `ModalPage.js`) and fixed hardcoded count in accessibility test
- Updated `PORTFOLIO_REQUIREMENTS.md` audit table and `CLAUDE.md` project counts
**Spawned Tasks**: 2 items added to BACKLOG.md

---

## 2026-03-22

### CONTENT-002: Define Project Portfolio Requirements

**Plan**: [docs/archive/plans/2026-03-22_content-002-portfolio-requirements.md](../archive/plans/2026-03-22_content-002-portfolio-requirements.md)
**Summary**: Created tiered quality standard for portfolio projects (Tier 1: Production, Tier 2: Hardware, Tier 3: Utilities/Speed Builds) with per-tier requirements and audit checklist.
**Key Changes**:
- Created `docs/PORTFOLIO_REQUIREMENTS.md` as the quality reference
- Defined 3 project tiers with scaled requirements
- Created audit checklist for existing and new projects
- Indexed in `docs/README.md`
**Spawned Tasks**: 2 items added to BACKLOG.md

### BUG-004: Filter Toggle-to-Reset Race Condition on Rapid Clicks

**Plan**: [docs/archive/plans/2026-03-22-bug-004-filter-race-condition.md](../archive/plans/2026-03-22-bug-004-filter-race-condition.md)
**Summary**: Fixed race condition where `currentFilter` was stale during animation, causing toggle-to-reset to misroute rapid clicks. Moved `currentFilter` update to the start of `filterProjects()` (eager update), simplified `activateFilter` guard, and made rapid-click tests deterministic.
**Key Changes**:
- `js/main.js` — Moved `currentFilter = category` to top of `filterProjects()`, removed 3 redundant assignments, simplified `activateFilter` guard (removed `!isAnimating` escape hatch)
- `tests/filter/rapid-clicks.spec.js` — Double-click test now asserts deterministic toggle-to-reset; mid-exit test uses DOM state polling instead of timing-based wait
- `tests/filter/toggle-behavior.spec.js` — Added test for toggle-to-reset during animation (core BUG-004 scenario)
**Spawned Tasks**: 2 items added to BACKLOG.md, 2 existing items marked resolved

---

## 2026-03-21

### CHALLENGE-003: Contact Form

**Plan**: [docs/archive/plans/2026-03-21_challenge-003-contact-form.md](../archive/plans/2026-03-21_challenge-003-contact-form.md)
**Summary**: Added accessible contact form replacing the email mailto link, with Formspree integration, hybrid client-side validation, inline success/error feedback, and honeypot spam protection. Full Playwright test suite (102 tests across 3 browsers).
**Key Changes**:
- `css/variables.css` — Added `--color-error`, `--color-error-bg`, `--color-success`, `--color-success-bg` design tokens (dark + light themes)
- `css/form.css` — New form stylesheet with BEM naming, validation states, status messages, reduced-motion support
- `css/main.css` — Added `@import url("form.css")`, added `.contact-form__input` to theme transition group
- `index.html` — Replaced email `<li>` with `<form>` + status container; kept 4 social links
- `js/main.js` — Added `initContactForm()` + 6 supporting functions (validation, submission, status, reset)
- `tests/pages/FormPage.js` — New Page Object Model with Formspree mocking
- `tests/form/` — 4 test suites: validation, submission, accessibility, axe-scan (WCAG 2.1 AA)
- `eslint.config.js` — Added 11 FormPage assertion methods to `expect-expect`
**Spawned Tasks**: 4 items added to BACKLOG.md

### QUALITY-010: commitlint for Conventional Commits

**Plan**: [docs/archive/plans/2026-03-21_quality-010-commitlint.md](../archive/plans/2026-03-21_quality-010-commitlint.md)
**Summary**: Added commitlint with `@commitlint/config-conventional` to enforce Conventional Commits format on all commit messages via a husky `commit-msg` hook. Configured 72-char header limit and disabled `subject-case` to preserve existing uppercase subject style. Also added `commitlint.config.js` to ESLint ignores.
**Key Changes**:
- `package.json` — Added `@commitlint/cli` and `@commitlint/config-conventional` devDependencies
- `commitlint.config.js` — New config extending conventional preset with 72-char header limit and `subject-case: [0]`
- `.husky/commit-msg` — New hook running `npx --no -- commitlint --edit $1`
- `eslint.config.js` — Added `commitlint.config.js` to ignores (root CJS file)
- `CLAUDE.md` — Documented commitlint config, hook, and conventions
**Spawned Tasks**: 2 items added to BACKLOG.md (ESLint glob for root configs, memory-updater hook friction)

---

## 2026-03-20

### QUALITY-009: ESLint Enhancements (Playwright plugin + no-console)

**Plan**: [docs/archive/plans/2026-03-20_quality-009-eslint-enhancements.md](../archive/plans/2026-03-20_quality-009-eslint-enhancements.md)
**Summary**: Added `eslint-plugin-playwright` with `flat/recommended` preset for test-specific linting and `no-console: "error"` for browser code. Configured two-entry flat config pattern, 27 POM assertion methods in `assertFunctionNames`, SEO file exception for cross-tag comparisons, and disabled `no-wait-for-timeout`/`no-skipped-test` rules for intentional patterns.
**Key Changes**:
- `package.json` — Added `eslint-plugin-playwright` devDependency
- `eslint.config.js` — Playwright plugin (two-entry pattern + SEO override), `no-console: "error"` for browser code, POM assertion methods config
- `CLAUDE.md` — ESLint v9 → v10 across all references, documented new rules and plugin
**Spawned Tasks**: 2 items added to BACKLOG.md (assertFunctionNames glob limitation, pre-scan process improvement)

### CONTENT-001: Populate Remaining Project Cards with Detail Data

**Plan**: No plan file (implemented via feature-dev workflow)
**Summary**: Added project detail modal data for all 4 remaining portfolio cards (lubrication, hx711-scale, dropshipping, svg-processor). Each entry includes 3-paragraph descriptions, 6 highlights, tech stack, and links. Added `data-project` attributes and "View Details" buttons to all cards in `index.html`. Screenshots left empty for future capture.
**Key Changes**:
- `data/projects.json` — 4 new entries with descriptions, highlights, tech, links (screenshots: [])
- `index.html` — `data-project` attributes and "View Details" buttons on 4 cards
- `tests/pages/ModalPage.js` — `PROJECTS_WITH_DETAILS` expanded from 3 to 7
- `tests/modal/basic-modal.spec.js` — 4 new content count assertion tests
**Spawned Tasks**: 2 items added to BACKLOG.md (detail screenshots, dropshipping description review)

---

## 2026-03-19

### TEST-007: Axe-core WCAG Scan for Modal

**Plan**: No plan file (followed existing `axe-scan.spec.js` pattern from filter tests)
**Summary**: Added axe-core WCAG 2.1 AA accessibility scanning to the modal test suite. Scans modal-open state for each of 3 projects individually, plus explicit light theme, dark theme, and reduced-motion variants. Scan scoped to `#project-modal` to avoid false-positive contrast violations from semi-transparent backdrop.
**Key Changes**:
- `tests/modal/axe-scan.spec.js` — New test file: 3 projects × 4 variants (default, light, dark, reduced-motion)
- `tests/pages/ModalPage.js` — Added `setTheme()` and `waitForScrollAnimations()` helpers
- `tests/utils/axe-helper.js` — Added `include`/`exclude` scoping support
**Spawned Tasks**: Review improvements added to BACKLOG.md

### CHALLENGE-002: Project Detail Modal

**Plan**: No plan file (implemented from BACKLOG.md task description)
**Summary**: Implemented a full project detail modal overlay that opens when clicking a project card, displaying extended descriptions, technical highlights, tech stack pills, screenshot gallery, and external links. Three projects are fully populated (rating_bot, Industrial Rule Indicators, Media Viewer).
**Key Changes**:
- `css/modal.css` — New modal CSS with open/close transitions, focus styles, responsive layout, reduced-motion support
- `css/main.css` — Imports modal.css
- `js/main.js` — `initProjectModal()` with lazy JSON fetch, safe DOM rendering, focus trap, backdrop/ESC close, URL hash integration, scroll lock, focus restoration
- `data/projects.json` — Project detail data for 3 projects (descriptions, highlights, tech, screenshots, links)
- `index.html` — Modal container element, "View Details" buttons on clickable cards, data-project attributes
- `.github/workflows/deploy.yml` — Copy `data/` directory to `_site/` in deploy job
- `tests/modal/` — 45 new Playwright tests across 5 spec files (basic-modal, close-modal, accessibility, url-hash, reduced-motion)
- `tests/pages/ModalPage.js` — Page Object Model for modal system
**Spawned Tasks**: 5 items added to BACKLOG.md

---

## 2026-03-18

### PERF-009: Build Size Trend History

**Plan**: [docs/archive/plans/2026-03-18_perf-009-build-size-trend-history.md](docs/archive/plans/2026-03-18_perf-009-build-size-trend-history.md)
**Summary**: Added build size trend tracking to `report-sizes.js`. Each `npm run build` appends a timestamped entry with raw and gzip sizes for CSS and JS to `docs/size-history.json`, providing historical visibility into asset growth.
**Key Changes**:
- Extended `scripts/report-sizes.js` with `appendSizeHistory()` function
- Created `docs/size-history.json` (committed, updated by local builds)
- Updated CLAUDE.md build system documentation
**Spawned Tasks**: 3 items added to BACKLOG.md (trend visualization, budget trend alerts, CI size comparison)

---

## 2026-03-12

### QUALITY-008: Stylelint Rule to Prevent `transition: all`

**Plan**: [docs/archive/plans/2026-03-12_quality-008-stylelint-transition-all.md](docs/archive/plans/2026-03-12_quality-008-stylelint-transition-all.md)
**Summary**: Added Stylelint `declaration-property-value-disallowed-list` rule blocking `transition: all` and `transition-property: all` with word-boundary regex. Preventive guard — zero existing violations. Documented convention in CLAUDE.md.
**Key Changes**:
- `.stylelintrc.json` — New `declaration-property-value-disallowed-list` rule with custom error message
- `CLAUDE.md` — Documented rule in CSS Linting section and Build System Pattern
**Spawned Tasks**: 2 items added to BACKLOG.md

### TEST-006: Automated OG Meta Tag Validation

**Plan**: [docs/archive/plans/2026-03-12_test-006-og-meta-validation.md](docs/archive/plans/2026-03-12_test-006-og-meta-validation.md)
**Summary**: Added 30 Playwright tests validating all OG/Twitter meta tags, core SEO tags, JSON-LD structured data, and cross-tag consistency in index.html. Catches regressions when HTML meta tags are modified.
**Key Changes**:
- `tests/seo/meta-tags.spec.js` — New test file with 5 test groups (Open Graph, Twitter Card, Core SEO, JSON-LD, Cross-tag Consistency)
- `CLAUDE.md` — Updated architecture, testing pattern, and build commands sections
**Spawned Tasks**: 2 items added to BACKLOG.md

### QUALITY-007: ESLint Integration for JavaScript

**Plan**: [docs/archive/plans/2026-03-12_quality-007-eslint.md](docs/archive/plans/2026-03-12_quality-007-eslint.md)
**Summary**: Added ESLint v9 flat config with three environment blocks (browser ES6+, Node.js CJS, Playwright ESM). Rules: `eslint:recommended` + `no-var` + `prefer-const`. Integrated into CI, lint-staged, and combined `npm run lint` script.
**Key Changes**:
- `eslint.config.js` — New ESLint v9 flat config with per-directory sourceType and globals
- `package.json` — Added `lint:js`, `lint:js:fix`, `lint` scripts + `*.js` lint-staged entry
- `.github/workflows/deploy.yml` — Added `Lint JS` step to lint job
- `js/main.js` — Fixed unused catch bindings (`catch(e)` → `catch`)
- Test files — Removed unused imports and parameters (3 files)
**Spawned Tasks**: 3 items added to BACKLOG.md

---

## 2026-03-11

### CI-002: Narrow Pages Deploy Artifact Path

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Replaced `upload-pages-artifact path: '.'` (full repo checkout) with a staging step that copies only production assets into `_site/` before upload. Source files, tests, docs, and learning projects are now excluded from deployment.
**Key Changes**:
- `.github/workflows/deploy.yml` — New "Stage production files" step in deploy job; `upload-pages-artifact` now uses `path: '_site'`
**Spawned Tasks**: 2 items added to BACKLOG.md

---

### CHALLENGE-001: Lighthouse CI in GitHub Actions

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added Lighthouse CI as a new parallel job in the GitHub Actions pipeline. Runs 3 audits against the local test server (desktop preset), asserts all 4 categories >= 90/100, and gates deployment alongside Playwright tests. Site scores 100/100 on all categories.
**Key Changes**:
- `lighthouserc.js` — New LHCI config (3 runs, desktop preset, `startServerCommand`, per-category thresholds)
- `.github/workflows/deploy.yml` — New `lighthouse` job (needs: build, parallel to test, gates deploy)
- `package.json` — Added `@lhci/cli` devDependency and `npm run lighthouse` script
- `.gitignore` — Added `.lighthouseci/`
- `CLAUDE.md` — Documented Lighthouse CI pattern, updated build system and architecture sections
**Spawned Tasks**: 2 items added to BACKLOG.md

---

## 2026-03-05

### QUALITY-006: Test Server Error Handling

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added `.on('error')` handler to `scripts/serve.js` for clear, actionable error messages on server startup failures. Handles EADDRINUSE (port in use), EACCES (permission denied), and generic errors with `process.exit(1)`, consistent with other build scripts.
**Key Changes**:
- `scripts/serve.js` — chained `.on('error')` handler after `.listen()` (lines 56-72)
- CLAUDE.md — documented 404 handling and error handling in Testing Pattern section
**Spawned Tasks**: 0 items

### QUALITY-005: Audit Remaining transition:all Usage

**Plan**: [docs/archive/plans/2026-03-05_quality-005-transition-all-audit.md](docs/archive/plans/2026-03-05_quality-005-transition-all-audit.md)
**Summary**: Audited all CSS source files for `transition: all` declarations. Found zero occurrences — POLISH-001 had already fixed all instances (`.btn` and `.project-card__link`). Confirmed with full Playwright test suite (198/198 passed). No code changes needed.
**Key Changes**:
- Verification-only audit: no CSS source files contain `transition: all`
- All 15+ transition declarations use explicit property lists
**Spawned Tasks**: 2 items added to BACKLOG.md (Stylelint rule for prevention, convention documentation)

### SEO-007: Automate Sitemap lastmod Updates

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added `scripts/update-sitemap.js` as the first step of `npm run build`. Reads last git commit date for `index.html` via `git log -1 --format=%aI` and updates `<lastmod>` in `sitemap.xml`. Falls back to HEAD commit date for shallow clones. Idempotent — skips write if date unchanged. Added `sitemap.xml` to CI build artifact for proper deployment.
**Key Changes**:
- New `scripts/update-sitemap.js` — git-driven sitemap lastmod updater
- `package.json` `build` script prepended with `node scripts/update-sitemap.js &&`
- `.github/workflows/deploy.yml` — added `sitemap.xml` to build-output artifact
**Spawned Tasks**: 0 items

---

## 2026-02-25

### PERF-008: Build Size Reporting

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added `scripts/report-sizes.js` as the final step of `npm run build`. Prints an aligned table of CSS and JS asset sizes: raw, minified (JS source → dist), and gzip. Enforces gzip size budgets (CSS: 20 KB, JS: 10 KB) with warnings. Zero new dependencies — uses Node built-in `zlib.gzipSync()`.
**Key Changes**:
- New `scripts/report-sizes.js` — globs `dist/` for hashed files, reports sizes with budget warnings
- `package.json` `build` script appended with `&& node scripts/report-sizes.js`
**Spawned Tasks**: 3 items added to BACKLOG.md

---

## 2026-02-24

### TEST-005: Reduced Motion Accessibility Test

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added 8 Playwright tests verifying page accessibility under `prefers-reduced-motion: reduce` — element visibility, filter functionality (category filter, toggle-to-reset, URL hash), and WCAG 2.1 AA axe scans across both themes. Discovered and fixed hover specificity bug (`.filter-btn--active` → `.filter-btn.filter-btn--active`) and two dark theme category badge contrast violations (`--color-category-web`, `--color-category-tools`).
**Key Changes**:
- New test file `tests/filter/reduced-motion.spec.js` with 8 tests
- CSS hover specificity fix: double-class selector (0,2,0) beats `:hover` (0,1,1)
- Dark theme `--color-category-web`: `#2196f3` → `#42a5f5` (contrast 4.05:1 → passes 4.5:1)
- Dark theme `--color-category-tools`: `#9c27b0` → `#ce93d8` (contrast 2.31:1 → passes 4.5:1)
- Regenerated inline critical CSS in index.html and 404.html
**Spawned Tasks**: 3 items added to BACKLOG.md

---

### CI-001: Separate CI Workflow Jobs

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Split the monolithic `build-and-test` GitHub Actions job into 4 separate jobs (lint → build → test → deploy) with artifact passing between jobs. Tests gate deployment, Pages artifact no longer includes `node_modules/`. Updated `upload-pages-artifact` from v3 to v4.
**Key Changes**:
- Split `build-and-test` into `lint`, `build`, `test`, `deploy` jobs
- Build uploads small overlay artifact (index.html, 404.html, dist/) with 1-day retention
- Test job: checkout + npm ci + download build artifact overlay
- Deploy job: checkout + download build artifact + configure-pages + upload-pages-artifact + deploy-pages
- Deploy gated by both build and test (`needs: [build, test]`)
- Moved `configure-pages` + `upload-pages-artifact` to deploy job (no `node_modules/` in Pages artifact)
- Bumped `upload-pages-artifact` from `@v3` to `@v4`
**Spawned Tasks**: 0 items added to BACKLOG.md

---

## 2026-02-22

### PERF-007: JS Cache-busting for main.js

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Extended the build system to apply content-hash cache-busting to `js/main.js`, matching the existing CSS pattern. Replaced `hash-css.js` with a config-driven `hash-assets.js` that handles both CSS and JS assets. Added terser minification for JS (72% size reduction: 19,990 → 5,692 bytes).
**Key Changes**:
- Created `scripts/hash-assets.js` with config-driven ASSETS array (replaces `hash-css.js`)
- Deleted `scripts/hash-css.js` (superseded)
- Added terser devDependency for JS minification before hashing
- Updated npm scripts: `hash:css` → `hash:assets`
- JS output: `dist/main.[hash].js` (content-hashed, minified)
- Watch mode unhashes JS to `js/main.js` (source), CSS to `dist/style.css`
- Updated CLAUDE.md (6 sections) with new script name and JS hashing documentation
**Spawned Tasks**: 3 items added to BACKLOG.md (JS source maps, ESLint integration, watch mode JS sync)

---

## 2026-02-17

### TEST-004: Theme-specific Axe Scanning

**Plan**: [docs/archive/plans/2026-02-17_test-004-theme-specific-axe-scanning.md](../archive/plans/2026-02-17_test-004-theme-specific-axe-scanning.md)
**Summary**: Added explicit light and dark theme WCAG 2.1 AA scanning to axe-scan.spec.js. Tests immediately caught a real dark theme contrast violation (`--color-text-muted: #6b6b6b` → fixed to `#8a8a8a`). Also revealed existing tests ran in light theme all along (Playwright defaults colorScheme to 'light').
**Key Changes**:
- Added `setTheme(theme)` to FilterPage POM (sets data-theme, waits 400ms for transitions)
- Added nested Light/Dark theme describes with 4 new tests (page load + active IoT filter)
- Fixed dark theme `--color-text-muted` from `#6b6b6b` to `#8a8a8a` for WCAG AA compliance (~5.9:1 contrast)
- Test suite grew from 162 to 174 tests (12 new: 4 themes × 3 browsers)
**Spawned Tasks**: 3 items added to BACKLOG.md (CSS variable timing, animation theme tests, prefers-color-scheme path)

### QUALITY-004: Pre-commit Hook with Husky + lint-staged

**Plan**: [docs/archive/plans/2026-02-17_quality-004-pre-commit-hook-husky.md](../archive/plans/2026-02-17_quality-004-pre-commit-hook-husky.md)
**Summary**: Added Husky v9 pre-commit hook with lint-staged to run Stylelint --fix on staged CSS files before each commit. Lint failures block the commit. CI skips hook installation via HUSKY=0 env variable.
**Key Changes**:
- Installed `husky` (^9.1.7) and `lint-staged` (^16.2.7) as devDependencies
- Added `"prepare": "husky"` script and `"lint-staged"` config in package.json
- Created `.husky/pre-commit` hook calling `npx lint-staged`
- Added `HUSKY: 0` env to CI workflow `npm ci` step
**Spawned Tasks**: 2 items added to BACKLOG.md (extend lint-staged with more linters, commitlint)

---

## 2026-02-16

### PERF-006: Inline Critical CSS

**Plan**: [docs/planning/plans/2026-02-16_perf-006-inline-critical-css.md](plans/2026-02-16_perf-006-inline-critical-css.md)
**Summary**: Implemented critical CSS inlining using Google's Critters library. Above-fold styles extracted and inlined in `<style>` tags, full CSS loaded asynchronously via `media="print" onload` pattern. Includes noscript fallback, light theme variable injection, and idempotent restore mode for development.
**Key Changes**:
- Created `scripts/inline-css.js` with Critters wrapper, post-processing fixes, and `--restore` mode
- Updated `package.json` build pipeline: `build:css` -> `unhash` -> `inline:css` -> `hash:css`
- Added `critters` as devDependency
- Both `index.html` and `404.html` now have inline critical CSS (~16 KB and ~8 KB respectively)
- Updated CLAUDE.md with critical CSS inlining patterns and build system documentation
**Spawned Tasks**: 3 items added to BACKLOG.md (reduce inline size, upstream CSS variable extraction, automated size regression)

---

### TEST-003: Add CSS Linting with Stylelint

**Plan**: [docs/archive/plans/2026-02-16_test-003-css-linting-stylelint.md](docs/archive/plans/2026-02-16_test-003-css-linting-stylelint.md)
**Summary**: Set up Stylelint with stylelint-config-standard for CSS quality enforcement. BEM naming, kebab-case custom properties, modern color notation enforced. Integrated with CI pipeline (lint → build → test → deploy).
**Key Changes**:
- Added `.stylelintrc.json` with 7 rule overrides matching project conventions
- Added `lint:css` and `lint:css:fix` npm scripts
- Added "Lint CSS" step to GitHub Actions CI workflow
- Auto-fixed all CSS to modern notation (rgb(), range media queries, shorthand)
- Replaced deprecated `clip` with `clip-path` in `.sr-only`
**Spawned Tasks**: 3 items added to BACKLOG.md (stylelint-order, pre-commit hook, VS Code extension)

---

## 2026-02-13

### Social Card Preview Testing (SEO-006)

**Plan**: [docs/archive/plans/2026-02-13_seo-006-social-card-preview-testing.md](../archive/plans/2026-02-13_seo-006-social-card-preview-testing.md)
**Summary**: Validated OG/Twitter card rendering across 5 social platforms (Facebook, X, LinkedIn, Discord, WhatsApp) using programmatic validation and opengraph.xyz visual previews. All 16 meta tag checks passed. Added missing `twitter:image:alt` for accessibility. Created reusable `docs/SEO_TESTING.md` checklist.
**Key Changes**:
- Added `twitter:image:alt` meta tag to `index.html`
- Created `docs/SEO_TESTING.md` (reusable validation checklist)
- Captured preview screenshots for all 5 platforms in `docs/screenshots/`
**Spawned Tasks**: 2 items added to BACKLOG.md (automated OG CI validation, Facebook Debugger validation)

---

## 2026-02-12

### Focus Indicator Transition Animation (POLISH-001)

**Plan**: [docs/archive/plans/2026-02-12_polish-001-focus-indicator-transition.md](../archive/plans/2026-02-12_polish-001-focus-indicator-transition.md)
**Summary**: Added subtle 150ms fade-in/out for focus outlines on all interactive elements (links, buttons) using `outline-color` transition from transparent. Fixed `transition: all` on `.btn` and `.project-card__link` with explicit property lists.
**Key Changes**:
- Set permanent transparent outline on all `a`/`button` in `reset.css` with `outline-color` transition
- Added `outline-color` to transitions for `.btn`, `.project-card__link`, `.theme-toggle`, `.filter-btn`
- Fixed `transition: all` on `.btn` and `.project-card__link` (replaced with explicit properties)
- Removed `.btn` from `main.css` theme transition group (cascade conflict fix)
**Spawned Tasks**: 2 items added to BACKLOG.md (audit `transition: all`, focus transition CSS variable)

---

### Accessibility Regression Tests (TEST-002)

**Plan**: [docs/planning/plans/2026-02-12_test-002-accessibility-regression-tests.md](plans/2026-02-12_test-002-accessibility-regression-tests.md)
**Summary**: Added automated WCAG 2.1 AA accessibility scanning to Playwright test suite using `@axe-core/playwright`. Created 8 tests covering page load and all interaction states (filter clicks, keyboard nav, URL hash, toggle-to-reset). Fixed 4 light-theme color contrast violations discovered during testing.
**Key Changes**:
- Created `tests/utils/axe-helper.js` with `checkAccessibility(page, options)` utility
- Created `tests/filter/axe-scan.spec.js` with 8 tests (24 total across 3 browsers)
- Added `waitForScrollAnimations()` to FilterPage POM to prevent false positives
- Fixed WCAG AA contrast: `--color-text-muted`, `--color-category-backend`, `--color-status-active`, `--color-category-iot`
**Spawned Tasks**: 2 items added to BACKLOG.md (theme-specific scanning, reduced motion test)

---

## 2026-02-11

### Add CSS Specificity Documentation (QUALITY-003)

**Plan**: [docs/archive/plans/2026-02-11_quality-003-css-specificity-documentation.md](../archive/plans/2026-02-11_quality-003-css-specificity-documentation.md)
**Summary**: Added comprehensive specificity hierarchy documentation to the filter animations header comment in `components.css`. Documents all 9 scroll/filter animation selectors with their specificity values, explains the cascade order dependency, and references BUG-003.
**Key Changes**:
- Replaced 4-line header comment with 22-line documentation block including specificity table
- Documents 6 selectors sharing (0,2,0) specificity and why cascade order matters
- Includes "DO NOT REORDER" warning with BUG-003 reference
**Spawned Tasks**: 2 items added to BACKLOG.md (Stylelint section ordering rule, CSS layers for explicit priority)

---

## 2026-02-10

### Centralize activateFilter() Function (QUALITY-002)

**Plan**: [docs/archive/plans/2026-02-10_quality-002-centralize-activate-filter.md](../archive/plans/2026-02-10_quality-002-centralize-activate-filter.md)
**Summary**: Created centralized `activateFilter(category, options)` function in `js/main.js` to DRY up duplicated filter activation logic from click handler and `applyHashFilter()`. Uses options object pattern for explicit control over hash updates and conditional focus.
**Key Changes**:
- Added `activateFilter()` function with options object (`shouldUpdateHash`, `conditionalFocus`)
- Simplified click handler from 3 lines to 1 call
- Simplified `applyHashFilter()` from 12 lines to 2 calls
- Guard clause with `!isAnimating` check to handle stale `currentFilter` during rapid clicks
**Spawned Tasks**: 2 items added to BACKLOG.md (stabilize rapid-click tests, unify resetFilter)

---

### Centralize resetFilter() Function (QUALITY-001)

**Plan**: [docs/archive/plans/2026-02-10_quality-001-centralize-reset-filter.md](../archive/plans/2026-02-10_quality-001-centralize-reset-filter.md)
**Summary**: Extracted `resetFilter()` function in `js/main.js` to DRY up duplicated 4-line reset sequence from toggle-to-reset click handler and Escape key handler. Function includes internal guard clause (`if (currentFilter === "all") return`).
**Key Changes**:
- Added `resetFilter()` function (lines 432-442) with internal guard
- Simplified toggle-to-reset click handler (1 call instead of 4)
- Simplified Escape key handler (1 call instead of guard + 4)
**Spawned Tasks**: 0 new items (QUALITY-002 already in TODO.md)

---

### Bing Webmaster Tools Verification (SEO-005)

**Plan**: [docs/archive/plans/2026-02-10_seo-005-bing-webmaster-tools.md](../archive/plans/2026-02-10_seo-005-bing-webmaster-tools.md)
**Summary**: Verified site ownership in Bing Webmaster Tools via Google Search Console import (auto-verification, no meta tag needed). Submitted sitemap for Microsoft search coverage.
**Key Changes**:
- Site verified via GSC import (no code changes to `index.html`)
- Sitemap submitted to Bing (status: Processing, 1 URL discovered)
- Documentation updates only (CLAUDE.md, TODO/DONE/BACKLOG)
**Spawned Tasks**: 2 items added to BACKLOG.md (monitor Bing indexing, IndexNow protocol)

---

## 2026-02-09

### Add Playwright E2E Tests for Filter Animations (TEST-001)

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added comprehensive Playwright e2e test suite covering 46 tests across 3 browsers (Chromium, Firefox, WebKit) — 138 total. Tests cover basic filtering, toggle behavior, URL hash integration, animation states, keyboard navigation, accessibility (ARIA), and rapid click handling. Includes Page Object Model, CSS variable-based timing utilities, custom static server, and CI integration gating deployment.
**Key Changes**:
- Created 7 spec files in `tests/filter/` covering all filter interactions
- Created `tests/pages/FilterPage.js` (Page Object Model) and `tests/utils/timing.js`
- Created `scripts/serve.js` custom static server on port 4173
- Updated `deploy.yml` to run tests before deployment (build-and-test single job)
- Added `@playwright/test` devDep and test scripts to `package.json`
**Spawned Tasks**: 2 items added to BACKLOG.md (axe-core integration, visual regression snapshots)

---

### Add Cache-Busting with Content Hash (PERF-005)

**Plan**: [docs/archive/plans/2026-02-09_perf-005-cache-busting-content-hash.md](../archive/plans/2026-02-09_perf-005-cache-busting-content-hash.md)
**Summary**: Added post-build Node.js script that generates content-hashed CSS filenames (e.g., `style.8795488a.css`) for reliable browser cache invalidation. Zero new npm dependencies — uses Node.js built-ins (fs, crypto, path). Watch mode unhashes references automatically.
**Key Changes**:
- scripts/hash-css.js: SHA-256 hash, rename, HTML ref update, cleanup, validation
- package.json: Split build into `build:css` + `hash:css` pipeline; watch unhashes first
- index.html + 404.html: CSS reference updated to hashed filename
- CLAUDE.md: Updated build-commands, architecture, patterns sections
**Spawned Tasks**: 2 items added to BACKLOG.md (JS cache-busting, build size reporting)

---

### Add CSS Minification with cssnano (PERF-004)

**Plan**: [docs/archive/plans/2026-02-09_perf-004-css-minification-cssnano.md](../archive/plans/2026-02-09_perf-004-css-minification-cssnano.md)
**Summary**: Added cssnano to PostCSS build pipeline for production CSS minification. File size reduced from 27,223 to 19,177 bytes (29.6% smaller). Watch mode stays unminified for development debugging.
**Key Changes**:
- postcss.config.js: Function export with conditional cssnano via `ctx.env === 'production'`
- package.json: Added `--env production` to build script, added cssnano ^7.1.2 dependency
- CLAUDE.md: Updated 3 build documentation sections with minification info
**Spawned Tasks**: 2 items added to BACKLOG.md (source maps for production, build size reporting)

---

## 2026-02-05

### Update PROJECT.md (DOCS-001)

**Plan**: [docs/archive/plans/2026-02-05_docs-001-update-project-md.md](../archive/plans/2026-02-05_docs-001-update-project-md.md)
**Summary**: Comprehensive audit and update of PROJECT.md against actual codebase. Fixed 4 discrepancies, expanded 4 incomplete sections, added 3 new sections (SEO, PWA, Data Attributes).
**Key Changes**:
- Added 404.html, SEO files, PWA manifest to Project Structure
- Added Data Attributes table (7 attributes), SEO Configuration section, PWA & Favicon section
- Replaced External Links with External Services (added Telegram, GSC; removed Frontend Mentor)
- Expanded Accessibility Requirements (5 → 8), CI/CD Pipeline (5 → 7 steps), Pre-deployment Checklist (6 → 11)
**Spawned Tasks**: 2 items added to BACKLOG.md (PROJECT.md freshness validation, automated link inventory)

---

### Improve Focus Indicators (A11Y-002)

**Plan**: [docs/archive/plans/2026-02-05_a11y-002-improve-focus-indicators.md](../archive/plans/2026-02-05_a11y-002-improve-focus-indicators.md)
**Summary**: Added centralized focus CSS custom properties, fixed WCAG contrast failures on colored backgrounds (active filter buttons, primary buttons), and added explicit `:focus-visible` rules for all interactive elements.
**Key Changes**:
- Added 4 focus CSS variables (`--focus-outline-width`, `--focus-outline-offset`, `--focus-outline-color`, `--focus-outline-color-high-contrast`)
- Added high-contrast focus outlines for `.btn--primary` and `.filter-btn--active` (white in dark theme, dark in light theme)
- Added explicit `:focus-visible` for `.project-card__link`, `.contact__link`, and `button` baseline
- Replaced hardcoded `2px` values with CSS variables across 3 files
**Spawned Tasks**: 2 items added to BACKLOG.md (focus transition animation, focus-within for project cards)

---

## 2026-02-04

### Screen Reader Testing (A11Y-001)

**Plan**: [docs/archive/plans/2026-02-04_a11y-001-screen-reader-testing.md](../archive/plans/2026-02-04_a11y-001-screen-reader-testing.md)
**Summary**: Audited filter toolbar accessibility and fixed 3 screen reader issues: delayed live region announcements (moved before animations), awkward grammar in "all" category, lowercase category names, and double button announcements.
**Key Changes**:
- Moved `announceFilterResults()` before animations for instant feedback (was 700-1000ms delayed)
- Fixed grammar: "Showing all 7 projects" (was "Showing 7 all projects")
- Fixed casing: "Showing 3 IoT projects" (was "iot")
- Wrapped button count in `aria-hidden` span to prevent double announcement
**Spawned Tasks**: 2 items added to BACKLOG.md (automated screen reader testing, announcement logging)

---

### Improve Meta Descriptions (SEO-004)

**Plan**: [docs/archive/plans/2026-02-04_seo-004-improve-meta-descriptions.md](../archive/plans/2026-02-04_seo-004-improve-meta-descriptions.md)
**Summary**: Optimized all 5 description fields across the portfolio site for better search CTR. Meta description expanded from 98 to 160 chars with keywords and availability CTA. Also fixed site.webmanifest placeholder values.
**Key Changes**:
- Meta description: 98→160 chars with Python/Arduino/TypeScript keywords + "Available for new opportunities"
- OG/Twitter descriptions: rewritten with "explore real-world projects" CTA (153 chars)
- JSON-LD Person description: added tech specifics + opportunity signal (148 chars)
- 404 meta description: 45→102 chars with portfolio redirect context
- Fixed site.webmanifest "MyWebSite"/"MySite" → "Alexey Minakov | Software Developer"/"AM Portfolio"
**Spawned Tasks**: 2 items added to BACKLOG.md (description char count tracking, social card preview testing)

---

### Google Search Console Verification (SEO-003)

**Plan**: [docs/archive/plans/2026-02-04_seo-003-google-search-console.md](../archive/plans/2026-02-04_seo-003-google-search-console.md)
**Summary**: Added Google Search Console verification meta tag to `index.html` using URL prefix property method. Updated `sitemap.xml` lastmod date to reflect recent changes.
**Key Changes**:
- Added `<meta name="google-site-verification">` to `index.html` `<head>` (after `theme-color`)
- Updated `sitemap.xml` `<lastmod>` from `2026-01-28` to `2026-02-04`
**Spawned Tasks**: 1 item added to BACKLOG.md (Bing Webmaster Tools verification)

---

### Filter Count Badges (FEAT-006)

**Plan**: [docs/archive/plans/2026-02-04_feat-006-filter-count-badges.md](../archive/plans/2026-02-04_feat-006-filter-count-badges.md)
**Summary**: Added project count badges to filter buttons showing number of projects per category (e.g., "Backend (1)", "IoT (3)", "All (7)"). Counts calculated from DOM at page load, with clean `aria-label` for screen readers.
**Key Changes**:
- Added `calculateCategoryCounts()` and `updateButtonLabels()` functions in `js/main.js`
- Inline parentheses format preserves original button casing ("IoT" not "Iot")
- Screen reader labels: "Backend, 1 project" (singular/plural handled)
**Spawned Tasks**: 2 items added to BACKLOG.md (animated count transitions, zero-count button dimming)

---

### Fix Filter Animation Failures (BUG-003)

**Plan**: N/A (iterative debugging, no formal plan document)
**Summary**: Fixed three compounding root causes that made filter animations invisible or intermittent: CSS cascade order conflict between scroll and filter animation systems, missing `transition: none` on entrance start state, and parallel entrance/exit causing CSS columns layout thrashing. Also fixed cards below viewport fold disappearing after animation cleanup.
**Key Changes**:
- Reordered CSS sections: filter animations after scroll animations (cascade order fix)
- Added `transition: none` to `.project-card--filtering-in` start state
- Sequenced entrance after exit in JS (replaced parallel with sequential)
- Replaced double rAF with forced reflow (`offsetHeight`)
- Added `is-visible` class in cleanup to prevent scroll animation state loss
- Changed filter behavior: all visible cards exit, then target cards enter
**Spawned Tasks**: 2 items added to BACKLOG.md (CSS specificity documentation, animation integration tests)

---

## 2026-02-03

### Escape Key to Reset Filter (FEAT-005)

**Plan**: N/A (simple feature, no plan document)
**Summary**: Added Escape key handler to reset project filter to "all" when pressed while a filter button has focus. Follows existing roving tabindex keyboard navigation pattern.
**Key Changes**:
- Added `case "Escape"` to keyboard navigation switch in `js/main.js` (lines 419-428)
- Guard clause: only resets if `currentFilter !== "all"`
- Reuses existing functions: `setActiveButton()`, `allButton.focus()`, `filterProjects()`, `updateHash()`
- Live region announces results automatically via `filterProjects()`
**Spawned Tasks**: 2 items added to BACKLOG.md (centralized reset function, keyboard shortcut documentation)

---

### URL Hash-Based Filtering (FEAT-004)

**Plan**: N/A (implemented via PR workflow)
**Summary**: Added shareable filter links with URL hash integration (`#filter=backend`, etc.). Filter state persists in URL, browser back/forward navigation works, and focus management respects user context.
**Key Changes**:
- Added `getCategoryFromHash()`, `updateHash()`, `applyHashFilter()` functions in `js/main.js`
- URL hash updates when filter is clicked, removed when reset to "all"
- `popstate` event listener syncs filter with browser navigation
- Conditional focus: only moves focus to active button if user was already in filter toolbar (prevents jarring focus jumps on page load)
- Updated CLAUDE.md with URL Hash Integration pattern documentation
**Spawned Tasks**: None

---

### Enhanced Filter Animations (FEAT-003)

**Plan**: [docs/planning/plans/2026-02-03_feat-003-enhanced-filter-animations.md](plans/2026-02-03_feat-003-enhanced-filter-animations.md)
**Summary**: Added staggered fade + scale animations for project card filtering. Cards now smoothly animate when appearing/disappearing with 350ms duration and 30ms stagger delay between cards. Respects prefers-reduced-motion.
**Key Changes**:
- Added CSS animation classes (filtering-out, filtering-in, is-filtering)
- Added CSS variables for animation timing in variables.css
- Refactored filterProjects() with 4-phase animation orchestration
- Handles rapid clicks gracefully (cancels pending animations)
- Screen reader announcements delayed until animation completes
**Spawned Tasks**: 1 item added to BACKLOG.md (Playwright animation tests)

---

### Bundle CSS Files (PERF-003)

**Plan**: [docs/planning/plans/2026-02-03_perf-003-bundle-css.md](plans/2026-02-03_perf-003-bundle-css.md)
**Summary**: Added PostCSS build system to bundle 6 modular CSS files (using @import) into a single `dist/style.css` for production. Reduces HTTP requests from 6 to 1. GitHub Actions CI/CD workflow handles building and deploying.
**Key Changes**:
- Created `package.json` with PostCSS dependencies and build scripts
- Created `postcss.config.js` with postcss-import plugin
- Created `.github/workflows/deploy.yml` for CI/CD
- Updated HTML files to reference `dist/style.css`
- Added `dist/`, `node_modules/` to `.gitignore`
**Spawned Tasks**: 2 items added to BACKLOG.md (CSS minification, cache-busting)

---

## 2026-02-02

### Add Font Preload Hints (PERF-002)

**Plan**: [docs/archive/plans/2026-02-02_perf-002-font-preload-hint.md](../archive/plans/2026-02-02_perf-002-font-preload-hint.md)
**Summary**: Added `<link rel="preload">` for both Inter WOFF2 font files (latin and latin-ext) in `index.html` and `404.html` to start font downloads earlier in the critical rendering path, reducing FOUT and improving LCP.
**Key Changes**:
- Added two `<link rel="preload">` tags in `<head>` of both `index.html` and `404.html`
- Placed early in `<head>` (after favicons) for maximum benefit
- Includes `crossorigin` attribute (required per spec for font preloads)
**Spawned Tasks**: 2 items added to BACKLOG.md (inline critical CSS, Lighthouse CI)

---

### Fix Toggle-to-Reset Tabindex Desync (BUG-002)

**Plan**: [docs/archive/plans/2026-02-02_bug-002-tabindex-desync.md](../archive/plans/2026-02-02_bug-002-tabindex-desync.md)
**Summary**: Fixed focus/tabindex desync when clicking an active filter to reset to "All". Added `allButton.focus()` after `setActiveButton(allButton)` in the toggle-to-reset click handler to keep focus in sync with the roving tabindex state.
**Key Changes**:
- Added `allButton.focus()` at `js/main.js:200` in the toggle-to-reset branch
**Spawned Tasks**: 2 items added to BACKLOG.md (centralize filter activation, accessibility regression tests)

---

### Fix Theme Button Overlapping Header on Mobile (BUG-001)

**Plan**: [docs/archive/plans/2026-02-02_bug-001-theme-button-overlap.md](../archive/plans/2026-02-02_bug-001-theme-button-overlap.md)
**Summary**: Fixed theme toggle button overlapping navigation links on mobile by changing nav from absolute-positioned toggle to flexbox layout with toggle in normal document flow.
**Key Changes**:
- Changed `.nav` from `position: relative` to `display: flex; align-items: center`
- Changed `.theme-toggle` from `position: absolute` to `position: relative; flex-shrink: 0` (in-flow)
- Reduced `.nav__list` gap on mobile (`--space-3`), restored at tablet breakpoint (`--space-6`)
**Spawned Tasks**: 2 items added to BACKLOG.md (CSS Grid centering, hamburger menu)

---

## 2026-01-29

### Filter Keyboard Navigation (FEAT-002)

**Plan**: [docs/archive/plans/2026-01-29_feat-002-filter-keyboard-nav.md](../archive/plans/2026-01-29_feat-002-filter-keyboard-nav.md)
**Summary**: Added WAI-ARIA roving tabindex keyboard navigation to project filter buttons. Arrow keys move focus between filters, Home/End jump to first/last, Enter/Space activates. Live region announces filter results to screen readers.
**Key Changes**:
- Changed filter container from `role="group"` to `role="toolbar"` with roving tabindex
- Added `updateTabindex()`, `announceFilterResults()`, and keydown handler to `initProjectFilter()`
- Added `#filter-status` live region with `aria-live="polite"` for screen reader announcements
- No CSS changes needed (existing `:focus-visible` and `.sr-only` styles reused)
**Spawned Tasks**: 2 items added to BACKLOG.md (Escape key reset, screen reader testing)

---

### Project Metadata Badges (FEAT-001)

**Plan**: [docs/archive/plans/2026-01-29_feat-001-project-metadata-badges.md](../archive/plans/2026-01-29_feat-001-project-metadata-badges.md)
**Summary**: Added "last updated" dates and "In Development" status badges to all 7 project cards. Semantic HTML (`<footer>`, `<time>`), dedicated status color variables, CSS pulse animation on status dot, theme-aware transitions.
**Key Changes**:
- Added `--color-status-active` / `--color-status-active-bg` design tokens (3 theme contexts)
- Added `.project-card__footer`, `.project-card__status`, `.project-card__status-dot` CSS components
- Added `<footer>` metadata markup to all 7 project cards (3 active, 4 date-only)
- Updated CLAUDE.md with new patterns and "Adding New Projects" template
**Spawned Tasks**: 3 items added to BACKLOG.md (auto-update dates, additional statuses, date localization)

---

### Self-host Google Fonts (PERF-001)

**Plan**: [docs/archive/plans/2026-01-29_perf-001-self-host-fonts.md](../archive/plans/2026-01-29_perf-001-self-host-fonts.md)
**Summary**: Replaced Google Fonts CDN dependency with self-hosted Inter variable font files (woff2). Eliminates 3 external HTTP requests, improves FCP, and removes privacy concerns.
**Key Changes**:
- Downloaded Inter variable font (Latin + Latin Extended subsets) to `fonts/` directory
- Created `css/fonts.css` with @font-face declarations using unicode-range subsetting
- Removed Google Fonts `<link>` tags from `index.html` and `404.html`
- Added `@import "fonts.css"` as first import in `css/main.css`
**Spawned Tasks**: 2 items added to BACKLOG.md (font preload hint, update PROJECT.md dependencies)

---

### Add JSON-LD structured data (SEO-002)

**Plan**: N/A (implemented via feature-dev workflow)
**Summary**: Added JSON-LD structured data to `index.html` with `Person` and `WebSite` schema types in a single `@graph`. Improves search engine understanding with rich snippets (name, job title, social links, skills).
**Key Changes**:
- Added `<script type="application/ld+json">` in `<head>` with `@graph` containing Person + WebSite schemas
- Person schema: name, jobTitle, url, email, description, sameAs (GitHub, LinkedIn, Telegram, Wokwi), knowsAbout (10 key skills)
- WebSite schema: name, url, cross-referenced to Person via `author` using `@id`
- Placed after canonical URL, before theme initialization script
**Spawned Tasks**: 2 items added to BACKLOG.md (profile image for Person schema, additional schema types)

---

### Add robots.txt and sitemap.xml (SEO-001)

**Plan**: [docs/archive/plans/2026-01-29_seo-001-robots-sitemap.md](../archive/plans/2026-01-29_seo-001-robots-sitemap.md)
**Summary**: Created `robots.txt` and `sitemap.xml` at project root for proper search engine indexing. robots.txt allows main site crawling while blocking learning project directories; sitemap.xml lists homepage with git-derived lastmod date.
**Key Changes**:
- Created `robots.txt` with crawler rules (allow main site, block `/freecodecamp/`, `/frontendmentor/`, `/MDN/`, `/other/`, `/docs/`)
- Created `sitemap.xml` with homepage entry (lastmod: 2026-01-28, changefreq: monthly, priority: 1.0)
- Sitemap directive in robots.txt points to sitemap.xml
**Spawned Tasks**: 3 items added to BACKLOG.md (automate lastmod, expand sitemap, Google Search Console)

---

## 2026-01-28

### Create 404 Page (LP-003)

**Task Reference**: TODO.md LP-003
**Plan Document**: None (implemented via feature-dev workflow)

**Implementation**:
Custom 404 error page for GitHub Pages with animated GIF, matching site design, and theme support.

**Key Changes**:
- Created `404.html` with full header navigation and theme toggle
- Added `.error-page` CSS component styles in `components.css`
- Included user-provided animated GIF from Tenor (`404.gif`)
- Reuses `main.js` for DRY theme toggle and copyright year

**Files Changed**:
- `404.html` - New custom 404 error page
- `css/components.css` - Added `.error-page` component styles (lines 416-462)
- `404.gif` - User-provided animated GIF

**Acceptance Criteria Met**:
- [x] 404.html created matching site design
- [x] Navigation back to home page
- [x] Theme toggle functional (shares settings with main site)

**Technical Decisions**:
- **Reuse main.js**: Chosen over inline JS for DRY principle (theme toggle code shared)
- **Full header**: Includes navigation links prefixed with `/#` to navigate to home sections
- **Responsive typography**: `clamp(4rem, 15vw, 8rem)` for 404 title

**Lessons Learned**:
- Python `http.server` doesn't support custom 404 pages (use `npx serve` or test directly)
- GitHub Pages automatically serves `404.html` for missing URLs
- Navigation links from 404 to home sections need `/#` prefix (e.g., `/#projects`)

**Follow-up Tasks**: None

---

### Scroll Animations (LP-002)

**Task Reference**: TODO.md LP-002
**Plan Document**: None (implemented via worker2 branch)

**Implementation**:
Added progressive reveal animations using Intersection Observer with data-attribute based configuration.

**Key Changes**:
- Elements marked with `data-animate` attribute fade+slide up when entering viewport
- Stagger effect via `data-animate-delay="N"` attribute (milliseconds)
- CSS transitions (not keyframes) for smoother performance
- Combined transition declarations preserve theme transitions on cards/skills
- Double `requestAnimationFrame` ensures initial hidden state paints before observing

**Files Changed**:
- `index.html` - Added `data-animate` and `data-animate-delay` attributes to animated elements
- `css/components.css` - Animation styles with `[data-animate]` selectors
- `js/main.js` - `initScrollAnimations()` and `setupAnimationObserver()` functions
- `CLAUDE.md` - Scroll animation pattern documentation

**Acceptance Criteria Met**:
- [x] Intersection Observer implemented
- [x] Animations respect `prefers-reduced-motion`
- [x] Animations are subtle and professional

**Technical Decisions**:
- **Data attributes over classes**: More explicit in HTML, configurable delays per element
- **CSS transitions over keyframes**: Simpler, works better with existing theme transitions
- **Combined transition declarations**: Preserves theme color transitions on `.project-card` and `.skill-group`

**Lessons Learned**:
- Data-attribute approach (`data-animate`) makes animation configuration visible in HTML
- Double `requestAnimationFrame` needed to ensure browser paints hidden state before observing
- Elements with existing transitions need combined declarations to preserve all properties

**Follow-up Tasks**: None

---

### Project Filtering by Category (LP-001)

**Task Reference**: TODO.md LP-001
**Plan Document**: None (hybrid implementation from worker branches)

**Implementation**:
Added client-side project filtering with category buttons, smooth animations, and immediate layout reflow.

**Key Changes**:
- Created filter button UI with category-colored active states
- Implemented JavaScript filtering with toggle-to-reset behavior (clicking active filter resets to "All")
- Hidden cards use `position: absolute` for immediate layout reflow (visible cards fill gaps)
- Added `aria-pressed` attributes and `role="group"` for accessibility
- Smooth opacity + scale transition for visual feedback

**Files Changed**:
- `index.html` - Filter buttons UI with data-filter attributes
- `css/components.css` - Filter button styles, category colors, hidden card state
- `js/main.js` - `initProjectFilter()` function with helper methods
- `CLAUDE.md` - Project filtering pattern documentation

**Acceptance Criteria Met**:
- [x] Category filter UI implemented
- [x] Projects filter correctly
- [x] Smooth transition animation

**Technical Decisions**:
- **JavaScript over CSS-only**: Enables toggle-to-reset UX and `aria-pressed` updates
- **Immediate layout reflow**: Hidden cards use `position: absolute` (vs `display: none` delay)
- **Category-colored buttons**: Active state matches category badge color (backend=cyan, iot=green, web=purple, tools=orange)

**Lessons Learned**:
- `position: absolute; visibility: hidden` removes element from flow while allowing opacity transition
- Toggle-to-reset pattern (clicking active filter resets to "All") improves discoverability
- `aria-pressed` on toggle buttons improves screen reader experience

**Follow-up Tasks**: 3 improvements added to BACKLOG.md (URL hash filtering, count badges, keyboard navigation)

---

### Theme Toggle - Light/Dark Mode (MP-003)

**Task Reference**: TODO.md MP-003
**Plan Document**: [docs/planning/plans/2026-01-28_theme-toggle.md](plans/2026-01-28_theme-toggle.md)

**Implementation**:
Added light/dark theme toggle with system preference detection, localStorage persistence, and smooth transitions.

**Key Changes**:
- Created light theme color variables in `css/variables.css`
- Added `.theme-toggle` component with animated sun/moon icons
- Implemented theme switching JavaScript with error handling
- Added inline head script to prevent flash of wrong theme
- Progressive enhancement: CSS fallback for no-JS users

**Files Changed**:
- `css/variables.css` - Light theme color variables
- `css/components.css` - Theme toggle button styles
- `css/main.css` - Nav positioning and theme transitions
- `js/main.js` - Theme toggle logic
- `index.html` - Button HTML and inline script
- `CLAUDE.md` - Theme system documentation

**Acceptance Criteria Met**:
- [x] Theme toggle UI implemented
- [x] Preference saved to localStorage
- [x] Respects `prefers-color-scheme`

**Commits**:
- `11dcf26` - feat: Add theme toggle with light/dark mode support

**Lessons Learned**:
- Inline `<head>` script essential to prevent FOUC
- `data-theme` attribute pattern scales well for future themes
- localStorage must be wrapped in try-catch for private browsing

**Follow-up Tasks**:
- Consider dynamic `<meta name="theme-color">` update
- Consider three-way toggle (light/dark/auto)

---

### Add og:image for Social Sharing (MP-002)

**Task Reference**: TODO.md MP-002
**Plan Document**: None (straightforward task)

**Implementation**:
Added Open Graph and Twitter Card meta tags with custom social preview image.

**Key Changes**:
- Created 1200×630px OG image matching site design (SVG source + PNG)
- Added `og:image`, `og:image:width`, `og:image:height`, `og:image:alt` meta tags
- Added Twitter Card meta tags (`summary_large_image`)
- Extended og:title to 56 characters (optimal: 50-60)
- Extended og:description to 138 characters (optimal: 110-160)
- Added CTA button "View Projects →" to image

**Files Changed**:
- `index.html` - Added OG and Twitter Card meta tags
- `og-image.png` - Social preview image
- `og-image.svg` - Source file for future edits

**Acceptance Criteria Met**:
- [x] OG image designed and created
- [x] Meta tags added to index.html
- [x] Social sharing preview works correctly

**Commits**:
- `7d611f5` - Initial OG/Twitter meta tags + image
- `9cb9047` - Improved meta tags + CTA button

**Lessons Learned**:
- Open Graph is the universal standard (Facebook, LinkedIn, WhatsApp, Discord)
- Twitter has its own format but falls back to OG tags
- Optimal title: 50-60 chars, description: 110-160 chars
- SVG source files allow easy future edits

**Follow-up Tasks**: None

---

## 2026-01-27

### Add Project Screenshots (MP-001)

**Task Reference**: TODO.md MP-001
**Plan Document**: None (plan removed after completion)

**Implementation**:
Added thumbnail images to all 7 project cards using a masonry-style CSS columns layout.

**Key Changes**:
- Created `images/projects/` directory with 7 WebP screenshots
- Added `.project-card__thumbnail` CSS component with hover zoom effect
- Converted projects grid from CSS Grid to CSS Columns (masonry layout)
- All images use lazy loading for performance
- Removed Frontend Mentor card (insufficient content to showcase)

**Screenshots Added**:
- rating-bot.webp (phone mockup)
- rule-indicators.webp
- lubrication.webp
- hx711-scale.webp
- dropshipping.webp
- media-viewer.webp
- svg-processor.webp

**Technical Decisions**:
- **Layout**: CSS Columns masonry (not CSS Grid) for flexible card heights
- **Image sizing**: Natural height (`height: auto`) instead of fixed 16:9 aspect ratio
- **Phone mockups**: Used for mobile app screenshots (Telegram bot)

**Acceptance Criteria Met**:
- [x] Screenshots captured for each project
- [x] Images optimized for web (WebP format)
- [x] Project cards updated with thumbnails
- [x] Lazy loading implemented
- [x] Responsive layout maintained

**Lessons Learned**:
- CSS Columns work better than Grid for cards with variable heights
- Phone mockup generators (Shots.so) are effective for mobile app screenshots
- Natural image sizing preserves content visibility better than forced aspect ratios

**Follow-up Tasks**: None

---

## 2026-01-26

### Format dropshipping-test Repository (HP-004)

**Task Reference**: TODO.md HP-004
**Plan Document**: None (repository formatting task)

**Implementation**:
Formatted dropshipping-test repository with comprehensive documentation and added project card to portfolio as "E-commerce Prototype".

**Key Changes**:
- Repository formatted with README.md, PROJECT.md, docs/ structure
- Full Next.js 14+ codebase with TypeScript
- Complete documentation (architecture, API, database schema)
- Code quality tools configured (Prettier, ESLint, Husky)
- Project card added to portfolio (Backend category)

**Acceptance Criteria Met**:
- [x] Repository has content and documentation
- [x] Decide if ready to showcase on portfolio (Yes - added)

**Project Details**:
- **Category**: Backend
- **Tech Stack**: Next.js 14, TypeScript, Prisma, PostgreSQL, Stripe, Tailwind CSS
- **Features**: Product management, Stripe payments, admin panel, supplier integrations
- **Live Demo**: https://dropshipping-test.vercel.app
- **Repository**: https://github.com/GoodAlex223/dropshipping-test

**Follow-up Tasks**: None

---

### Format media-viewer Repository (HP-003)

**Task Reference**: TODO.md HP-003
**Plan Document**: None (repository formatting task)

**Implementation**:
Formatted media-viewer repository with documentation structure and made it public. Added project card to portfolio.

**Key Changes**:
- Repository formatted with README, CLAUDE.md, PROJECT.md, docs structure
- Repository made public on GitHub
- Project card added to portfolio (Tools category)

**Acceptance Criteria Met**:
- [x] Repository formatted and documented
- [x] Repository made public
- [x] Project card added to portfolio

**Project Details**:
- **Category**: Tools
- **Tech Stack**: Electron, JavaScript, ML (online logistic regression)
- **Features**: Media browsing/rating, ML preference learning, visual similarity sorting (perceptual hashing + VP-Tree)

**Follow-up Tasks**: None

---

### Run Lighthouse Audit (HP-002)

**Task Reference**: TODO.md HP-002
**Plan Document**: [docs/archive/plans/2026-01-26_lighthouse-audit.md](../archive/plans/2026-01-26_lighthouse-audit.md)

**Implementation**:
Ran Lighthouse audit via Chrome DevTools on https://goodalex223.github.io (Mobile simulation).

**Results**:
- Performance: 100/100
- Accessibility: 100/100
- Best Practices: 100/100
- SEO: 100/100

**Core Web Vitals**:
- First Contentful Paint: 1.6s
- Largest Contentful Paint: 1.6s
- Total Blocking Time: 0ms
- Cumulative Layout Shift: 0
- Speed Index: 1.6s

**Acceptance Criteria Met**:
- [x] Lighthouse Performance score > 90 (Actual: 100)
- [x] Lighthouse Accessibility score > 90 (Actual: 100)
- [x] Fix any critical issues found (None found)
- [x] Document results

**Lessons Learned**:
- Minimal JavaScript (7 lines) results in zero blocking time
- Proper HTML structure achieves perfect accessibility
- CSS @import chain does not significantly impact performance for small sites

**Follow-up Tasks**: 2 improvements added to BACKLOG.md (self-host fonts, bundle CSS)

---

### Test All External Links (HP-001)

**Task Reference**: TODO.md HP-001
**Plan Document**: None (verification task)

**Implementation**:
Tested all 16 external links in portfolio for accessibility and correctness.

**Results**:
- GitHub repository links: 7/7 working
- Wokwi simulation links: 4/4 working
- Vercel demo link: 1/1 working
- Other external links: 4/4 working (LinkedIn, Frontend Mentor, Telegram, GitHub Pages)

**Acceptance Criteria Met**:
- [x] All GitHub repository links accessible
- [x] All Wokwi simulation links load correctly
- [x] All Vercel demo links work
- [x] No broken 404 links

**Lessons Learned**:
- LinkedIn returns 999 status to automated requests (bot protection) but link format is valid
- All project simulation links correctly point to matching Wokwi projects

**Follow-up Tasks**: None

---

### Add Favicon

**Task Reference**: ROADMAP.md v1.1
**Plan Document**: None (straightforward task)

**Implementation**:
Created adaptive favicon with full browser support, auto-switching colors based on user's theme preference.

**Key Changes**:
- Created adaptive SVG favicon (dark bg for light theme, light bg for dark theme)
- Generated favicon.ico, favicon-96x96.png, apple-touch-icon.png
- Added site.webmanifest + PWA icons
- Updated index.html with proper favicon link tags

**Lessons Learned**:
- SVG favicons with `prefers-color-scheme` media queries provide adaptive theming

**Follow-up Tasks**: None

---

## 2026-01-20

### Portfolio Rebuild

**Task Reference**: Initial project setup
**Plan Document**: None (major rebuild)

**Implementation**:
Complete rebuild of portfolio website from monolithic HTML to modern, modular architecture.

**Key Changes**:
- Created modular CSS architecture (variables, reset, utilities, components, main)
- Built responsive project cards with category badges
- Added 7 projects across 4 categories (Backend, IoT, Web, Tools)
- Implemented dark theme with accent colors
- Added accessibility features (skip link, focus states, reduced motion)
- Updated position from "Junior" to "Software Developer"

**Files Changed**:
- `index.html` - Complete rewrite
- `css/` - New directory with 5 CSS files
- `js/main.js` - New file
- `README.md` - Updated for portfolio
- `PROJECT.md` - Created
- `docs/` - Created documentation structure

**Removed**:
- Old monolithic `style.css`
- `imgs/` directory (using inline SVG now)
- `TODO.md` and `TODO/` (old files)
- `README-template.md` (Frontend Mentor template)

**Lessons Learned**:
- Modular CSS architecture improves maintainability
- BEM-like naming provides clear component boundaries

**Follow-up Tasks**: Theme toggle, project filtering (added to BACKLOG.md)

---

### IoT Projects Enhancement

**Task Reference**: Portfolio Rebuild sub-task
**Plan Document**: None

**Implementation**:
Added rule_indicators project and Wokwi simulation links.

**Key Changes**:
- Added Industrial Rule Indicators as featured IoT project
- Added Wokwi simulation links to all IoT projects
- Updated HX711 project to NANO version with Wokwi link

**Lessons Learned**:
- Wokwi simulation links add credibility to hardware projects

**Follow-up Tasks**: None

---

### Documentation Setup

**Task Reference**: Portfolio Rebuild sub-task
**Plan Document**: None

**Implementation**:
Created full documentation structure per CLAUDE.md requirements.

**Files Created**:
- `docs/README.md` - Documentation index
- `docs/ARCHITECTURE.md` - Technical architecture
- `docs/PROJECT_CONTEXT.md` - Decisions and patterns
- `docs/MANUAL_TESTING.md` - Testing scenarios
- `docs/planning/TODO.md` - Active tasks
- `docs/planning/DONE.md` - Completed tasks
- `docs/planning/BACKLOG.md` - Future ideas
- `docs/planning/ROADMAP.md` - Long-term vision

**Lessons Learned**:
- Comprehensive documentation structure aids project maintenance

**Follow-up Tasks**: None
