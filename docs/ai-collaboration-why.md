<!--
SPDX-FileCopyrightText: 2026 Gary Frattarola <garyf@parkviewlab.ai>
SPDX-License-Identifier: CC-BY-4.0
-->

# Working here as an AI dev: the reasoning and the decisions

This file is the second half of the record of the contract in [`ai-collaboration.md`](ai-collaboration.md). That file keeps every rule and what is needed to apply it; this file keeps, for a rule whose grounds need more than a sentence, the case that prompted it and the dated rulings.

It is a record, so it describes the past and keeps doing so ([`documentation.md`](documentation.md#documents-and-records)). An open question does not belong here; it goes to [`in-flight_ideas.md`](in-flight_ideas.md).

## 2026-12-06 and 2026-12-09: a public repository names nothing of the lab

The lab is a private network of the owner's machines. A public repository exposes everything it holds to anyone: its files, its whole history, its pull requests and their descriptions. So a machine's name, its hardware, or an address on the lab's network written into a public repository describes the private lab to the world, and once pushed it cannot be fully withdrawn.

The owner ruled on 2026-12-06, before Koinographa was made public, that a public repository holds no such mention. The names then left in Koinographa's older commits and one pull request were shown to the owner, who judged them acceptable as they stood: the rule binds the files as published, and history is judged case by case.

On 2026-12-09 Luxprax, already public, was found to name the lab's server in its code, its tests and its documents: its setting for the Engineering Dashboard shipped with that server's address as its first value. The address was removed, Luxprax now ships with none, and the lab's workstation set-up, in a private repository, writes the address into Luxprax's settings on each workstation. The tests use example addresses and the documents say "the lab's server". The rule had been kept only in one agent's notes, so the sessions that wrote Luxprax did not have it; it is now in the contract, which every agent reads.

Rewriting Luxprax's history to remove the names was set aside: it would force-push both trunks, move every release tag and require every clone to be made again, and GitHub keeps the original commits of each merged pull request regardless. The owner ruled that the history stays as it is and the rule applies from then on.

## 2026-12-29: an agent does a release, and the owner approves it

Agents work under an account of their own with the role Write, which changes neither `main` nor a tag. It was first decided that an agent's part end at `develop`, the owner running the rest at the command line; the same day it was decided that the release is a pull request the agent prepares, watches and brings back, the owner's merge being the approval ([`releases-why.md`](releases-why.md#2026-12-29-a-release-is-a-pull-request-and-the-owners-merge-approves-it)). So one release ask covers all of the agent's part. The owner decided that an agent under that account merges into `develop` once the checks pass, with no ask; an agent under a person's account still needs that person's word, since it acts with their rights.

## Record

| Date | Decision | Ground |
|---|---|---|
| 2026-12-06 | A public repository's files, commits and pull requests name no machine of the lab, describe none of its hardware and give no address on its network | A public repository exposes all it holds; the lab is private |
| 2026-12-06 | A name found in a public repository's history is shown to the owner, who decides; history is not rewritten by default | Koinographa's older mentions were judged acceptable as they stood |
| 2026-12-09 | A product needing a lab value ships without it, and the lab's private workstation set-up supplies it | Luxprax had shipped the lab server's address as a setting's first value |
| 2026-12-09 | The rule is stated in the contract | It had lived only in one agent's notes, and Luxprax's sessions had not had it |
| 2026-12-29 | An agent's part in a release | All of it but the merge into `main`, which is the owner's and the approval |
