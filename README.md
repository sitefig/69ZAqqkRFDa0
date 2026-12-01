# Sitefig translations

UI translations for the Sitefig app (app.sitefig.net) in the 23 official EU languages other than English. English is the source and has no file here.

This repository is public on purpose, because GitHub Pages serves it to the browser. It holds UI labels only: button texts, headings, error messages, navigation. It holds no customer data, no keys or tokens, and no finding or audit wording. Do not add any of these.

The contract with the app is `docs/I18N.md` in the app repo (sections 2, 3, 4, 8, 9, 11, 16, 18, 19). This README does not repeat it.

## How the app loads it

The app's boot script reads `manifest.json` from the Pages site, picks the file names for the user's language, and fetches `dict/core.<lang>.<hash8>.json` and, on pages that show findings, `dict/findings.<lang>.<hash8>.json`. It checks the SHA-256 of each file against the manifest and stores it in `localStorage`. If anything fails, English is shown.

- File names carry the first 8 hex digits of the SHA-256 of the file, so a file never changes under its name. Only `manifest.json` changes.
- GitHub Pages sets its own short `Cache-Control` and it cannot be changed. That is why freshness comes from the manifest and not from headers.
- GitHub Pages sends `access-control-allow-origin: *`, which the app's cross-origin fetch needs. The app's CSP `connect-src` must list the Pages origin. The site moves to a custom domain (owner, 2026-12-01): it is set in Settings, Pages, not by a `CNAME` file, because this repo deploys with Actions. Order of the switch: app `docs/I18N.md` 8.2.
- Each deploy publishes only the files of the current build. An old file name disappears at the next deploy, so a browser holding a manifest from before it can get a 404 and falls back to its cached copy or English.

## Layout

```
src/<lang>/core.json        editable translations, bundle core
src/<lang>/findings.json    editable translations, bundle findings
source/                     snapshot of the app's source-strings.json and languages.json (do not edit)
status.json                 review status per language and bundle
glossary.md                 agreed terms
tools/                      check, build, sync-source (Node 22, no dependencies)
tests/                      node --test
dist/                       build output, not committed
```

An `src` file is a flat JSON object: the key is the English string exactly as in `source/source-strings.json`, the value is a string, or for a plural key an object with the plural categories of the language (`one`, `few`, `many`, `other`, and so on, exactly the set `Intl.PluralRules` gives for the language). UTF-8, sorted keys, 2-space indent. A key with no translation is left out. Empty strings, `<`, `>`, and leading or trailing spaces are not allowed. Named placeholders such as `{shown}` must match the English key. `{n}` may be left out of the `zero`, `one` and `two` forms only.

## Commands

```
node tools/check.mjs            validate; missing keys are warnings
node tools/check.mjs --strict   missing keys and missing languages fail too
node tools/build.mjs            check, then write dist/
node tools/sync-source.mjs      refresh source/ from ../app
node tools/missing.mjs [dir]    list every key some language lacks (writes <dir>/missing.json, default .work/)
node tools/merge-patch.mjs [dir]  merge <dir>/patch.<lang>.json into src/<lang>/ after checking it
node tools/review-sheet.mjs <lang> [out.csv]  review sheet (CSV) for a native reviewer; checklist in reviews/CHECKLIST.md
node --test tests/*.test.mjs
```

The check prints one row per language with translated/total keys per bundle, then the errors and warnings. It exits 1 on errors. Besides the I18N.md section 19 rules it warns when a value is longer than 3 times the English text (English strings under 8 characters are skipped).

## Add a language

The 24 languages are fixed by the app (`source/languages.json`). To fill one:

1. Create `src/<code>/core.json` and `src/<code>/findings.json` in the format above.
2. Run `node tools/check.mjs` and fix the errors.
3. Open a pull request. The language is `drafted` until a native reviewer signs it off.

A new language outside the 24 is a change in the app first, then `node tools/sync-source.mjs`.

## When the English source changes

Always: a change to text in the app is not finished until all 23 languages have it (owner, 2026-10-27; `app/CLAUDE.md`, "Translations").

