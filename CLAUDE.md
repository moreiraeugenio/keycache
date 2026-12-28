# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Node.js **24.15.0** is pinned via `.nvmrc` (and softly enforced by `engines.node` in `package.json`). Run `nvm use` (or `fnm use`) before the commands below if your shell isn't already on the right version.

```bash
npm install                # install dependencies
npm run dev                # launch dev server with HMR (electron-vite dev)
npm run build              # production build to out/ (electron-vite build)
npm run lint               # ESLint on src/
npm run format             # Prettier on src/
npm run test               # unit tests (Vitest)
npm run test:e2e           # E2E tests (Playwright + Electron) — builds app, then runs
npm run package            # build + package unpacked app to dist/
npm run package:dev        # like package, but as "Keycache Dev" with appId com.keycache.dev (side-by-side with prod install)
npm run dist               # build + create distributable installer to dist/
npm run site:assets        # copy demo.gif into site/assets (gitignored there)
npm run site:images        # re-render site/assets/og.png + icon.png from scripts/*-card.html
```

## Architecture

System tray desktop app for storing key-value notes in a local JSON file. TypeScript throughout, built with electron-vite. Lives in the menu bar (macOS) / notification area (Windows) / system tray (Linux). No native dependencies.

Follows Electron security best practices: `contextIsolation: true`, `nodeIntegration: false`, all data access via IPC in the main process.

```
src/
  main/
    index.ts          # App lifecycle, storage + settings init, tray/window/shortcut orchestration, settings IPC
    window.ts         # Frameless popup window: creation, positioning near tray, show/hide/toggle, blur + Escape auto-hide
    tray.ts           # System tray icon + context menu (Settings / About / Quit)
    shortcuts.ts      # Global shortcut registration (accelerator from settings)
    store.ts          # JSON file storage: in-memory notes with file persistence, NotesStore interface
    ipc.ts            # Notes IPC handlers (delegates to NotesStoreHolder.current — swappable)
    settings.ts       # AppSettings type, load/save (atomic .tmp+rename), moveDataFile (EXDEV-safe), defaults
  preload/
    index.ts          # contextBridge → window.api (notes, settings, dialog-open, hide, change subscriptions)
  renderer/
    index.html        # Single page with form / confirm / settings dialogs
    renderer.ts       # Orchestrator: list render, add/edit form, delete confirm, toast, search (debounced), value masking
    settings-dialog.ts  # Settings modal: theme, data file path browse, shortcut recorder, accelerator formatting
    shortcuts.ts      # In-window keyboard layer: ↑/↓ nav, Enter copy+hide, Escape, rebindable newNote / focusSearch
    styles.css        # Glassmorphism themes (dark + light via data-theme)
    env.d.ts          # Note / AppSettings / KeycacheApi type declarations
resources/
  trayIconTemplate.png      # macOS tray icon (22x22, template)
  trayIconTemplate@2x.png   # macOS retina (44x44)
  tray-icon.png             # Linux tray icon (256x256)
  tray-icon.ico             # Windows tray icon
tests/
  unit/                     # Vitest — 100% coverage enforced on src/main
    store.test.ts           # JSON storage CRUD + persistence tests
    ipc.test.ts             # IPC handler delegation tests (including NotesStoreHolder swap)
    index.test.ts           # App lifecycle + path resolution + settings IPC tests
    window.test.ts          # Window positioning + show/hide + blur + Escape tests
    tray.test.ts            # Tray icon path + context menu tests
    shortcuts.test.ts       # Global shortcut registration tests
    settings.test.ts        # loadSettings / saveSettings / moveDataFile tests
  e2e/
    app.test.ts             # Playwright — critical user flows
site/                       # keycache.app landing page — no framework, no build step
  index.html                # The single page
  styles.css                # Tokens mirrored from src/renderer/styles.css
  downloads.js              # Resolves latest-release asset URLs + OS detection
  vercel.json               # Static config: trailingSlash, cache + security headers
  assets/                   # og.png + icon.png committed; demo.gif copied in
scripts/
  prefetch-electron.mjs     # Fetch electron binary + repair macOS framework symlink (pretest:e2e)
  gen-site-images.mjs       # Renders the two cards below to site/assets/*.png
  og-card.html              # Source for site/assets/og.png (1200x630)
  icon-card.html            # Source for site/assets/icon.png (512x512)
.github/
  deploy/                   # Vercel CLI pinned away from the app's package.json
```

