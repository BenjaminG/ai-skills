# Readers

Three read-only readers. Each one gets the target, its key, its ticket ids, the window and the
user's identity on each tool. Each returns lines `<date> · <fact> · <link>`, then its open
questions, then `unavailable: <reason>` for each part it could not read. A replay drops every item
dated after the window's end, and counts what it dropped.

## Open questions

Every reader applies these rules. An open question has a **source**: the Slack message, the tracker
comment or the typed session prompt where a person asked it. Return each as
`<asker> → <asked> · <date> · <source link> · last reply: <who, date, gist> or none`, with the
names read from the messages themselves.

- A line in a doc, a memory note or a ticket description that calls a point open ("Still open",
  "open:", "TBD") is a lead. Search Slack, the tracker comments and the meeting notes for the
  message that asked it. Found: that message is the source. None: return the point under
  `unsourced:`, with where it is written. Agents write such lines too, and copies spread them.
- Before calling a question open, read its whole thread up to the window's end and the comments of
  the tickets it names. An answer from the person asked, or from whoever decides the topic, closes
  it, in any thread or comment. A redirection ("need to ask the AMs") keeps it open, now addressed
  to the people it names, until a decider answers.

## Tracker and GitHub

The tool comes from `docs/agents/issue-tracker.md` of the main worktree.

- Each ticket: state and its date, assignee, blocking relations, comments in the window. In a
  replay, take the state at the end date from the issue history.
- The target's latest status update, its date and its text.
- The pull requests of each ticket: `gh pr list --state all --search <id>`, plus branch names that
  carry the id. For each: state, CI checks, reviews and who is requested, merge date.
- For each merged PR, whether it reached production: the host's release convention (a release PR, a
  tag, a deploy branch), read in the repo. When the repo shows none, write `in prod: unknown`.
- The user's own open PRs: `state.json` in `pr-dash state-dir`, when `pr-dash` is installed. A
  replay skips it (it holds today only) and reads them with `gh pr list --author @me`.

## Slack

The connector is the one `docs/agents/signals.md` names in its slack section; without the doc, the
first Slack connector of the session.

Find the target's channel, first match wins: the run memory's `slack_channel`, a Slack link on the
target in the tracker, a channel whose name holds the key or the target's name. No match: ask the
user once with AskUserQuestion (the near channel names as options, plus "none"), and report the
answer so the main session stores it.

Read the channel's messages and threads in the window. Facts are decisions, announcements, requests
and their answers. A question or a request is an **open question** (see Open questions above) when
one of these holds:

- the user asked it;
- it mentions the user or waits on the user ("let me know when staging is OK"), and the user did
  not answer;
- it asks a person for something a ticket or a step waits on.

## Sessions

Session files are `~/.claude/projects/<slug>*/*.jsonl` (subagent transcripts sit one level deeper
and stay out), where `<slug>` is the main worktree's
path with each `/` and `.` turned into `-`. The `*` takes in the worktree folders, whose names
carry the ticket ids.

A session belongs to the target when its folder name, its git branch or one of its user prompts holds
a ticket id. It also belongs when one prompt the user typed holds the target's name, or every content
word of the user's question ("pod PDF en lambda": `PDF` and `lambda`). A prompt the user typed is a
string prompt that is neither a `<task-notification>` nor a brief written for an agent.
Read only the lines whose timestamp is in the window.

Facts are what was done, decided or promised that the tracker does not show: a request sent to a
person, an answer received, a manual check, a fix found but not shipped, a step the user said comes
next. Each fact links to its session file and carries the timestamp of its line.

A request or a follow-up the session left without its answer ("ask DevOps for the redrive", "check
the fonts with Julien") is an open question.
