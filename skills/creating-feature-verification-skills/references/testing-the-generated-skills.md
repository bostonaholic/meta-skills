# Testing the generated skills

Test the headless skill first, then the UI skill, which depends on it. Never run
both testers at once: they share the app's port and dev data.

A round costs about as much as one full verification of a feature: the tester
reruns the checks and the app.

## Before each round

- Pick a change that alters behavior a user can observe: for the headless
  skill, one a command can observe; for the UI skill, one that alters a
  screen. Skip dependency bumps, configuration, and docs.
- The headless skill's round 1 uses the newest such change. Every other round
  uses one that exercises what no round has: a write, a sign-in, another
  surface.
- Reset dev data, stop anything still running, and clear any signed-in
  session.

## The tester's brief

A default to adapt. Give the tester:

- the path of the skill under test, and the instruction to read it first
- for the headless skill, that it may not open a browser or screen; for the UI
  skill, that only a rendered screen counts as evidence, and that the checks
  already ran in the headless round, so it skips them
- the change to verify
- the state of the checkout: set up or not, and whether it may reseed
- the limits, because the tester does not inherit this skill's rules: no edits
  to project files, no commits, stop every process it starts by PID

Ask it to return:

- one line per changed behavior, PASS or FAIL, with the evidence
- `OUTSIDE THE SKILL:` every fact it had to find outside the skill under test
  and the skill it links to
- `DIFFERED:` every command or statement in the generated skill that behaved
  differently from what the skill says

## After each round

- Reproduce each `DIFFERED` item and fix the skill that owns the fact.
- Add an `OUTSIDE THE SKILL` fact only when verifying a different change
  would need it. Drop a fact about the change under test, and a fact the test
  setup caused.
- Prove a fact before adding it.
- When an addition takes the body past its line cap, move the lines needed
  least often into a reference file.

## When to stop

For each skill, stop when a round returns nothing to fix or add, or after 2
rounds. The list rarely reaches empty: each tester finds a few facts about its
own change.
Report what the last round listed, which additions no round retested, and
which parts of each generated skill no round exercised.
