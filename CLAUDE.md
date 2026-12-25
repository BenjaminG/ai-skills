# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A personal collection of skills, distributed as a Claude Code plugin, a Codex plugin, and an Antigravity plugin. Skills live under `skills/<name>/`; plugin manifests live under `.claude-plugin/`, `.codex-plugin/`, and `.antigravity-plugin/`.

## Skill Structure

Every skill lives at `skills/<name>/` and follows this layout:

```
skills/<name>/
├── SKILL.md          # Required: YAML frontmatter + instructions
├── scripts/          # Executable Python/Bash scripts
├── references/       # Documentation loaded into context as needed
└── assets/           # Output files (templates, fonts, images)
```

**SKILL.md frontmatter** must include `name` and `description`. The `description` determines when Claude invokes the skill — make it specific and include trigger conditions.

## Deprecated skills

`deprecated/<name>/` holds retired skills. None of the installers look there: the Claude and Antigravity plugins load `skills/`, the Codex manifest points `skills` at `./skills/`, and `npx skills` searches `skills/` first and only falls back to a recursive search when that finds nothing. Do not reference a deprecated skill from a shipped one.

## Local plugin testing

```bash
# Load this repo as a Claude Code plugin without installing
claude --plugin-dir .

# Reload after edits
/reload-plugins

# Validate / install locally for Antigravity
agy plugin validate .
agy plugin install .
```

## Mods (function hooks)

