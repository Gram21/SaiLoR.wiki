
# Online Demo and Project Site

SaiLoR is a desktop app, but the project website at <https://gram21.github.io/SaiLoR/> (the URL the README
names) lets visitors try the real React UI in a browser. Two demo links exist: an **annotation demo**
(`demo/`) and a **schema editor demo** (`demo/?mode=schema`). The demo is a separate build of the same
renderer, not a second code base.

## The compile-time demo switch

- `npm run build:demo` runs `vite build --mode demo` and writes `dist-demo/` (`vite.config.ts`).
- The config defines `__DEMO__` as a build-time constant. `DEMO_MODE` in `src/demo/mode.ts` re-exports
  it, so the normal build folds it to `false` and drops every branch that reads it.
- `DEMO_SCHEMA_MODE` (`src/demo/schemaMode.ts`) is true only in the demo opened with `?mode=schema`.

Because the demo has no Tauri shell, the app's usual gate would show the "use the desktop app" notice.
`App.tsx` therefore lifts the gate with `!isTauri() && !DEMO_MODE`, shows a `DemoBanner` (with a back link
to the site), skips the update check, and opens the demo project at start.

## The demo adapter

`getPlatform()` (`src/platform/index.ts`) returns `createDemoAdapter()` when `DEMO_MODE` is set and the
shell is absent (see [Architecture](architecture)). The adapter in `src/platform/demoAdapter.ts`
holds one project in memory. Every method that would touch the disk, the network or git answers as if the
user cancelled, or refuses with `DEMO_NOT_SAVED` / `DEMO_NOT_AVAILABLE` (`src/demo/text.ts`). This
includes `writeBinaryFile`, so the graph PNG download refuses with `DEMO_NOT_SAVED`. Nothing
reaches local storage, so a reload starts over. In schema mode the save handle is a download, so saving
the schema hands the visitor a `project.json` file.

## Demo content

`src/demo/project.ts` builds the demo project text from the project file, the reviewer seat files
(`reviewer-*.json`) and the consolidated files (`consolidated.json`) under `src/demo/data/annotations/`, so
the demo also shows the consolidation seat. There are seven demo papers with bundled PDFs in
`samples/pdfs/`, shared with the sample projects; their licences are listed in `src/demo/PDF-LICENSES.md`.
The PDFs are not imported by the code. A small Vite plugin in the demo build emits every PDF in that folder
as a plain file, except the test fixtures (`paper-*`, `multipage*`, `A1-*`), so the normal build never
contains them, and the file names must match `DEMO_PDF_FILES` in `src/demo/project.ts`.

## Site and Pages deploy

- `site/` holds the static pages (`index.html`, `create-project.html`, the interactive architecture map
  `architecture.html`, images, assets) plus a `.nojekyll`. The pages use relative links and self-host their
  fonts (`assets/fonts/`) and scripts, so the site works under any subpath and loads nothing from another
  host.
- `scripts/ci/pages.sh` builds the demo, copies `site/` into `_site/`, copies `dist-demo/` to
  `_site/demo/`, and runs `scripts/check-site-links.js` on the result. It runs locally as `make ci-pages`;
  `npm run check:site` runs only the link check.
- `.github/workflows/pages.yml` runs that script and deploys `_site` with the GitHub Actions Pages
  actions. It triggers on pushes to `main` and on manual dispatch. A deployment in
  progress is never cancelled (`concurrency: pages`).
- The Pages source must be set to GitHub Actions once in the repository settings, and the
  `github-pages` environment must allow the deploying branch.

## Citation on the site

`site/index.html` has a "How to cite" section with the Zenodo concept DOI and a BibTeX block that has a
`VERSION` placeholder. A comment in the page says to use the version DOI of the release before release.
`CITATION.cff` in the repository root holds the same data for GitHub's "Cite this repository" button;
its `version` field reads `2.1.1` after the 2.1.1 bump, and its DOI is the same concept DOI, which always
resolves to the latest version.

## Tests and requirements

The behaviour is traced to `REQ-PLT-445` to `REQ-PLT-456` in `docs/requirements/platform.md`. Focused
tests: `src/demo/*.test.ts` (project, session, start, language, schema mode),
`src/platform/demoAdapter.test.ts` and `src/platform/demoSchemaAdapter.test.ts`.
