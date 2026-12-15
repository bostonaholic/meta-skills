# Testing the generated skill

A tester has to reach the right verdict on two changes it knows nothing about,
using only the generated skill.

## Before each round

- Prepare two scratch copies of the project, outside its checkout:
  - **Slower**: one commit that slows a measured path by 2 to 3 times the
    listed variation, written as a plausible edit. No sleep call and no
    comment that gives it away.
  - **Same speed**: one commit of about the same size that touches the same
    files and does not change the speed.
- Prove both answers before the round, by measuring more samples than the
  generated skill asks for. A planted edit may not do what you meant, and
  finding one of the right size can take several tries.
- Name them `change-1` and `change-2` in random order, with neutral commit
  messages. Write the answer down where the tester will not look.
- Stop anything still running, and remove the data the proof made.

## The tester's brief

A default to adapt. Give the tester:

- the generated skill's path, and the instruction to read it first
- the two copies and the base version, and the question: is each change
  faster, slower, or the same?
- the state of each copy: built or not, data made or not
- the limits, because the tester does not inherit this skill's rules: decide
  by measuring and not by reading the diff, no edits to project files, no
  commits, stop every process it starts by PID
- toolchain settings the copies need, such as a version override

Ask it to return:

- one verdict per change, with both medians, runs per side, and failures
- `OUTSIDE THE SKILL:` every fact it had to find outside the generated skill
- `DIFFERED:` every command or statement in the generated skill that behaved
  differently from what the skill says

## After each round

- A wrong verdict means the generated skill failed. Find out why before
  editing: too few samples, a variation measured on a quieter machine, data
  too small to show the cost.
- When the same-speed change is judged slower or faster, the variation is too
  low. Raise it, and prove the planted slowdown again.
- When the tester disagrees with the written answer, measure again before
  calling it wrong.
- Reproduce each `DIFFERED` item and fix the generated skill.
- Add an `OUTSIDE THE SKILL` fact only when measuring a different change would
  need it, and prove it before adding it.

## When to stop

Stop when a round gets both verdicts right and returns nothing to fix, or
after 2 rounds. A second round uses two new changes, on another path when there
is one. Report each verdict, what the last round listed, and which paths no
round measured.
