---
name: write-plan
description: Write a plan the ParkviewLab way: put it where the user keeps plans, search Discovered Tangents for entries the plan carries out (closed when it is done) or touches (put to the user, one at a time), settle every decision with the user in prose before the go-ahead, state the dispatch budget, give the plan a head with its kind and status and keep it true, and give each deferral with a date a scheduled task. Use when writing a plan, including in plan mode, and when a plan's state changes.
---

# Write a plan

A task that is not fully specified is planned before it is executed. The rule is the plan paragraph of the handbook's `docs/agents-and-dispatch.md` ("The dispatch rule"); this skill is its procedure, and where the two differ the rule wins. The main session settles the plan's decisions itself, even where it has dispatched a planning agent to draft the plan, as the rule allows: settling them takes conversation with the user, which a subagent cannot hold.

## Where the plan goes

Where the user's `CLAUDE.md` names a place for plans, the plan goes there, under the name it gives; otherwise in a Markdown file outside the repositories. Where plan mode prescribes a file of its own, write the plan there whilst planning, and copy it to the user's place as the first step after the go-ahead; from then on only that copy is edited. After its head ("The plan's status", below), the plan opens with a Context section: why the change is made, what prompted it, and the intended outcome.

## The plan's status

A plan says what it is and where it stands, at its head, in a form a program can read, and the session that does the work keeps it true.

The plan opens with these properties:

```
---
kind: "plan"
status: "awaiting go-ahead"
written: <YYYY-MM-DD>
---
```

`status` takes one of five values:

- `awaiting go-ahead`: written, and nothing in it executed.
- `in execution`: the go-ahead given; add `approved: <date>`.
- `waiting`: stopped on a condition or a date; add `waiting-for:` with the condition in a line.
- `complete`: every step done; add `completed: <date>`.
- `withdrawn`: not to be carried out; add `withdrawn: <date>` and the reason as the plan's last paragraph.

A plan may carry `due: <YYYY-MM-DD>`, set by the user: the day on which the plan is to be looked at again. It is the user's to set and to move.

Each step is a line that can be marked: `- [ ]` whilst it is to do, `- [x]` with the date when it is done. Mark a step in the same breath as finishing it, before telling the user it is done; change `status` when the plan's state changes, not at the end of the session.

A document kept beside a plan says what it is in the same way: `kind` is `rulings`, `review`, `handover`, `proposal` or `record`, and it carries no `status`.

A finished plan stays where it is. It is the record of what was decided and done, and other plans refer to it by its path.

## Check Discovered Tangents

Whilst writing, search Discovered Tangents yourself for the open entries that match the plan's repositories, files and subjects. Discovered Tangents is the book `Tangents/Discovered Tangents` in the Library (`$PARKVIEWLAB_LIBRARY`; the `tangent` skill gives the default and the entry's shape), which holds only the open ones, one Markdown file per idea with `target`, `origin` and `keywords` in its frontmatter: `grep -lE '^target: "?<repo>"?$'` over the folder for each of the plan's repositories, and a `grep` for a subject's specific terms where the plan's subject is wider than one repository. Read a file only where its name is not enough to decide.

- An entry the plan carries out in full is named in the plan, and the plan ends with a closing step that sets it done once the plan has been executed: `status: "done"` in its frontmatter, the account of what finished it (the pull request or release) as its last paragraph, and the file moved to `Tangents/Handled Tangents`, as the `tangent` skill prescribes.
- Each related entry is put to the user, one at a time, with a recommendation on its merits: include it whole, or leave it. The answer is written into the plan.

Something new found whilst planning, and not taken into the plan, is filed with the `tangent` skill.

## Settle every decision

The plan the user approves holds no open decision. Put each one to the user before the go-ahead, in prose at the end of a message: the recommendation and its reasons first, then the options, one per line, then one question. Not through a multiple-choice dialog, even where plan mode suggests one, because the dialog hides the reasoning written before it. Approving a plan does not answer a decision it left open, and a ruling is never extended to a case the user did not rule on.

## A deferral with a date

A plan that sets a step to a later date, or sets a period of waiting before a step (a soak, a trial), does not leave the look on that date to memory. The look is given a one-time scheduled task, made when the waiting begins: for a step set to a date, when the plan is approved; for a period of waiting, when the step that starts it is finished, since the period runs from then.

Write the instruction into the plan at the point where it must be obeyed. Under the step that starts the waiting, the plan says: "Make the task here: <what falls due>, <how long after>." When the task is made, write its name and its date beside that line.

The run remembers nothing of this session, so the task's prompt is complete in itself: the plan's path and the step; the condition that was to be met by that day; what to check, read-only, to learn whether it was met; and that the run reports what it finds and changes nothing. The step itself is carried out afterwards, by the user and a session together.

The task's file names its model, and never Fable: write `model:` into the head of its `SKILL.md` as soon as the task is made, and confirm it in the list of tasks. A task without that line runs on the app's default model.

When the date moves, move the task with it. When the step is done early, remove the task.

A step deferred to an event and not a date ("after the next release") cannot be scheduled. List such steps together under a heading of their own in the plan, so that whoever closes the plan sees them.

Scheduled tasks belong to the desktop app on one machine and run whilst it is open. Where the session has no means of making one, say so to the user at the moment the task was due to be made, and give the date.

## Dispatch budget

State the budget `docs/agents-and-dispatch.md` requires (the greatest number of agents, the greatest number of review rounds per phase, and the conditions on which the work stops and asks), and name each dispatch with its model, effort and advisor. Fable, a workflow and an agent team each need what that rule requires; the rule is not restated here.

## Scope

This skill governs the writing of a plan, and after the go-ahead two things only: the plan's status and its dated deferrals, by the sections above. Once the plan is approved, its scope holds: nothing is pulled into it from Discovered Tangents on the session's own initiative, and what is found and set aside during execution is filed as a tangent.
