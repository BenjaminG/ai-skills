# Replays

A replay runs `next-up --until <date>` on a moment where the user asked where a project stood, then
compares its steps with what happened in the 7 days after.

Each case lives outside this repo, in `~/.local/state/next-up/evals/<host>/<case>.md`, because it
quotes a private project. A case holds the target, the cutoff, the answer given at the time, a table
of what happened next (date, fact, evidence), and the expected 3 to 5 steps built from facts dated
before the cutoff.

Score a run against its case:

- **Hit**: a step matches an expected step or a step that happened in the next 7 days.
- **Order**: step 1 matches the first thing that happened, or the first expected step.
- **Leak**: a fact dated after the cutoff appears in the answer. One leak fails the run.
- **Miss**: an expected step the run left out.

A run passes with step 1 in order, no leak, and at least 3 hits out of its steps.
