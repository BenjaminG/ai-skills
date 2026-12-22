---
name: orchestrate
description: Run a skill over a batch of Linear tickets or pull requests through Herdr, one tab, one worktree and one agent per item, and report each outcome in one table. `implement` builds tickets, in parallel or as a stack ordered by blocks relations; `quality-gate` or any other skill runs once per item. Use when asked to orchestrate, run, or dérouler a skill over several tickets or PRs, or given a parent ticket whose sub-issues carry a build order.
argument-hint: "[skill] <TICKET | PR | parent-ticket | phrase>… [--max N] [--codex]"
disable-model-invocation: true
---

# Orchestrate

Run one skill over a batch. An item is a Linear ticket or a pull request, and each item gets one
worktree, one hc tab and one agent. You hold the batch, the order and the report. Each agent sees
only its own item.

`/orchestrate quality-gate #812 #815` gates two PRs. `/orchestrate BOF-100` builds the sub-issues
of BOF-100 with `implement`, the default skill.

This needs herdr-app. When `$HC_TERMINAL_ID` is empty, say you are not inside Herdr and stop. Run
`hc --skill` once before step 2: it and `herdr-app --skill` document the hc commands below. The
`linear-cli` skill documents the Linear ones.

## Profiles

A profile is what orchestrate knows about one skill. A skill without a profile runs as its own
text says, pushes included, and passes when its result line (step 3) reads `done`.

| | `implement` | `quality-gate` | any other skill |
|---|---|---|---|
| Items | tickets | PRs | tickets and PRs |
| Order | `blocks` relations | none | none |
| Before launch | `linear issue update <T> --state "In Progress" --assignee self` | nothing | nothing |
| Prompt | `/implement <T>`, then the layer lines (step 2) | `/quality-gate` | `/<skill> <item>` |
| Passed when | `git log <base>..HEAD` lists a commit and `git status --porcelain` prints nothing | the state file's `cache_key` starts with `git rev-parse HEAD` | result line `done` |
| Then | open its PR (step 5) | verdict, BLOCKER count and report path go to the table | the result line's summary goes to the table |
| Already done | its branch has a PR | same test as "Passed when" | never: it runs again |

`implement` reports nothing a caller can read, and an idle agent only means it stopped: its check
reads the repository. In Progress is the only state you set, because an unassigned Todo ticket with
an agent on it looks untouched. Linear's GitHub integration moves the ticket after that.

The `quality-gate` state file, from inside the worktree:

```bash
state="$HOME/.claude/quality-gate-state/$(echo -n "$(git rev-parse --show-toplevel)" | shasum | cut -c1-12)/$(git rev-parse --abbrev-ref HEAD | tr / _).json"
jq -r '.verdict, ([.findings[] | select(.tier == "BLOCKER")] | length)' "$state"
```

The full report is the `.report.md` beside it.

## Step 1. Resolve the batch

Read the arguments: an optional skill name first (`implement` when absent), then the items, then
`--max N` (4 when absent) and `--codex`.

- A ticket id, a PR number or a PR URL is one item.
- A parent ticket stands for its sub-issues.
- A phrase stands for the list it names: "mes PRs ouvertes" is `gh pr list --author @me --state open`.

Fit each item to the skill:

- A skill that takes PRs turns a ticket into its open PR:
  `gh pr list --state open --search <TICKET> --json number,headRefName,url`. A ticket without a PR
  leaves the batch and goes to the table as `no PR`.
- `implement` drops a PR item and says so.
- An `implement` ticket is a layer. Read its relations with `linear issue relation list <T>`. Its
  branch is `feat/<TICKET>-<kebab-slug>`. Its base is the branch of the layer that blocks it, or
  `dev` when nothing blocks it (the default branch when the repo has no `dev`). A layer with no
  relation in either direction is **standalone**.
- An item whose profile says it is already done stays out of the run.

A ticket In Progress whose layer has not passed and that has no live agent in `hc ls` is an orphan
from a dead run: name it. A stopped layer's agent survives a dead orchestrator
(`--outlive-parent`): reuse its name rather than start a second agent.

Print the batch: item, skill, branch (and base for a layer), status (to run, already done, no PR).
Wait for the user's go. After that one confirmation, run to the end without asking again.

## Step 2. Launch the ready items, at most `--max` at a time

An item is ready when every layer that blocks it has passed. Outside `implement`, every item is
ready. Keep at most `--max` agents working, and start the next ready item as soon as one stops. An
agent that waits for the user's answer keeps its slot.

For each item, run the profile's "Before launch", then:

