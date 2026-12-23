# ai-skills

Benjamin's collection of skills for Claude Code, Codex, Antigravity, and other AI agents — packaged as a plugin and as a `skills`-installable bundle.

## Install

### Claude Code

```sh
/plugin marketplace add BenjaminG/ai-skills
/plugin install ai-skills@bgelis-ai-skills
```

Skills are namespaced after install: `/ai-skills:quality-gate`, `/ai-skills:interview`, etc.

### Codex

```sh
codex plugin marketplace add BenjaminG/ai-skills
codex plugin add ai-skills@bgelis-ai-skills
```

You can also install it from `codex` → `/plugins` → `bgelis-ai-skills`.

### Antigravity

```sh
agy plugin install https://github.com/BenjaminG/ai-skills
```

### npx skills (any agent)

```sh
npx skills add BenjaminG/ai-skills
```

See the [`skills` CLI docs](https://www.skills.sh/docs) for scoping flags (`-g` global, `-a <agent>`, etc.).

## Skills

| Skill | Description |
|-------|-------------|
| **Daily workflow** | |
| `daily-update` | Draft a daily Slack update from Linear |
| **Code quality** | |
| `code-slop` | Detect and fix slop patterns |
| `quality-gate` | Branch quality gate: parallel reviewers, Jev + skeptic verify, PASS / FAIL verdict |
| **Review & PR** | |
| `pr-create` | Publish a PR with type detection + Linear/Jira linking |
| `pr-feedback` | Triage and classify PR review comments + CI |
| `pr-respond` | Apply picked PR feedback + post replies/reactions/resolve |
| `pr-comment` | Post quality-gate findings as a humanizer-drafted PR review |
| `fixup` | On request: fold a fix into the commit that introduced it, force-push |
| `babysit-prs` | Event-driven watch driving open PRs to merge-ready |
| `shots` | Before/after or feature-state screenshots of a PR, a branch or a feature in the local app, handed off as a folder ready to paste, or attached to the PR |
| `pr-try` | Opens the local app on a PR in a visible browser, at each scenario's start state, so you test it by hand while Claude watches logs and fixes |
| `showcase` | Narrated, branded demo video of a feature, PR or app area for the team (weekly pod update); script approved before filming |
| `review-mining` | Mine human review comments from merged PRs into recurring rule proposals |
| `skill-dream` | Improve one skill from its past runs: recurring corrections, hand-chained follow-ups and failed commands, as a draft PR |
| `qa-plan` | Manual QA plan generation |
| `setup-ai-skills` | Write and prove the host repo's local-app doc (prepare, launch, doctor, signin, screens) that pr-demo, shots, pr-try, showcase and reproduce run on |
| **Developer tools** | |
| `commit` | Stage + commit with auto-generated message |
| **Investigation & planning** | |
| `elevate` | Elevate a draft idea into a sharp proposal |
| `innovate` | Generate divergent solutions for a problem |
| `interview` | One-question-at-a-time clarification loop |
| `investigate` | Structured investigation workflow |
| `next-up` | Where a pod, project or ticket stands and its next steps in order, each with its wait, from the tracker, PRs, Slack and past sessions |
| `reproduce` | Reproduce a ticket's bug in the local app on unfixed code: captures, steps and a replayable start state; a second run checks the fix |
| `orchestrate` | Run a skill over Linear tickets or PRs through Herdr, one tab each: `/implement` in parallel or as a dependency-ordered stack, `quality-gate` or any other skill once per item |
| `retrospective` | Reflect on the work done on the current branch vs main |
| **Herdr** | |
| `herdr-mod` | Build a Herdr app mod; `--publish` shares it on herdr.dev/mods |

## Repo layout

```
.
├── .agents/
│   └── plugins/
│       └── marketplace.json # Codex marketplace catalog
├── .antigravity-plugin/
│   └── plugin.json         # Antigravity plugin manifest
├── .claude-plugin/
│   ├── plugin.json         # Claude Code plugin manifest
│   └── marketplace.json    # one-plugin marketplace catalog
├── .codex-plugin/
│   └── plugin.json         # Codex plugin manifest
├── plugins/
│   └── ai-skills/          # Codex marketplace path (symlinks to .codex-plugin & skills)
├── scripts/
│   └── bump-version.sh     # bump version across all manifests + tag a release
├── skills/                 # all shipped skills live here as <name>/SKILL.md
├── deprecated/             # retired skills, kept for reference, never installed
└── ...
```

## Develop

```sh
# Test the Claude Code plugin locally without installing
claude --plugin-dir .

# Reload after edits
/reload-plugins

# Validate / install the Antigravity plugin locally
agy plugin validate .
agy plugin install .
```

To retire a skill, move `skills/<name>/` to `deprecated/<name>/`. No installer looks there.

## Release

All plugin manifests carry a `version` field (semver). Claude Code's `/plugin update`
compares it: users only receive an update once the number changes — pushing commits
without a bump ships nothing. Codex and Antigravity compare it the same way.

Bump all manifests in lockstep and tag the release with the helper:

```sh
scripts/bump-version.sh patch        # 1.0.0 -> 1.0.1
scripts/bump-version.sh minor        # 1.0.0 -> 1.1.0
scripts/bump-version.sh major        # 1.0.0 -> 2.0.0
scripts/bump-version.sh 1.4.0        # explicit
scripts/bump-version.sh patch -n     # rewrite manifests only, no commit/tag
```

It updates `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, and
`.antigravity-plugin/plugin.json`, commits as `chore(release): vX.Y.Z`, and creates an
annotated tag — but does **not** push. Ship it:

```sh
git push && git push origin vX.Y.Z
```
