# Contributing

> Template: copy to a new repo as `docs/CONTRIBUTING.md`. The authoritative, org-wide version of all of this is the [ParkviewLab handbook](https://github.com/ParkviewLab/handbook/tree/main).

This repo follows the ParkviewLab conventions. The essentials:

## Branch & PR flow

- Branch off `develop` into an ephemeral worktree named with a prefix: `feature-`, `bug-`/`fix-`, `doc-`, `test-`, `ops-`, `ci-`, `build-`, `release-` (hyphen, not slash). See the handbook's `branching.md`.
- Open a PR into `develop`. The repo is merge-commit only, so the merge button can only make a merge commit; who merges it is in the handbook's `branching.md`, "Who merges".
- A release is a pull request from a `release-vX.Y.Z` branch into `main`, which sets the version and writes its section of `CHANGELOG.md`. The reviewer marks it, the owner merges it, GitHub makes the tag and publishes, and `git back-merge` brings `main` back into `develop`. See the handbook's `releases.md`.

## Commit / PR-title convention (this is what the changelog reads)

Because a PR is merged with a merge commit titled `<PR title> (#N)`, the PR title becomes the commit subject, and the changelog is generated from it (by dev-tools' shared `generate-changelog`, which lists every merged PR by its title, under the group its type names). Prefix every PR title with a [Conventional Commit](https://www.conventionalcommits.org/) type:

| Title | Group in the notes | Notes |
|---|---|---|
| any type with `!` after it (`feat!:`), or a breaking-change footer | Breaking changes | listed there once, whatever its type |
| `feat:` | Features | user-visible |
| `fix:` | Bug fixes | user-visible |
| `perf:` | Performance | user-visible |
| `refactor:` | Refactor | |
| `docs:` | Docs | |
| `test:` | Tests | |
| `revert:` | Reverts | GitHub's Revert button titles a PR `Revert "…"`, which has no type |
| `build:` / `chore:` / `ci:` / `style:` | Maintenance | |
| any other title | Other changes | the whole title |
| a commit with no pull request | Direct commits | its subject and short hash |

A `BREAKING CHANGE:` footer belongs in the PR's description, which becomes the merge commit's message. A title without a recognised type is listed under Other changes, where its place says nothing about what kind of change it is. So: prefix it. See the handbook's `commits-and-changelogs.md`.

## Local checks before opening a PR

Run the same checks CI requires, so the PR is green on arrival:

```bash
uv sync
uv run ruff check src tests
uv run ruff format --check src tests
uv run ty check
uv run pytest -m "not network and not integration" -q
uvx --from "reuse[charset-normalizer]" reuse lint
```

A PR can't be merged until the required checks pass on a branch up to date with `develop` (lint, format, types, tests, REUSE, the version guard; see the handbook's `ci.md`); administrators are bound too. Push the branch when it is created, then after each commit. See also `python-tooling.md` and `testing.md`.

## Versioning

The version lives in `pyproject.toml` only; never hard-code it elsewhere, and make no tag by hand: bump it with `git bump` from [`dev-tools`](https://github.com/ParkviewLab/dev-tools), on the release branch. See `releases.md`.

## AI contributors

If the repo has a `docs/northstar.md`, read it first; and follow the behavioural contract in the handbook's `ai-collaboration.md` (notably: an agent under a person's account merges only on that person's word, only the owner changes `main`, and a release needs an explicit, per-release go-ahead). The northstar leads: a change that alters intent amends it in the same PR, and an unintended disagreement between it and the code is a defect in the code.