`hooks/hooks.json` names one hooks module, `hooks/register.ts`, which registers the mods under `hooks/`: the panes `/prs` (the author's open PRs, read from the standalone `pr-dash`'s `state.json`) and `/wt`, `next-step.ts` (proposes the chained skill after a turn, Tab to take), `/slack-follow` / `/slack-unfollow` (`slack-thread.ts`: polls a Slack thread through the claude.ai Slack MCP, submits new replies once the session is idle) and `/shepherd` (`babysit.ts`: the babysit-prs manager in code, reading `pr-dash`'s `state.json`, holding `skills/babysit-prs/scripts/watch.sh` around `pr-dash follow`, and spawning unnamed agents with `skills/babysit-prs/references/agent-prompt.md`, the prompt the skill uses too). Early access: the module loads only with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`.

```bash
CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude --plugin-dir .   # run from source
CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude plugin test .    # tests/*.test.ts
tsc -p tsconfig.json                                        # typecheck against .claude/types
```

Loader rules the tests enforce: one hook per event without a matcher per module (so `session.start` lives in `register.ts`); `$` may only be passed to a function declared in the same file, never across an import (so each mod keeps its own small `git` helper); `on` only to a function imported by name. `.claude/types/claude-code.d.ts` is what `/plugin-types` writes — regenerate it after a Claude Code update.

## Key Conventions

- **Progressive disclosure**: Keep `SKILL.md` lean (<5k words). Move detailed schemas, API docs, and examples to `references/` files.
- **Writing style**: Imperative/verb-first throughout (`"To do X, run Y"` — not `"You should…"`).
- **`name` field**: Matches the directory name. No redundant `name:` inside markdown body.
- **`description` field**: Third-person phrasing (`"This skill should be used when…"`).
- Skills with `disable-model-invocation: true` run without invoking a model (used for data-gathering workflows like `daily-standup`).

## Skill Categories

- **Daily workflow** (`daily-update`): Standup compilation from Linear/Slack.
- **Code quality** (`quality-gate`, `triage-findings`, `code-slop`): Review and auto-fix workflows using agent teams. `quality-gate` reviews and renders a verdict; `triage-findings` acts on what it found (both share `skills/quality-gate/scripts/findings.py`).
- **Review & PR** (`pr-create`, `pr-challenge`, `pr-feedback`, `pr-respond`, `pr-comment`, `fixup`, `babysit-prs`, `pr-explain`, `pr-demo`, `shots`, `pr-try`, `showcase`, `review-mining`, `harness-review`, `qa-plan`): Git/GitHub and review automation. `pr-challenge` reviews someone else's PR as a colleague would (questions, not findings) and hands its drafts to `pr-comment`, which also posts `quality-gate` findings. `babysit-prs`, `/prs` and `pr-explain` are Readers of the standalone `pr-dash` CLI (`npm i -g github:BenjaminG/pr-dash`, its own repo): they call `pr-dash state-dir`, `ensure`, `wake --wait` and `follow`, and read `state.json`. `pr-explain` opens a herdr tab where a fresh session explains a `held` thread in plain words. `pr-demo` films a PR's flow in the local app through Playwright MCP and attaches the video to the PR. It owns the montage engine both video skills share, Screen Studio style: `assets/record.js` records markers (cuts, waits, clicks and typings with their boxes, cursor moves) and scrolls the page in glides, never in one frame; `scripts/engine.py` turns the markers into a timeline (auto zooms that pan between close actions, or the framings `frame` sets, which replace them; the drawn cursor's path), and `scripts/render.js` films `assets/stage.html` playing it, frame by frame; `engine.py jumps` then finds the frames of the video that change at once, for the agent to look at; `tests/e2e.js` films a fixture page through all of it. `shots` takes screenshots of the same local app for a PR, a branch or a feature named in words, before/after pairs (a before ref vs the branch) or a gallery of a feature's states; it leaves them in a folder with a ready-to-paste `share.md`, and attaches them to the PR when the source is one. It reuses pr-demo's local-app doc, environment and data steps. `pr-try` runs on the same setup but hands the visible Playwright MCP window to the user: one scenario at a time, it resets the data and drives the app to the start state, then watches the console, network and server logs while the user tests, and commits and pushes an accepted fix once the user's retest passes. `showcase` makes the team-facing counterpart of pr-demo: a narrated video of a feature, PR or app area (weekly pod update), with brand cards, numbered chapters and zooms. The user approves its script before filming; the voice comes from the ElevenLabs MCP, or none with `--no-voice`. It reuses pr-demo's setup and montage engine (`record.js` with its `chapter`/`frame`/`focus` helpers, `engine.build`, `engine.py jumps`, `stage.html`, `render.js`), adding the script, the brand theme, the voice and the audio mux. `harness-review` is the per-PR counterpart of `review-mining`: it places each review comment's cause on the harness ladder (codebase, lint, rules, skill) and drafts the fixes in a separate PR; it reads through `pr-feedback`'s `fetch-pr.py --full`.
- **Setup** (`setup-ai-skills`): writes and proves the host repo's `docs/agents/` docs, one contract each in `references/`: `local-app.md` and its scripts (prepare, launch, doctor, signin, cleanup, screen map), which `pr-demo`, `shots`, `pr-try`, `showcase` and `reproduce` read, `video-theme.css` (the app's look in `pr-demo` and `showcase` videos, against pr-demo's `references/theme.md`, proven by `render.js --preview`), and `signals.md` (where production symptoms are reported: Datadog services, Slack channels by role, Linear bug labels, PostHog, git fix convention, each proven by a 30-day query), which `elevate` reads. Readers run it when their doc is missing and fix the doc when a run meets a new trap. A second run refreshes it. It replaces `create-verification-skill` and `maintain-verification-skill`, now in `deprecated/`.
- **Investigation & planning** (`interview`, `investigate`, `reproduce`, `elevate`, `next-up`, `innovate`, `retrospective`, `orchestrate`): Structured thinking workflows. `elevate` starts from production symptoms (the host's `docs/agents/signals.md`), clusters them, traces each cluster to a causal chain in the code, names what several clusters share, widens the options through five lenses, and ranks levers, ending on a quick win and a structural bet, each with a project brief. `--until <date>` replays a run as of a past date. `reproduce` shows a ticket's bug in the local app on code that does not fix it (the ticket's own records first, then a look-alike, then one shaped by `reset`), through pr-demo's Local-app doc, Environment and Data steps, and keeps the recipe in `~/.cache/reproduce/`: a second run on the fixed branch replays it. It observes; the cause is `investigate`'s. `next-up` answers where a pod, project or ticket stands and orders its next steps by what they wait on, from the tracker (`docs/agents/issue-tracker.md`), the linked PRs, the project's Slack channel (connector from `signals.md`) and past session files; `--until <date>` replays it, and `evals/README.md` scores a replay against what happened next (the cases stay local, in `~/.local/state/next-up/evals/`, since they quote private projects).
- **Self-improvement** (`skill-dream`, `dream`): `skill-dream <skill>` cuts the skill's runs out of the local transcripts (`scripts/extract.py`), has read-only agents find frictions the skill's text can be blamed for (`scripts/workflow.js`), drops themes later versions fixed (the `[x.y.z]` at the end of a commit subject maps a run's version to a commit), and opens a draft PR. The repo is public: transcript content only reaches it as a paraphrase. `dream` does the same for memory files.
- **Herdr** (`herdr-mod`): builds a mod for the Herdr app from the app's own `~/.config/herdr-app/AGENTS.md`; `--publish` shares it in `BenjaminG/herdr-mods` with the `herdr-mod` topic.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for `BenjaminG/ai-skills` (via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
