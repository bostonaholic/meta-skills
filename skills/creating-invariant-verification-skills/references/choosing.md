# Choosing the promise and the tool

Placeholders in square brackets stand for whatever this project uses.

## The promise

A promise is something the code must never let happen, or must always keep
true. A good one is all three:

- **Costly.** Breaking it loses money or data, leaks access, or leaves
  something stuck with nobody told.
- **Hard to test.** It breaks only in a rare order of steps, on a rare input,
  or when something stops halfway.
- **Really made.** The code, a doc, a test name, or a past fix shows that
  somebody relies on it. Do not invent one.

Where to look:

- two requests, jobs, or processes that read a value and then write it
- retries, timeouts, and work that can run twice
- a status that may move only in certain ways
- several writes that have to happen together, and what a crash between them
  leaves
- permission checks that happen before or after the thing they guard
- parsing, arithmetic on sizes or money, and code that skips the language's
  safety checks

Pick the most costly, not the easiest. Before building anything, read the
storage and framework code the promise rests on. When a database constraint
forces the whole promise and no edit to the project's code can get around it,
a check is worthless: record that and take the next one. When an ordinary edit
could remove what forces it, the check is worth having. For a promise the user
named, build the check and say what forces it today.

State the promise in one sentence a user would understand, and the harm in
another.

## The tool

Let the question pick the kind of tool:

| Question | Kind of tool |
| --- | --- |
| Can these steps happen in a bad order, in code that can be run and paused? | A harness that runs the real code and pauses it at each step, through every order |
| The same, in code that cannot be run that way | A model checker, on a small model of the steps |
| Does this function hold for every input up to a size? | A verifier that runs on the code itself |
| Does the real code hold for every answer the outside world can give? | A harness that fakes those answers and walks every combination of them |
| Does it hold at every size, with no bound? | A proof |
| None of those can run here | Random inputs or random step orders against the real code |

- The last row is testing, not proof. Call it that in the generated skill, and
  say how many cases it tried.
- For a small set of steps, a script in the project's own language that walks
  every order of them is a model checker. It needs no installation, and it
  says how many states it visited.
- Prefer, in order: a tool the project already uses, one already on this
  machine, one the project's developers can install with one command.
- Pin the version. Record the command that prints it.
- Keep a run short enough that an agent will run it on every relevant change:
  under a minute where possible. Lower the bounds before dropping a step, and
  say what the bounds are. Broken code can take far longer to check than
  working code, so time the planted break too.

## Checking a harness against the code

- It runs the project's real code. It fakes only what is outside: network,
  clock, other processes, and storage the promise does not depend on. When the
  promise rests on how the storage behaves, use the real storage engine, with
  the project's production settings, on a throwaway database.
- List every form each outside answer can take, and include it: good, bad,
  empty, missing, late, several at once in each order, and different the second
  time it is asked. A large case count does not show that a form is missing.
- Start also from data that is already stored, including rows that older code
  could have written under other rules.
- Decide what counts as a break from a source other than the code under check.
  A list copied from the code hides whatever the code's own list lacks.
- Give it a third result, `cannot judge`, with its own exit code: the code
  used an outside call that the harness does not fake, or did no work at all.
  Neither is a pass.

## Checking a model against the code

- List each place the code changes the state the promise is about. Search for
  every one. Each is a step in the model or is named under what is not
  covered.
- Split a step wherever another request can get in between: between a read and
  a write, between two transactions, before and after an outside call.
- Model what the storage really does at the project's isolation level, as
  seen in its configuration. Do not assume the strongest one.
- Include the step where the process stops halfway, when the code can be
  stopped there.
- Count the states or cases checked. A very small count means that the model
  cannot move.