**Build output:** `out/` (electron-vite build) → `dist/` (electron-builder packaged app)

## Key Details

- **Storage:** Notes stored as JSON file (default `data.json`). All CRUD operates in-memory; file is written on every mutation. `createNotesStore(filePath)` returns a `NotesStore` interface. Handles missing/corrupted files gracefully (starts empty). The `NotesStoreHolder.current` reference in `ipc.ts` is swapped — not re-registered — when the user changes the data file path at runtime.
- **Settings:** Persisted next to the data file: `app.getAppPath()/settings.json` in dev, `app.getPath('userData')/settings.json` when packaged. `AppSettings` = `{ theme, dataFilePath, valuesHidden, shortcuts: { globalToggle, newNote, focusSearch } }`. Atomic write (`.tmp` + `rename`). `loadSettings` merges partial/corrupted files with defaults. `moveDataFile` prefers `rename`, falls back to `copyFileSync` + `unlinkSync` on cross-device errors (`EXDEV`).
- **Tray app pattern:** Window starts hidden (`show: false`), `skipTaskbar: true`. Clicking the tray icon or pressing the configured global shortcut toggles the popup. Window auto-hides on blur (unless DevTools are open) and on Escape (via `webContents.on('before-input-event')`) unless a `<dialog>` modal is open (coordinated via `window:dialog-open` IPC). Clicking away while a dialog is open hides the window; the dialog state is preserved and is visible again when the popup is re-opened.
- **Tray menu:** Right-click shows `Settings / — / About Keycache / Quit Keycache`. Settings shows the window and sends `settings:open` to the renderer. About calls `app.showAboutPanel()` on macOS, `dialog.showMessageBox()` elsewhere (panel configured via `app.setAboutPanelOptions`).
- **IPC channels:**
  - Main `ipcMain.handle`: `notes:getAll`, `notes:add`, `notes:update`, `notes:delete`, `settings:get`, `settings:save`, `settings:browse-data-file-path`.
  - Main `ipcMain.on`: `window:dialog-open`, `window:hide`.
  - Main → renderer `webContents.send`: `settings:theme-changed`, `settings:shortcuts-changed`, `settings:data-file-changed`, `settings:open`.