```bash
# 1. the worktree, from your own shell. --no-cd needs no interactive pane, and wt still copies
#    the ignored files, node_modules included.
command wt switch --create --base <base> <branch> --no-cd --yes   # implement layer
command wt switch pr:<N> --no-cd --yes                             # PR, or a ticket's PR
command wt switch --create feat/<TICKET>-<kebab-slug> --no-cd --yes # other ticket without a PR
wt_dir=$(git worktree list --porcelain | awk -v b="refs/heads/<branch>" \
  '/^worktree /{p=$2} $2==b{print p}')

# 2. the agent, as a tab in your space. The name is the item in lowercase (bof-123, pr-812):
#    hc names allow only a-z 0-9 - _. Do not pass the prompt on the command line: hc then counts
#    the startup idle as a finished turn.
space=$(hc get "$HC_TERMINAL_ID" --json | jq -r '.labels["herdr.space"]')
hc run --bg --name <name> --cwd "$wt_dir" --outlive-parent \
  --label herdr.space="$space" claude --dangerously-skip-permissions
hc wait <name>                                   # returns idle once Claude is ready

# 3. name the tab after the item.
tab=$(herdr-app ls | jq -r --arg t "$(hc get <name> --json | jq -r .address)" \
  '.spaces[].tabs[] | select(any(.terminals[]; .terminal == $t)) | .id')
herdr-app do tab.rename --id "$tab" --name "<item> <short label>"
```

Then send the profile's prompt with `hc send <name> "<text>"`. The prompt starts with the slash
command: a `/skill` inside a sentence does not load the skill, and the agent reads it as plain
text. A layer adds its lines after the command, because `implement` reads its arguments as free
text:

```
/implement <TICKET>

Couche <n>/<N> d'un lot orchestré. Branche `<branch>`, basée sur `<base>`.
Commite sur la branche courante. Laisse le push et la PR à l'orchestrateur.
```

Every other skill gets `/<skill> <argument>` alone, because text after it would reach the skill as
arguments.

With `--codex`, launch `codex --no-daemon --dangerously-bypass-approvals-and-sandbox` instead of
`claude …` (without `--no-daemon`, its commands run outside hc), and name the skill in words:
`Use the <skill> skill on <argument>.`

## Step 3. Wait, then read the result line

Wait with `hc wait --children any` until a child reports. A `timeout` reason is a check-in: wait
again. Never sleep or poll.

A `blocked` child goes to step 4. When a child's turn ends, ask it for its result line, wait for
that turn, then read it:

```bash
hc send <name> "Réponds par une seule ligne, sans rien faire d'autre : ORCHESTRATE: <done|failed|question> — <résumé en une phrase>"
hc read <name> --lines 0 | grep -oE 'ORCHESTRATE: (done|failed|question).*' | tail -1
```

The request shows `<done|failed|question>` on screen, which the pattern does not match. A
`question` line goes to step 4. Otherwise, run the profile's "Passed when" in the worktree.

- **Passed**: leave the tab and its agent open, because the user handles the findings there. Keep the
  worktree, run the profile's "Then", and launch the next ready item.
- **Not passed**: leave the ticket, the tab and the agent as they are, keep what the check
  printed for the table, and carry on with the items it does not block. Layers above it stay
  unstarted.

## Step 4. Send every question to the user

Relay the question with the item it came from, and keep the other items moving. Read it with
`hc read <name> --lines 0`. Forward the user's answer with `hc send --force <name> "<answer>"`,
then go back to step 3 for that item.

`--force` is for relaying the user's answer to a question only. Never use it to get past a
permission prompt.

## Step 5. Open the `implement` PRs

A standalone layer opens its PR as soon as it passes. Stacked layers open theirs from the bottom
up, once no layer is left or when the user asks earlier:

Open each one from the layer's worktree with the repo's own PR skill (`create-pull-request` when it is
installed, else `pr-create`), never a bare `gh pr create`: the skill owns the title, the body and the
labels. Give it `<base>` as the target and, for a stacked layer, the PR number of the layer below as
the parent PR. Then link the ticket:

```bash
linear issue link <TICKET> <pr-url>
```

No layer moved during the run, so nothing needs a rebase and `gh stack` stays out of it. Stage
explicit paths if anything still needs a commit from a worktree, because `git add .` there stages
33 symlinked entries.

## Step 6. Report

The run ends when no item is ready or working. Print one table: item, skill, status (passed,
failed, question pending, no PR, already done), the profile's "Then" or the result line's summary,
and the tab, still open.

## Resuming

There is no state file of orchestrate's own. Branches, PRs and quality-gate state files are the
state. Running the skill again on the same items resolves the batch again, and each profile's
"Already done" row skips what is finished. A tab left by an earlier run still holds its name: send the
prompt there with `hc send` instead of starting a second agent.
