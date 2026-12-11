---
name: next-up
description: Where a project stands and its next steps, in order, each with what blocks it and who it waits on. Reads the issue tracker, the linked pull requests, the project's Slack channel and past Claude sessions. Use when asked "where are we on X", "où en est X", "what's next", "c'est quoi la prochaine étape", or "/next-up" on a pod, project, initiative or ticket. A daily post goes to `daily-update`, a status update draft to the team's status-update skill.
argument-hint: "[pod, project, initiative or ticket] [--until <YYYY-MM-DD[THH:MM]>]"
---

# Next up

Answer two questions for the user alone: **where does the target stand**, and **what are the next
steps, in order**. The steps come first; the state is there to justify their order.

Leading words:

- **Target**: what the user asked about. A **group** (pod, initiative, project) or a **ticket**.
- **Fact**: one dated line with its source link: a state change, a merge, a message, a decision.
- **Wait**: a step held by a person or an event (a review, an infra request, a release, an answer).
- **Open question**: a question or a request still without its answer, with a **source**: the
  message where a person asked it (see `references/readers.md`).
- **Window**: the period whose facts the run reads, from its start date to today.

## 1. Resolve the target

Read the host repo's `docs/agents/issue-tracker.md` in the main worktree
(`git worktree list | head -1`): it names the tracker and its tool. When it is missing, use the
tracker connector of the session and say so in the answer.

- A ticket id or a ticket URL: a ticket.
- A name or a URL of a project, an initiative or a pod: a group. Search projects and initiatives by
  name; several hits → ask which one with AskUserQuestion, the hits as options.
- No argument: list the started projects and initiatives the user belongs to and ask which one.

For a group, list its tickets (every state) and their ids. An initiative's tickets are those of its
projects. The **key** of the target is its tracker
id (`I-89` for an initiative, `P-ENA-990` for a project, `ENA-4768` for a ticket).

**Done when** the kind, the key, the URL and, for a group, the ticket ids are known.

## 2. Set the window

The run memory is `~/.cache/next-up/<repo>/<key>.json` (`<repo>`: base name of the main worktree),
holding `last_run` and `slack_channel`.

- `last_run` exists: the window starts there, and the answer has a **Since last time** section.
- Otherwise: the window starts at the target's latest status update in the tracker, else at its
  creation date (for an initiative, its own date), and never more than 30 days before the window's
end.

The window bounds the facts and the **Since last time** section. The **State** section describes
each ticket and PR as it stands at the window's end, however old its last change.

With `--until <date>`, the run is a **replay**: the window ends at that date, in UTC (a bare date
means 00:00). Every item dated after it is dropped on reading: a ticket created later, a history
entry, a message, a session line. A tracker state is the one the issue history shows at that date.
A replay reads and writes no run memory.

**Done when** the start and end dates are written at the top of your notes.

## 3. Gather the facts

`references/readers.md` holds three **readers**, one per source: tracker and GitHub, Slack,
sessions. Each returns facts in the window, the open questions it saw, and `unavailable: <reason>`
for what it could not read.

- Group: dispatch the three readers as read-only subagents in parallel. Each brief holds the
  target, its ticket ids, the window, its reader's section and the Open questions section, copied in full.
- Ticket: run the three readers yourself, one after the other.

**Done when** each reader returned its facts or its `unavailable` line, every fact carries a
date and a link, and every open question carries its source link or sits under `unsourced`.

## 4. Order the steps

A **step** is one action by one person, phrased as a verb: "ask Khalil for the prod queue URLs",
"merge #26851", "switch the shadow flag on in prod".

1. Derive steps from what the facts leave undone: open tickets, red CI, PRs without review, merged
   code not yet released, flags not yet on, open questions with a source, promises made in
   sessions. A ticket in Done whose code is not in production, or whose flag is still off, still
   yields a step.
2. Join each step to its wait, with the person or the event that holds it.
3. Split the **main path** (the steps toward the target's goal or its next milestone) from side
   work (cleanup, backlog tickets no milestone needs). Main-path steps come first.
4. Within the main path, order by what unblocks the most: first the step that starts a wait on a
   person or an event (its delay runs while the user works), then the user's free steps, then the
   steps behind a wait. Side work comes after.
5. Keep 3 to 5 steps. Step 1 is one the user can take now.

When two sources disagree on the same thing, the latest fact wins; name the conflict in the step.
A ticket state and its PR state are two things: cite both.

**Done when** each step has its action, its owner, its wait or `none`, and the fact link it comes
from.

## 5. Answer

Write in the user's language, in chat:

```
**Next steps**
1. <action> (now) · <owner> · <wait or "free"> · <link>
2. ...

**Since last time** (<start date>)          ← only when last_run exists
- <fact> · <link>

**State**
- Done: <fact> · <link>
- Waiting on <person or event>: <fact> · <link>
- Open: <ticket or question> · <link>

**Open questions**
- <who asked whom> · <date> · <source link> · last reply: <who, date, gist> or "none"

**Unsourced**                                  ← only when a reader returned some
- <the point said to be open> · written in <doc, note or ticket> · no message asks it
```

Close with the `unavailable` lines in one line, then step 1 again in one sentence. Outside a
replay, write `last_run` (now, ISO) and `slack_channel` to the run memory.

**Done when** every step and every state line carries a link, and the memory is written.
