# Site name, headline and intro

**Created**: 2026-12-28
**Status**: Complete (live check follows the merge)
**Priority**: High
**Source**: owner's brief 1 of 2 (2026-12-27); the texts in it are approved word for word

## Goal

The site says "Oleksii Minakov, Python Developer · AI-assisted development with Claude Code", as the resume and the GitHub
profile do. The LinkedIn link is off the site until that profile is ready.

## Plan

1. `tests/seo/meta-tags.spec.js`: new expected values; see them fail.
2. `index.html`, `404.html`, `site.webmanifest`: the approved texts. LinkedIn out of the contact links and `sameAs`; the
   links after it keep 50 ms steps (150, 200, 250).
3. `og-image.svg`: new name and headline (36 → 32 px), no Backend / IoT / Web row, spacing closed up. Render
   `og-image.png` at 1200×630 with the site's own Inter font (the old PNG was rendered with a fallback font).
4. Docs: `README.md`, `PROJECT.md`, `CLAUDE.md`, `package.json`, `docs/ARCHITECTURE.md`, `docs/MANUAL_TESTING.md`,
   `docs/PROJECT_CONTEXT.md` (title decision); BACKLOG entry to bring LinkedIn back.
5. Build, lint, asset check, link check, Playwright, Lighthouse; repo-wide search for the old name and headline.
6. Owner checks the result; then PR, merge, and a look at the live site.

**Not in scope** (brief 2): project cards, filters, `data/projects.json` (except the two dead links, see the log), skills,
`knowsAbout`, resume download.

## Log

- SEO tests on Chromium against the old pages: 12 failed for the expected reason, 18 passed.
- `check-links` fails on two links that this change did not touch: `GoodAlex223/dropshipping-test` and
  `GoodAlex223/media-viewer` are private now, so visitors get a 404. The `deploy` job needs `check-links`, so nothing
  deploys until they are fixed.
- Owner's decision (2026-12-28): take the dropshipping source link off (its live demo stays) and point Media Viewer at the
  new public repo, `GoodAlex223/media-viewer-public`. This is the one change to `data/projects.json` in this task. The
  modal test for dropshipping was changed first and failed (2 links, 1 expected). `check-links` now passes, 17 of 17; the
  modal, SEO and basic filter tests pass on all three browsers.
- Build, lint, doc validators and asset check (29 of 29) pass. Lighthouse: 100 in all four categories, three runs.
- Full Playwright run: Chromium 203 passed; Firefox 201 passed, 2 skipped; WebKit 200 passed, 2 skipped, 1 failed. The
  failure is in the project modal under reduced motion (`scrollable-region-focusable`). Repeating that file on WebKit gave
  127 passed, 1 failed, on a different project. This change does not touch the modal, and the built CSS and JS are
  unchanged. CI retries a failed test twice.

## Future Improvements

- `site.webmanifest` `short_name` is still "AM Portfolio" (the old initials); not in the brief.
- The contact section still says "Open to opportunities and collaborations."; not in the brief.
- No script renders `og-image.png` from `og-image.svg`; it was done by hand with Playwright.
- WebKit, modal axe scan, reduced motion: fails now and then with `scrollable-region-focusable` (2 different projects on
  2026-12-28, at 2 workers). Not checked against the old version of the site.
