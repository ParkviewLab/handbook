<!--
SPDX-FileCopyrightText: 2026 Gary Frattarola <garyf@parkviewlab.ai>
SPDX-License-Identifier: CC-BY-4.0
-->

# ParkviewLab handbook

The engineering handbook for the [ParkviewLab](https://github.com/ParkviewLab) GitHub org: the conventions, procedures, and methods we use when building software here. It is written for human and AI developers alike.

> **Use the released conventions on [`main`](https://github.com/ParkviewLab/handbook/tree/main)** (or a [`vX.Y.Z`](https://github.com/ParkviewLab/handbook/tags) tag). This default view is `develop`: the integration branch, which may be ahead of the last release. Current version: [`VERSION.txt`](VERSION.txt).

Start with [`docs/northstar.md`](docs/northstar.md) (or the designed [`docs/northstar.html`](docs/northstar.html)): *why* we build the way we do. Everything else is downstream of it.

## The docs

| Doc | What it covers |
|---|---|
| [northstar.md](docs/northstar.md) · [.html](docs/northstar.html) | Methodology intents + axioms |
| [repo-layout.md](docs/repo-layout.md) | Contained, repo-prefixed worktree layout, required contents, repo naming |
| [branching.md](docs/branching.md) | Two-trunk model, branch prefixes, ephemeral worktrees, merge flow |
| [branching-why.md](docs/branching-why.md) | Why the branching and merge model is what it is: the measurement, the alternatives set aside, and the dated rulings |
| [commits-and-changelogs.md](docs/commits-and-changelogs.md) | Conventional Commits, dev-tools' `generate-changelog` and the list it builds from merged pull requests, the LLM-Highlights changelog |
| [commits-and-changelogs-why.md](docs/commits-and-changelogs-why.md) | Why the changelog is generated as it is: the measurement, the alternatives set aside, and the dated rulings |
| [releases.md](docs/releases.md) | The release pull request and the reviewer, what a release publishes, version single-source-of-truth, the gate, the back-merge |
| [releases-why.md](docs/releases-why.md) | Why a release carries the jobs it does: the ruling, the alternatives set aside, and the dated decisions |
| [python-tooling.md](docs/python-tooling.md) | uv + ruff + ty + hatchling, the `pyproject.toml` shape |
| [node-tooling.md](docs/node-tooling.md) | npm + TypeScript + ESLint + Vitest, the `package.json` shape |
| [electron-tooling.md](docs/electron-tooling.md) | electron-vite + electron-builder, cross-platform desktop installers |
| [electron-tooling-why.md](docs/electron-tooling-why.md) | Why the Linux rules (packaging, and windows under Wayland) are what they are: the evidence, how to check on a machine, and the dated decisions |
| [tauri-tooling.md](docs/tauri-tooling.md) | Tauri 2 desktop apps with a Rust core, plain HTML, and an optional bundled Python helper |
| [mcp-server-conventions.md](docs/mcp-server-conventions.md) | The shared Python MCP server architecture |
| [docs-site.md](docs/docs-site.md) | Publishing a repo's own `docs/` as a GitHub Pages site from `main` |
| [website.md](docs/website.md) | Website repos: `live`/`staging`, Pages-via-Actions deploy, custom-domain HTTPS, page footers (the lighter profile) |
| [testing.md](docs/testing.md) | pytest markers/tiers, conftest patterns, visual verification |
| [packaging-and-deployment.md](docs/packaging-and-deployment.md) | Dockerfile, compose, the README's run section for each set of targets |
| [licensing.md](docs/licensing.md) | REUSE/SPDX, per-bucket licensing, `LICENSING.md` |
| [documentation.md](docs/documentation.md) | `docs/` convention, northstar structure, README shape, dual-track HTML |
| [md-to-html.md](docs/md-to-html.md) | How to author (not convert) designed HTML from Markdown |
| [brand.md](docs/brand.md) | Palette, fonts, logos, voice |
| [ci.md](docs/ci.md) | The workflows, the release parts and how a release is assembled from them, who may change what, environments and secrets, action pinning, `dev-tools` |
| [ai-collaboration.md](docs/ai-collaboration.md) | The behavioural contract for AI devs |
| [ai-collaboration-why.md](docs/ai-collaboration-why.md) | Why a rule of the contract is as it is: the case that prompted it and the dated rulings |
| [agents-and-dispatch.md](docs/agents-and-dispatch.md) | The agent definitions (thirteen, each with its model and effort), the dispatch rule (models and effort by the level of the work, planning, verification), user-level installation |
| [agents-and-dispatch-why.md](docs/agents-and-dispatch-why.md) | Why the set is as it is: the evidence, the alternatives set aside, and the dated rulings |
| [parallel-work.md](docs/parallel-work.md) | The four structures of dispatched work, chosen by its shape: a subagent, a workflow, one background session per repo, an agent team; the dispatch lifecycle |
| [new-repo-checklist.md](docs/new-repo-checklist.md) | The master bootstrap checklist |

## Templates & tooling

- **[`templates/`](templates/)**: copy-paste sources kept identical across repos: `pyproject.toml.template`/`package.json.template`, `electron-builder.yml`, `CONTRIBUTING.md`, the `.github/workflows/` (with the `release/` and `dev-release/` parts each repo's workflows are assembled from), the `LICENSING.md`/`REUSE.toml` templates, the `AGENTS.md`/`CLAUDE.md` pointer templates, the [`md-to-html/`](templates/md-to-html/) default HTML scaffold, the [`agents/`](templates/agents/) agent definitions, and the [`skills/`](templates/skills/) `dispatch`, `tangent` and `write-plan` skills.
- **[`brand/`](brand/)**: canonical logos (all rights reserved) + the Michroma font (`OFL-1.1`); see [licensing.md](docs/licensing.md).
- **[`scripts/sync-agent-files.sh`](scripts/sync-agent-files.sh)**: writes the `AGENTS.md` + `CLAUDE.md` pointer files into every repo from the templates:

  ```bash
  scripts/sync-agent-files.sh --dry-run   # preview
  scripts/sync-agent-files.sh             # apply across the org
  ```
- **[`scripts/install-agents.sh`](scripts/install-agents.sh)**: links `templates/agents/*.md` and `templates/skills/<name>/` into `~/.claude/agents/` and `~/.claude/skills/`, from the released handbook by default:

  ```bash
  scripts/install-agents.sh --dry-run   # preview
  scripts/install-agents.sh             # link into ~/.claude/agents and ~/.claude/skills
  ```

## How to use this handbook

- **Starting a repo?** Follow [new-repo-checklist.md](docs/new-repo-checklist.md).
- **An AI dev?** Read [ai-collaboration.md](docs/ai-collaboration.md) and the repo's `docs/northstar.md`; then [agents-and-dispatch.md](docs/agents-and-dispatch.md) (the agent set and the dispatch rule) and [parallel-work.md](docs/parallel-work.md) (the structures of dispatched work).
- **Changing a convention?** Change it here first, then propagate (re-run the sync script; re-assemble the release workflows; release `dev-tools` where a script changed; re-copy any other affected template). This handbook is the single source of truth; if a repo disagrees with it, the handbook wins until updated.

## Contributing

This handbook is developed through the flow it prescribes. Work happens on a prefixed working branch (`doc-<topic>` for most changes) in an ephemeral worktree off `develop`, pushed when it is created and after each commit. A working branch is a proposal: it becomes a pull request into `develop`, titled with the Conventional Commit prefix, which the working agent merges once the checks pass ([branching.md](docs/branching.md#who-merges)), with a merge commit titled with that title and the pull request's number. A release is a pull request from a release branch into `main`, which the owner merges ([releases.md](docs/releases.md#cutting-a-release)); `main` is the released handbook, and what every repo's pointer files reference. A change of intent amends [docs/northstar.md](docs/northstar.md) in the same pull request ([documentation.md](docs/documentation.md), "The northstar leads"). See [branching.md](docs/branching.md) and [ai-collaboration.md](docs/ai-collaboration.md).

## License

Per-bucket (REUSE-compliant): docs are `CC-BY-4.0`, scripts/templates are `AGPL-3.0-or-later` except the prose templates, which are `CC-BY-4.0`, brand logos are all rights reserved, and the bundled font is `OFL-1.1`. See [docs/licensing.md](docs/licensing.md) and [`LICENSING.md`](LICENSING.md).

---
<sub>© 2026 Gary Frattarola · Licensed under [CC-BY-4.0](LICENSES/CC-BY-4.0.txt) · part of the ParkviewLab handbook</sub>
