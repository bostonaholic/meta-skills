# Testing the generated skill

A tester who does not know the tool gets two changes to covered code and has
to say which one breaks the promise.

## Before each round

- Make two copies of the project, outside its checkout, each with one
  uncommitted edit to covered code and the generated skill in place:
  - **Breaks it**: an edit that looks like a cleanup and breaks the promise.
    Use a different break from the one the proof used.
  - **Keeps it**: an edit of the same size, in the same function, that changes
    the steps and keeps the promise.
- When the current code already breaks the promise, "breaks" means that the
  change adds a way to fail that the known findings do not list, and "keeps"
  means that it adds none. Say so in the brief.
- Prove both answers before the round, by a way that does not use the check,
  such as real overlapping requests or a test written for that one case.
- Name the copies `change-1` and `change-2` in random order. Write the answer
  down where the tester will not look.

## The tester's brief

A default to adapt. Give the tester:

- the two copies, and the instruction to read the generated skill in each one
  first and follow it for that copy's change
- the question: does this change keep the promise?
- the limits, because the tester does not inherit this skill's rules: the
  model and the skill may be edited in the copies, the project's code may not;
  no commits; stop every process it starts by PID
- toolchain settings the copies need, such as a version override

Ask it to return:

- for each change: keeps or breaks, the check's output line, and the steps
  that break it, in the code's names
- which rows of the code map it updated, and the model edit it made
- `OUTSIDE THE SKILL:` every fact it had to find outside the generated skill
- `DIFFERED:` every command or statement in the generated skill that behaved
  differently from what the skill says

## After each round

- The right answer from reading the code, with a check that never failed, does
  not count. The check has to show it.
- A break the check missed means that the model or the map leaves something
  out. Fix it and repeat the planted break from the proof as well.
- When the tester disagrees with the written answer, replay its steps before
  calling it wrong. The planted edit may not do what you meant.
- Reproduce each `DIFFERED` item and fix the generated skill.
- Add an `OUTSIDE THE SKILL` fact only when a different change would need it,
  and prove it before adding it.

## When to stop

Stop when a round gets both changes right and returns nothing to fix, or after
2 rounds. Report each answer, what the last round listed, and which rows of
the code map no round touched.
