<!--
SPDX-FileCopyrightText: 2026 Gary Frattarola <garyf@parkviewlab.ai>
SPDX-License-Identifier: CC-BY-4.0
-->

# Electron tooling

ParkviewLab's Electron desktop apps are built on the Node stack ([`node-tooling.md`](node-tooling.md)) plus two extras: [electron-vite](https://electron-vite.org/) bundles the app and [electron-builder](https://www.electron.build/) packages it into per-OS installers. conception-space is the reference implementation. A desktop app whose core is Rust is built with Tauri instead; see [`tauri-tooling.md`](tauri-tooling.md).

Why the Linux rules (packaging, and windows under Wayland) are what they are, and how to check on a machine for the faults they prevent: [`electron-tooling-why.md`](electron-tooling-why.md) holds the evidence and the dated decisions.

A desktop app diverges from a Node service in a few deliberate ways:

| | Node service ([node-tooling.md](node-tooling.md)) | Electron app (this doc) |
|---|---|---|
| Language | TypeScript | TS or plain JS (the bundler handles either) |
| Runs as | `node dist/…` | a windowed app the user launches |

The stack decides those two. What the app publishes is decided by its targets ([`releases.md`](releases.md#what-a-release-publishes)): an app takes the installers target, whose `.dmg`, `.AppImage` + `.deb` and, where the app builds for Windows, `.exe` are attached to a GitHub Release, and takes an image or a package target as well only where it publishes those too. conception-space and pensa-grex publish installers alone; jonobones, a Node service, publishes an npm package and an image.

## The stack

- **electron-vite:** bundles `src/main`, `src/preload`, `src/renderer` → `out/` (`npm run build`); HMR dev server (`npm run dev`).
- **electron-builder:** packages `out/` (+ the Electron runtime) into installers, configured by `electron-builder.yml`. It layers *on top of* electron-vite; it doesn't replace it.
- **Renderer:** whatever the app needs (conception-space: Three.js + CodeMirror).
- **ESLint** flat config: `eslint.config.mjs` (`.mjs`, because an Electron app is usually not `"type": "module"`). TypeScript + Vitest are optional: adopt them as the app grows; conception-space is plain JS with a lint + build CI.
- **Version SoT** = `package.json` `version`, read at runtime (e.g. the About box: `import pkg from '../../package.json'` → `pkg.version`). Same rule as [`releases.md`](releases.md).

## Repo layout: the app lives at the repo root

`package.json` + `src/{main,preload,renderer}` + `electron.vite.config.js` + `electron-builder.yml` sit at the repo root, not in an `app/` subdirectory. That keeps `package.json` the root-level version source-of-truth, so `git bump` / `git release`, `version-guard.yml`, and `reuse` all work with no special-casing (an app-in-a-subdir would need a SoT-path shim). `src/main/index.js` reads `../../package.json` for its version.

## Packaging: `electron-builder.yml`

Copy [`templates/electron-builder.yml`](../templates/electron-builder.yml); set `appId` (`ai.parkviewlab.<repo>`), `productName`, and the `publish` owner/repo. Targets: macOS `dmg`, Linux `AppImage` + `deb`, and Windows `nsis` where the app builds for Windows (the first point below). Build locally with `npm run build:dist` (= `electron-vite build && electron-builder`).

- **The Windows installer is decided for each app, by who will use it.** No machine of the lab runs Windows and none is expected, so an app used only on the lab's machines builds no Windows installer (luxprax); an app likely to be useful to people beyond the lab keeps it (scrinotia). The decision is the owner's: put the question when the repo is set up, before its first release, and record the answer with its ground in the repo's `docs/decisions.md`. To build none, remove the `win` and `nsis` sections from `electron-builder.yml`, remove `windows-latest` and `dist/*.exe` from the `installers` job of `release.yml` and of `dev-release.yml`, and declare the difference as a slot of that job, with `workflow = "both"`, in `.github/workflows/.assembly.toml` ([`ci.md`](ci.md#releaseyml-on-v-tag-push)). The template and the parts keep the Windows leg, so `assemble-workflows --check` reports the omission as a declared slot, and a re-assembly writes the leg back and names the slot to be restored by hand. Decided 2026-12-05, after luxprax published a Windows installer that its requirements did not ask for; a decision to build none is due for another look when a Windows workstation joins the lab.
- **macOS signing + notarization.** When the five Apple secrets are set in the repo's `release` environment, the release workflow signs the macOS build with a Developer ID Application cert (`CSC_LINK` = the base64-encoded `.p12`; `CSC_KEY_PASSWORD` = its export password) and notarizes it via an App Store Connect API key (`APPLE_API_KEY_B64` = the base64-encoded `.p8`, which the workflow decodes to a file and points `APPLE_API_KEY` at; plus `APPLE_API_KEY_ID` and `APPLE_API_ISSUER`). `electron-builder.yml` sets `mac.hardenedRuntime: true`, and notarization activates from those env vars (no `mac.notarize: true` needed). The signing env is scoped to the macOS runner (`runner.os == 'macOS'`) so the creds never reach the Windows job; Windows and Linux stay unsigned (where the app builds for Windows, SmartScreen warns on first launch; document the bypass in its README). Keep the five secrets in the `release` environment ([`ci.md`](ci.md#environments-and-secrets), which also says when the organisation's copies go); absent them the macOS build is not signed. electron-builder itself must be 26.16.1 or newer, or signing fails on the current runner image; see [macOS signing needs electron-builder 26.16.1 or newer](#macos-signing-needs-electron-builder-26161-or-newer).
- **App icon:** drop a 1024×1024 `build/icon.png`; electron-builder derives the `.icns` / `.ico` from it. For Linux, also commit `build/icons/<n>x<n>.png` for 16, 24, 32, 48, 64, 128, 256 and 512 (`sips -z <n> <n> build/icon.png --out build/icons/<n>x<n>.png`), which electron-builder installs as they are, and cover `build/icons/**` in `REUSE.toml` with the icon. From the PNG alone it installs one icon under `hicolor/1024x1024`, a size the hicolor theme does not list, so GNOME shows its generic icon in the Dock and the app switcher. With none, the default Electron icon ships.
- **Window name on Linux:** set `"desktopName": "<repo>.desktop"` in `package.json` and keep the template's `linux.syncDesktopName: true`. On Wayland the window's app_id comes from `desktopName`; it must equal the desktop entry's id, or GNOME cannot match a running window to the entry, and Alt-Tab shows the generic icon.
- **macOS arch:** `macos-latest` is arm64, so the `.dmg` is Apple-Silicon-only; add an x64 / universal build when Intel coverage is needed.
- **Auto-update:** deferred. electron-builder already emits `latest*.yml` (the electron-updater foundation); wire `electron-updater` when wanted.

## CI & release

- **CI:** [`test-electron.yml`](../templates/.github/workflows/test-electron.yml): `npm ci` · `npm run lint` · `npm run build` (the electron-vite build is the smoke test). Add `typecheck` / `test` steps if the app adopts TS / Vitest. `reuse.yml` + `version-guard.yml` apply unchanged.
- **Release:** `release.yml`, assembled with the `installers` part (see [`ci.md`](ci.md#releaseyml-on-v-tag-push)): on a `v*` tag, the gate (tag == `package.json` version, reachable from `main`, strictly greater than the previous tag), then the `installers` job, a build matrix of macOS, Linux and, where the app builds for it, Windows (electron-vite + electron-builder), then the `release` job, which creates the GitHub Release from the tag's section of `CHANGELOG.md` with the installers attached. An app that publishes no image has no `docker` job, having no image target.
- **Dev build:** `dev-release.yml`, assembled with the dev `installers` part: `workflow_dispatch` from `develop` with the `kind` input → the same matrix → unsigned installers as 7-day workflow artifacts. It creates no `v*` tag and no Release (so the real release gate is untouched), and it publishes to no registry: the installers target's dev counterpart is a build to test in the lab. The dev gate computes `X.Y.Z-devN` from the newest release tag, the kind and the run, and the installers job writes it into `package.json` in its own workspace before building, so the installers are stamped as a dev build, `develop` gains no commit, and no build can be stamped identically to a real release ([`releases.md`](releases.md#development-versioning)).
- The changelog is the same as everywhere else: written on `develop` before the release with dev-tools' shared `generate-changelog`, and nothing is copied into the repo (see [`commits-and-changelogs.md`](commits-and-changelogs.md)).

### macOS signing needs electron-builder 26.16.1 or newer

- **Symptom:** the macOS leg of the release fails in `Package installers` with `⨯ /usr/bin/security process failed 1` on a `security set-key-partition-list -S apple-tool:,apple: -s -k *** …` call, and `security: SecKeychainUnlock: The user name or passphrase you entered is not correct`. The message points at the certificate password; the certificate is not the problem.
- **Cause:** electron-builder creates a throwaway keychain with its own random password and imports the `.p12` into it, but up to and including 26.16.0 it passed the *certificate* password to `security set-key-partition-list -k`, where `security` wants the *keychain's* password. Older runner images tolerated the mismatch, because the unlock short-circuited on a keychain that was already unlocked; `macos-latest` then moved within the macOS 26 line (kernel 25.4.0 in July, 25.6.0 in September), the unlock is now checked, and the call fails.
- **Fix:** use electron-builder 26.16.1 (published 2026-09-07) or newer; 26.16.1 is the first release that passes the keychain password. pensa-grex v3.5.1 failed twice, then signed and notarized on the first attempt on 26.16.1, with the same repo, secrets and certificate.
- **Ruling out the certificate:** the diagnosis is worth copying. The signing secrets had been untouched since 20 July, a week before a release that signed and notarized with them; electron-builder, Node and the runner family were identical across the two failures and that success; only the runner image version differed. A signing pipeline that worked months ago is not evidence that it works now: a hosted image moves within its major line and can change behaviour the build depends on.

## License notices + in-app viewer

A packaged Electron app bundles third-party code (Electron → Chromium/Node, plus the npm dependency tree) whose MIT/BSD/ISC notices must travel with the binary. Ship a small, generated `legal/` bundle and surface it in-app. [conception-space](https://github.com/ParkviewLab/conception-space) is the reference implementation (`scripts/prepare-legal.mjs`, `src/main/index.js`).

- **`scripts/prepare-legal.mjs`** (committed) recreates a gitignored `legal/` and copies the project `LICENSE` + `LICENSING.md` + `LICENSES/` and Electron's own `LICENSES.chromium.html` from `node_modules/electron/dist/`. electron-builder deletes `LICENSES.chromium.html` from the macOS `.app` (it only survives next to the binary on Win/Linux), so shipping our own copy gives one stable path on all three OSes.
- **Extract Electron's prebuilt before `npm run legal` (Electron 43).** Electron 43 ships no npm install script, so `npm ci` does not unpack its prebuilt `dist/`. `npm run legal` reads the Chromium notices straight from `dist/` on disk (the legal step only reads files; it never runs Electron), so an unextracted `dist/` leaves the notices absent and the step fails. Run `node node_modules/electron/install.js` right after `npm ci`, before `npm run legal`, so `dist/` and its `LICENSES.chromium.html` exist. `install.js`'s `isInstalled()` returns false whenever `dist/version` or `path.txt` is missing (exactly the post-`npm ci` state on 43), so it downloads and extracts; it short-circuits only when that marker is already present, so it cannot repair a *partial* extraction (a different, older failure mode; see the note below). `prepare-legal.mjs` then asserts both Electron notice files are present and `LICENSES.chromium.html` is non-trivial, so a missed extraction fails the build loudly instead of silently shipping empty notices. The `installers` part and its dev counterpart both run the `install.js` step.
- An older repo may carry `"overrides": { "yauzl": "^3.3.1" }` in `package.json`, the fix for a partial extraction on Electron 34 and earlier; on Electron 43 it is inert and can be removed.
- devDeps `generate-license-file` → `legal/THIRD-PARTY-NOTICES.txt` (full texts) and `license-checker-rseidelsohn` → `legal/oss-licenses.json` (the structured list the viewer renders; a small cleanup script drops the app itself and strips absolute build paths).
- npm scripts `legal:prepare` / `legal:notices` / `legal:list`, a combined `legal`, and `build:dist` runs `npm run legal` before electron-builder. Add `legal/` to `.gitignore`.
- **`electron-builder.yml`** `extraResources` copies `legal/` to `process.resourcesPath/legal`.
- **CI** runs `node node_modules/electron/install.js` then `npm run legal` after `npm ci`, before packaging (the `installers` part and its dev counterpart).
- **In-app:** a `Help → Open Source Licenses` window reads the bundled files (styled to match the app's own UI), plus a `Source code → GitHub` link in About. Make the Help menu cross-platform: without it Windows/Linux have no About/licenses entry at all.

All `legal/` files are generated build artifacts (gitignored); only the scripts are committed, covered by the `scripts/**` REUSE bucket. (An all-permissive dependency set needs no SBOM or CI license-gate; add those only if a copyleft/unknown dep ever ships.)

## Windows under Wayland

Under Wayland (Ubuntu's default session) an app is told neither where the pointer is on the screen nor where its own windows are, and it may not place a window; the system places it. So:

- **A drag between windows decides by the surface that takes the drop, never by positions.** Use the system's drag and drop: each window's drop targets (a tab bar, a page) accept the drag and report which item arrived; a drag that no surface of the app took is a tear-out. The drag carries only a data type of the app's own (`application/x-<repo>-…`), never text, a file or a link, so that no other app can take it.
- **Wait after the drag's end before treating it as taken by no surface,** longer than the slowest Escape release seen (95 ms, below); Koinographa waits 250 ms. A drop may be reported to the main process just after the source's `dragend`, so the main process keeps each drag open until the wait is over; a drop taken before or during it stays taken.
- **Escape gives a drag up, and only the key says so.** Chromium reports a drag given up with Escape exactly as one let go outside every window, so the app watches for the key: `webContents.on('before-input-event')` on every `webContents` from which a drag can start and on which a drop can land, without `preventDefault`, so that Escape keeps its other uses. An Escape key event (`input.key === 'Escape'`) whilst a drag is open or in its wait gives up the latest drag not yet taken, which then leaves the item where it was. Under GNOME only the key's release arrives, 64 to 95 ms after `dragend`; an Escape held past the wait would still count as a tear-out (not tried). The worked example is Koinographa's ["Escape, 2026-12-09"](https://github.com/ParkviewLab/koinographa/blob/develop/docs/tabs-under-wayland.md#escape-2026-12-09).
- **A new window opens where the system puts it.** An app cannot open a torn-out window at the pointer or move a window by dragging; Electron exposes no use of Wayland's window-drag protocol, `xdg-toplevel-drag` ([electron/electron#54650](https://github.com/electron/electron/issues/54650)).
- **Detect Wayland** as a Linux session whose `XDG_SESSION_TYPE` is `wayland` or which has a `WAYLAND_DISPLAY`, unless the app was started with `--ozone-platform=x11` or `--ozone-platform-hint=x11`; keep any position-based behaviour for macOS and X11.
- **A platform limit is checked against the record of the trial it rests on** before a document or a decision states it.

## Dev versions are semver

Between releases `develop` carries a pre-release version (see [`releases.md`](releases.md#development-versioning)). For a Node/Electron repo it must be semver, `X.Y.Z-devN` (e.g. `0.9.1-dev0`), not the Python PEP-440 `X.Y.Z.devN`, which `npm version` rejects. A dev build stamped with a plain release version would be indistinguishable from the real release in the filename and About box, which is what the `-devN` prevents: the dev gate computes it and each build job writes it in its workspace, and `develop` itself carries the `X.Y.(Z+1)-dev0` placeholder that `git back-merge` commits inside the back-merge pull request at each release. In a repo that has not switched to merge commits, `git dev-release --open` opens that cycle at the end of the release instead ([`releases.md`](releases.md#until-a-repository-has-switched)). After the switch, `git dev-release --open --direct` opens it after the exception's direct back-merge, where `git back-merge` refuses ([`releases.md`](releases.md#the-releases-last-step-the-back-merge-pull-request)).

## Everyday commands

```bash
npm ci                 # install deps into this worktree's node_modules
npm run dev            # electron-vite dev server (HMR)
npm run lint           # eslint .  (CI runs this)
npm run build          # electron-vite build -> out/  (CI smoke test)
npm run build:dist     # build + package installers locally (-> dist/)
```

Version/release commands (`git bump`, `git release`) are in [`releases.md`](releases.md).
