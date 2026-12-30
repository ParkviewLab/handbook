<!--
SPDX-FileCopyrightText: 2026 Gary Frattarola <garyf@parkviewlab.ai>
SPDX-License-Identifier: CC-BY-4.0
-->

# New-repo checklist

The master sequence for bootstrapping a new ParkviewLab repo into every convention. Each step links to the doc with the detail.

> **If it's a website** (static site on GitHub Pages, e.g. parkviewlab.ai), follow the lighter path in [`website.md`](website.md): contained worktrees named `live`/`staging` (default branch `live`); merge-commit-only settings and branch protection as [`website.md`](website.md#ci) gives them; Pages via Actions; REUSE with `LicenseRef-AllRightsReserved` + the bundled font's license; `reuse-website.yml` + `pages-deploy.yml`; the page footers (copyright + "updated on" date) + a stamp step + a local preview script. Skip §2 (language scaffold), §3 (targets and packaging), and §8 (first release) entirely: a website has no version, tags, or PyPI/Docker publish; "publishing" is a pull request into `live`. §1, §5 (licensing), §6 (docs), and §7 (AI pointers) still apply, adapted as `website.md` describes.

## 1. Name & create

- [ ] Pick a name in the house style: mineral/pigment + gerund (or `-mcp`). See [`repo-layout.md`](repo-layout.md#repo-naming).
- [ ] Create the GitHub repo under `ParkviewLab/`.
- [ ] Set up the local contained, repo-prefixed worktree layout (`<repo>.git` + `<repo>-main` + `<repo>-develop`). See [`repo-layout.md`](repo-layout.md#creating-the-layout).
- [ ] Before the repo is made public, search its files, history and pull requests for the lab's machine names, hardware and network addresses; reword the files, and show the owner what the history holds. See [`ai-collaboration.md`](ai-collaboration.md#workflow-rules).
- [ ] Make `develop` the GitHub default branch (PRs target integration).
- [ ] Configure merge-commit-only merge settings (merge commits on; squash + rebase off; `merge_commit_title=PR_TITLE` and `merge_commit_message=PR_BODY`; auto-delete branches). See [`ci.md`](ci.md#repo-merge-settings).

## 2. Language scaffold

> **If it's a Node repo**, use the Node stack instead of the Python one below: `package.json` from [`templates/package.json.template`](../templates/package.json.template), TypeScript + ESLint + Vitest, version read at runtime via `src/version.ts`; see [`node-tooling.md`](node-tooling.md). §3 to §8 still apply, and §3 decides what the repo publishes.

> **If it's an Electron desktop app**, use the Electron stack: the app at the repo root (`package.json` + `src/{main,preload,renderer}` + `electron.vite.config.js` + `electron-builder.yml`), electron-vite + electron-builder, plain JS or TS; see [`electron-tooling.md`](electron-tooling.md). An app that ships OS installers takes the installers target in §3 and §4.

> **If it's a Tauri desktop app** (a Rust core), use the Tauri stack: a Cargo workspace with the app in `crates/<repo>-app`, plain HTML in `ui/` with no Node, `VERSION.txt` as the version source; see [`tauri-tooling.md`](tauri-tooling.md). An app that ships OS installers takes the installers target in §3 and §4.

- [ ] `pyproject.toml` from [`templates/pyproject.toml.template`](../templates/pyproject.toml.template): name, description, deps; src-layout; ruff/ty/pytest config; `.python-version` = `3.13`. See [`python-tooling.md`](python-tooling.md).
- [ ] If it's an MCP server: the `src/<pkg>/` skeleton (`config.py`, `__main__.py`, `server.py`, `tools.py`, `schema.py`) with `/health` + `/admin/version` and `--transport`. See [`mcp-server-conventions.md`](mcp-server-conventions.md).
- [ ] Version read from package metadata at runtime, no literal. See [`releases.md`](releases.md).
- [ ] `tests/` + `conftest.py` (session-scoped client if MCP); pytest markers. See [`testing.md`](testing.md).

## 3. Targets and packaging

- [ ] Decide what the product publishes: one or several of the five targets in [`releases.md`](releases.md#what-a-release-publishes) (an image on GHCR, a package on PyPI, a package on npm, installers, documents). The workflows in §4 and the publishers in §5 follow from this.
- [ ] Each target's packaging: `Dockerfile` (uv base, `/data` volume, `CMD python -m <pkg>`) and `docker-compose.yml` (CHANGE-ME env, named volume) for the image, see [`packaging-and-deployment.md`](packaging-and-deployment.md); the `pyproject.toml` build for PyPI, see [`python-tooling.md`](python-tooling.md); `package.json`'s `files` and `bin` for npm, see [`node-tooling.md`](node-tooling.md); `electron-builder.yml` for installers, see [`electron-tooling.md`](electron-tooling.md), or `scripts/build-app` for a Tauri app's, see [`tauri-tooling.md`](tauri-tooling.md).
- [ ] For an Electron app's installers: ask the owner whether a Windows installer is built, and record the answer with its ground in `docs/decisions.md`. An app used only on the lab's machines builds none. See [`electron-tooling.md`](electron-tooling.md#packaging-electron-builderyml).
- [ ] README in the house shape, with the run section for the repo's targets and the Configuration env-var table. See [`documentation.md`](documentation.md).

## 4. Changelog & CI

- [ ] Nothing to copy for the changelog: each release's section is written on its release branch, with dev-tools' `generate-changelog`, so a repo's first release carries a `CHANGELOG.md`. A documents repo keeps none. See [`commits-and-changelogs.md`](commits-and-changelogs.md).
- [ ] Workflows from [`templates/.github/workflows/`](../templates/.github/workflows/): `reuse.yml` + `version-guard.yml` (every repo); the test workflow of the repo's stack (`test.yml`, or `test-node.yml` / `test-electron.yml`; a Tauri app writes its own `test.yml`, with no template); `license-check.yml` where the repo's license requires it; `tag-on-merge.yml` (every releasing repo); `release.yml`, assembled from the parts of the repo's targets, with `site.yml` where the web site lists its releases, and optionally `dev-release.yml`, assembled from their dev parts. A documents repo has no dev workflow and no changelog, and it adds `.github/release.yml` from [`templates/.github/release.yml`](../templates/.github/release.yml), which keeps the release and back-merge pull requests out of its generated notes; it has a test workflow only where it ships code, as dev-tools does for its scripts. Pin actions exactly; GHCR tags include `latest`. See [`ci.md`](ci.md#releaseyml-on-v-tag-push).
- [ ] **Branch protection on `develop`:** mark the workflow checks as required status checks, strict (so the merge button waits for green, on a branch up to date with `develop`). Nothing in the release flow needs a way round them (a release reaches `main` by a pull request, and the back-merge arrives by one), so bind administrators (`enforce_admins`) too, at once. See [`ci.md`](ci.md#required-checks-before-merge).
- [ ] **Branch protection on `main`:** block force pushes and deletions, nothing else. See [`ci.md`](ci.md#repo-merge-settings). Who may change `main`, the reviewer's mark and who may make a tag are the organisation's rulesets, and the repo is added to the two on `main`; a repo owned by a personal account carries them as its own ([`ci.md`](ci.md#who-may-change-what)).
- [ ] The Apps `parkviewlab-release` and `parkviewlab-reviewer` are installed on the repo (`parkviewlab-release` on `parkviewlab.ai` too, where the release has the `site` job), and the owner sets the environments, once ([`ci.md`](ci.md#environments-and-secrets)): `release` limited to the branch `main` and tags `v*`, holding the release App's key and client id and, where the product is signed, the signing secrets; `pypi` and `npm` limited to tags `v*`; `testpypi` limited to `develop`.
- [ ] Configure one trusted publisher per registry target: PyPI (workflow `release.yml`, environment `pypi`) and, where the repo has dev builds, TestPyPI (`dev-release.yml`, `testpypi`); npm (`release.yml`, environment `npm`). The image, installers and documents targets need none.

## 5. Licensing

- [ ] Choose the repo's license (per-repo decision).
- [ ] `LICENSE` (root, for GitHub detection), `LICENSING.md` ([template](../templates/LICENSING.md.template)), `LICENSES/` texts, `REUSE.toml` ([template](../templates/REUSE.toml.template)) with the per-bucket split. Per-file SPDX headers on source. See [`licensing.md`](licensing.md).
- [ ] `reuse lint` green: `uvx --from "reuse[charset-normalizer]" reuse lint`.

## 6. Docs

- [ ] _(optional)_ `docs/northstar.md` from [`templates/northstar.md`](../templates/northstar.md) (complementary intents → axioms → "what it is not"): the author's choice. See [`documentation.md`](documentation.md).
- [ ] Optionally an AI-authored `docs/northstar.html` per [`md-to-html.md`](md-to-html.md).
- [ ] `docs/in-flight_ideas.md` started.
- [ ] `docs/CONTRIBUTING.md` from [`templates/CONTRIBUTING.md`](../templates/CONTRIBUTING.md).
- [ ] _(optional, public repos)_ Publish `docs/` as a site at `parkviewlab.github.io/<repo>/`: `pages-docs.yml` (it checks out `dev-tools` and runs its `build-pages-site`; no script of the repo's own), an optional `site/intro.html` and, for styling of the repo's own, `site/shell.html`, Pages source = Actions, and the `github-pages` environment admitting the branch `main` and tags `v*` (Settings, Environments, deployment branches and tags), and nothing else; after the release that first publishes the site, the README's `Documentation:` line in its own pull request. Record the new `site/**` tree's licensing in `REUSE.toml` (the `reuse` check fails otherwise), and author `docs/northstar.html`; without it the index opens with a Markdown link the browser shows as source text. See [`docs-site.md`](docs-site.md).
- [ ] Visible copyright footer on published/standalone docs (HTML footers, root README, northstar): bottom of file, consistent with the SPDX header. See [`documentation.md`](documentation.md#copyright-footers).

## 7. AI pointers

- [ ] Run `scripts/sync-agent-files.sh` (from the handbook) to write `AGENTS.md` + `CLAUDE.md`. See [`ai-collaboration.md`](ai-collaboration.md).

## 8. First release

- [ ] Run the preflight on `develop` and correct there, by ordinary pull requests, what it finds ([`releases.md`](releases.md#cutting-a-release)).
- [ ] Confirm the version the file already names (no `git bump` at a first release; the templates start at `0.1.0`), and cut `release-vX.Y.Z` from `develop`.
- [ ] On the release branch, except in a documents repo, prepare `CHANGELOG.md` with the first release's section; open the pull request into `main`.
- [ ] The reviewer marks it and the owner merges it; `tag-on-merge.yml` makes the tag.
- [ ] `gh run watch` until the whole release workflow, including the job that creates the Release, is green.
- [ ] `git back-merge`: it opens the back-merge PR from `back-merge-<tag>`, waits for `develop`'s required checks and merges it, then fast-forwards the `develop` worktree and lists the open working branches to bring up to date. See [`releases.md`](releases.md#the-releases-last-step-the-back-merge-pull-request).