- **Keyboard UX:** Arrow ↑/↓ in the search input navigates the filtered list; Enter copies the selected value to clipboard and hides the window. Escape closes whichever dialog is open (confirm > form). Tab is swallowed outside dialogs (to keep focus on search). `newNote` / `focusSearch` bindings live-update on save via `updateKeyBindings`.
- **Theming:** Renderer sets `data-theme="light" | "dark"` on `<html>`. In `system` mode it resolves from `matchMedia('(prefers-color-scheme: dark)')` and listens for changes. Theme applied on startup and whenever main broadcasts `settings:theme-changed`.
- **Value masking:** Per-user "hide all values" toggle. Persisted in `settings.json` as `valuesHidden`. Masked values render as `••••••••` with a `.masked` class.
- **Paste sanitization:** Pasting multi-line text into the value textarea collapses `\r\n|\r|\n` runs to single spaces, preserving selection range.
- **Window positioning:** `getWindowPosition()` in `window.ts` handles macOS (below menu bar), Windows (above bottom taskbar or below top taskbar), Linux (bottom-right fallback), with screen edge clamping.
- **Platform handling:** macOS: `app.dock.hide()`, template icon for auto dark/light. Windows: `.ico` icon, `skipTaskbar: true`. Linux: `.png` icon.
- **Close intercept:** Window `close` event is intercepted with `preventDefault()` + `hide()`. Only `app.quit()` (from tray menu or `before-quit` flag) actually closes. `will-quit` unregisters shortcuts and closes the notes store.
- **Production paths:** Data and settings JSON files at `app.getPath('userData')` when packaged (data file overridable via `settings.dataFilePath` or `KEYCACHE_DATA_FILE_PATH`), `app.getAppPath()` (repo root) in dev. Tray icons at `process.resourcesPath` when packaged (via `extraResources` in `electron-builder.yml`).
- **Test isolation:** E2E tests set `KEYCACHE_DATA_FILE_PATH` env var to a temp file per test. Main process respects this override and it takes precedence over `settings.dataFilePath`.
- **Coverage:** 100% unit coverage enforced via thresholds in `vitest.config.ts` (scoped to `src/main`).
- **Git hooks (husky):** `.husky/pre-commit` runs `lint + unit + build` for fast feedback on every commit. There is no pre-push hook — E2E runs in CI instead (`e2e` job in `.github/workflows/ci.yml`), because Playwright + Electron is slow (~25–45s) and occasionally flakes, and a flake at pre-push blocks the developer while a flake in CI is one re-run and stays visible. That job is a `macos-latest` / `windows-latest` / `ubuntu-latest` matrix, so every shipped platform is exercised; Linux runs under `xvfb` (the other two have a real display) and installs Chromium's shared libraries first. `npm run test:e2e` is preceded by the `pretest:e2e` hook (`scripts/prefetch-electron.mjs`), which fetches Electron's lazily-downloaded binary once up front — two Playwright workers racing that download exec a half-written binary — and repairs the framework symlink that macOS extracts sometimes drop. The trade-off: a branch with failing E2E can be pushed, which costs a red check on the PR rather than a blocked push. `ci.yml` uses `paths` filters to skip PRs and pushes that only touch Markdown, `site/`, `assets/`, `deploy/`, or workflows other than `ci.yml` itself. Release PRs still run in full, because they change `package.json` and the lockfile. This only works while `main` has no required status checks: a skipped run would leave a required check pending forever.
- **Landing page:** `site/` is the source for [keycache.app](https://keycache.app) — plain HTML/CSS/JS, no framework and no build step, so the Vercel project root stays free of a `package.json`. `downloads.js` fetches `api.github.com/.../releases/latest` on load and rewrites the download hrefs, because the artifacts are version-stamped and GitHub's `/releases/latest/download/<asset>` shortcut only resolves fixed filenames; every link is authored pointing at the releases page so the page degrades cleanly. Responses are cached in `sessionStorage` for an hour. `site/assets/demo.gif` is copied from `assets/` by `npm run site:assets` and gitignored (no 2.7 MB duplicate in git); `og.png` and `icon.png` are committed and re-rendered from `scripts/og-card.html` / `scripts/icon-card.html` by `npm run site:images`. `robots.txt` allows all crawlers (AI ones named explicitly), `sitemap.xml` lists the single page, and `index.html` carries `SoftwareApplication` + `FAQPage` JSON-LD — data blocks, so `script-src` doesn't apply. The FAQ JSON-LD must stay in sync with the visible copy. See `site/README.md` for the Vercel setup.
- **Site deploy:** `.github/workflows/deploy-site.yml` deploys `site/` to Vercel on pushes to `main` that touch `site/`, `assets/demo.gif`, or the workflow's own inputs — the Vercel Git integration stays disconnected so nothing deploys twice. Needs `VERCEL_TOKEN` (secret) plus `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` (variables). The Vercel CLI is pinned in `deploy/package.json` with its own lockfile and Dependabot entry, keeping it out of both the app's dependencies and the Vercel project root. It sits at the repo root, not under `.github/`, because there Dependabot never managed to open a PR for it: every update failed at PR creation with "The request contains invalid or unauthorized changes". Before deploying, the job stacks an empty owner-authored `[skip ci]` commit and pushes it, because Vercel rejects deploys whose HEAD author isn't a team member and HEAD here is often a GitHub merge commit or a Dependabot commit; the paths filter keeps that empty commit from retriggering the workflow.
- **TypeScript 7 hold (temporary):** `.github/dependabot.yml` ignores `typescript` majors because `typescript-eslint` does not accept TypeScript 7 yet, so the bump fails at `npm ci`. `.github/workflows/typescript-7-watch.yml` tries to resolve the latest versions of both every Monday and opens an issue once it works. Remove the ignore rule, the workflow and this note together.
- **Release pipeline:** Two-step Release-PR flow driven by release-please (`release-please-config.json`, `.release-please-manifest.json`), split across two workflows along the action's own `skip-*` inputs. **Step one**, `.github/workflows/open-release-pr.yml`, is `workflow_dispatch` only and runs with `skip-github-release: true`: it opens or refreshes a `chore(main): release X.Y.Z` PR carrying the `package.json` bump and the `CHANGELOG.md` entry, and takes an optional `release-as` input to force a version. It is deliberately not on `push` — a standing, self-reopening release PR is noise at this size, and the dispatch is the explicit "start a release" signal `npm run release` used to be. The catch: commits landing after the PR opens are not picked up (version and changelog freeze at dispatch), so re-dispatch to refresh before merging. **Step two**, `.github/workflows/release.yml`, runs on every push to `main` with `skip-github-pull-request: true` and is a no-op unless the pushed commit is a merged release PR; this half cannot be manual, because release-please only recognises a merged release PR while looking at a push to `main`. **Merging the PR is the release decision** — there is no separate approval. The bump level comes from Conventional Commit prefixes since the last tag — `feat!`/`fix!`/`BREAKING CHANGE:` → major, `feat:` → minor, everything else → patch. On merge, one run does everything: `release-please` tags the merge commit and creates the GitHub Release as a **draft**, the three `build` jobs package unsigned artifacts on `macos-latest` / `windows-latest` / `ubuntu-latest` (`npm run dist` with `CSC_IDENTITY_AUTO_DISCOVERY=false`, checked out at the new tag rather than at `main`), `publish` attaches them with `gh release upload` and then flips the draft, and `homebrew-bump` opens a cask PR on the tap. The draft step exists so a release is never visible without its binaries — the tag lands minutes before the builds finish. Two config flags keep this working, and dropping either one breaks the release: `force-tag-creation: true`, because GitHub doesn't create a draft release's tag until it is published, so the `build` checkout would find no tag; and `include-component-in-tag: false`, because otherwise tags come out as `keycache-vX.Y.Z`, which neither the `v*` tag history nor `homebrew-bump`'s URLs match. Both were missing for 0.5.0, which never shipped, and its release commit was reverted. `changelog-sections` shows `build` commits under **Dependencies**, because every Dependabot npm bump is `build(deps-dev)`, including Electron, which ships inside the app but must be a dev dependency for electron-builder. Electron is excluded from the `dev-dependencies` group in `.github/dependabot.yml`, so each Electron update gets its own changelog line. The repo allows **rebase merging only** (merge commits and squash are disabled in the repo settings): a merge commit repeats the PR title, so release-please counted every `feat`/`fix` PR twice. No merge-commit message setting avoids that. Build and publish stay in one workflow deliberately: a tag pushed with `GITHUB_TOKEN` does **not** fire `on: push: tags`, so a handoff would need a PAT. The release PR is an ordinary PR, so `ci.yml` (lint, coverage, build, E2E on all three platforms) gates it before the merge — this replaces the guards the old local `scripts/release.mjs` performed. Node pinned via `.nvmrc`; `package.json` version is the source of truth, stamped into artifact filenames by electron-builder, and release-please keeps it and the tag in sync. Signing not configured.