1. In `../app`: `npm run build && npm run i18n:extract`.
2. Here: `node tools/sync-source.mjs`. Removed English strings show as orphans (errors): delete them from every `src/<lang>/*.json`. New ones show as missing keys.
3. `node tools/missing.mjs`, then write `.work/patch.<lang>.json` for every language: all missing keys, plural forms as the language needs them, placeholders unchanged, the glossary and `notes/<lang>.md` followed.
   Check product and UI terms with `python3 -I tools/reference/lookup.py <lang> "<term>"` (the licence-checked glossaries of `tools/reference/sources.json`).
4. `node tools/merge-patch.mjs`, then `node tools/check.mjs --strict` (CI runs the strict form, so a push with missing keys does not deploy) and `node --test tests/*.test.mjs`.
5. Push to `main`; Pages serves the new `manifest.json`. Then deploy the app.

Changed English wording keeps its key only if the meaning is the same; a changed sentence is a new key and the old one is an orphan.

## Check the wording against other software

`sh tools/reference/download.sh` fetches WordPress, Mozilla and MediaWiki translations into `.reference/` (git-ignored); `python3 -I tools/reference/build_index.py` indexes them (also the `.po` files below); `python3 -I tools/reference/compare.py` lists labels where ours differs from the reference for the identical English; `python3 -I tools/reference/lookup.py <lang> "<word>"` shows how those projects translate a term. A difference is not an error: judge it, and write corrections as a patch (`tools/merge-patch.mjs`). The 2026-10-27 review and what it changed is in `reviews/`. `sh tools/reference/download_po.sh` adds `.po` files from Django, Odoo, GitLab, GNOME and Drupal into `.reference/po/<project>/<lang>.po`. Do this for a language before a native reviewer is asked to sign it off.

The reference files are glossaries only (owner, 2026-12-01): look up a term, then write our own sentence; never copy reference strings into `src/` in bulk. Each source's licence was checked on 2026-12-01 and is recorded in `tools/reference/sources.json` (SPDX id, where it was read, languages); `build_index.py` indexes only sources marked `ok` there. A new source is added to that file with its licence before it is downloaded or indexed. Licences: Django BSD-3-Clause, GitLab `locale/` MIT, Odoo web LGPL-3.0, GTK LGPL-2.1-or-later, GNOME Shell, Drupal, WordPress and MediaWiki GPL-2.0-or-later, Mozilla MPL-2.0.

## Review status

Every bundle (`core`, `findings`) of every language starts as `drafted`: a machine draft that no native speaker has read. The status is kept per bundle (owner, 2026-12-01), because a language can be reviewed for `core` and still drafted for `findings`. A bundle becomes `reviewed` only when a native reviewer has read it, and then `status.json` names the person and the date:

```json
{ "de": { "bundles": { "core": { "status": "reviewed", "reviewed_by": "Name", "reviewed_on": "2026-11-03" }, "findings": { "status": "drafted" } } } }
```

A bundle that is not listed is `drafted`. The check fails on `reviewed` without both fields, on a bundle other than `core` or `findings`, and on the old per-language shape. The build copies the status into each bundle entry of `manifest.json` (app `docs/I18N.md` 3.2). The app does not show it in this round.

No language has a reviewer yet. There is no budget for paid reviewers (owner, 2026-12-01); the translation step uses the reference glossaries below, and a review comes from a translation service or a volunteer, named in the pull request. Irish (ga) and Maltese (mt) have the fewest references (Maltese: Drupal and MediaWiki only), so those two will stay `drafted` longest.

## CI and deploy

`.github/workflows/pages.yml` runs on every push to `main`: tests, `node tools/check.mjs`, `node tools/build.mjs`, then uploads `dist/` as the Pages artifact and deploys it with `actions/deploy-pages`. The actions are pinned by major tag (v4, v5, v3), not by commit SHA, because the SHAs could not be verified offline. Pin them by SHA before going live. In the repository settings, Pages must use "GitHub Actions" as the source.

## Licence

Licence to be set by the owner. Until then all rights are reserved.
