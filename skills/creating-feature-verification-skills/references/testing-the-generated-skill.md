# Testing the generated skill

A round costs about as much as one full verification of a feature: the tester
reruns the checks and the app.

## Before each round

- Pick a change that alters behavior a user can observe. Skip dependency
  bumps, configuration, and docs.
- Round 1 uses the newest such change to a mapped feature. A later round uses
  one that exercises what round 1 did not: a write, a sign-in, another surface.
- Reset dev data, stop anything still running, and clear any signed-in
  session.

## The tester's brief

A default to adapt. Give the tester:

- the generated skill's path, and the instruction to read it first
- the change to verify
- the state of the checkout: set up or not, and whether it may reseed
- the tools it has for driving each surface
- the limits, because the tester does not inherit this skill's rules: no edits
  to project files, no commits, stop every process it starts by PID

Ask it to return:

- one line per changed behavior, PASS or FAIL, with the evidence
- each way in it drove, and each one it skipped with the reason
- `OUTSIDE THE SKILL:` every fact it had to find outside the generated skill
- `DIFFERED:` every command or statement in the generated skill that behaved
  differently from what the skill says

## After each round

- Reproduce each `DIFFERED` item and fix the generated skill.
- Add an `OUTSIDE THE SKILL` fact only when verifying a different change
  would need it. Drop a fact about the change under test, and a fact the test
  setup caused.
- Prove a fact before adding it.
- When an addition takes the body past its line cap, move the lines needed
  least often into a reference file.

## When to stop

Stop when a round returns nothing to fix or add, or after 2 rounds. The list
rarely reaches empty: each tester finds a few facts about its own change.
Report what the last round listed, which additions no round retested, and
which parts of the generated skill no round exercised.
