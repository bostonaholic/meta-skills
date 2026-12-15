# Testing the generated skill

A tester gets a change with one side missing and has to name the other side.

## Before each round

- Make a fresh copy of the project, outside its checkout, with two changes
  applied as uncommitted edits:
  - **Incomplete**: breaks a link the generated skill marks as caught by
    nothing. Use a different file or name from the one the proof used, so the
    tester has to apply the pattern and not match an example.
  - **Complete**: the same kind of edit with every far side updated. Check it
    against every entry of the generated skill first, because one change can
    match several.
- Keep the generated skill's directory out of the copy's list of changes, so
  that it does not look like part of the change.
- Write down the missing side where the tester will not look.

## The tester's brief

A default to adapt. Give the tester:

- the generated skill's path, and the instruction to read it first
- the copy, and the question: what else has to change before each of these is
  finished?
- whether the copy is set up
- the limits, because the tester does not inherit this skill's rules: no edits
  to the copy, no commits, stop every process it starts by PID

Ask it to return:

- for each change, the files that still have to change, or none, with evidence
- `LINKS USED:` the entries of the generated skill that led there
- `OUTSIDE THE SKILL:` every other fact it had to find
- `DIFFERED:` every command or statement in the generated skill that behaved
  differently from what the skill says

## After each round

- A missing side the tester did not name means the generated skill failed. Fix
  the entry: its near side pattern was too narrow, or its wording hid the far
  side.
- A far side named for the complete change: reproduce it. When it breaks, the
  planted change was not complete. When it does not, the entry is too broad.
- Reproduce each `DIFFERED` item and fix the generated skill.
- A link the tester found alone goes in only after it is broken and seen, like
  every other link.

## When to stop

Stop when a round gets both changes right and returns nothing to fix, or after
2 rounds. A second round breaks a link in another area. Report each answer,
what the last round listed, and which areas no round touched.
