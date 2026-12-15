# Discovery

What to find in the project, where to look, and how to prove each fact.
Placeholders in square brackets stand for whatever this project uses.

## Sources, in the order to try them

1. Agent instruction files and existing project skills.
2. CI configuration. Its commands run on every change.
3. The task runner or `[manifest file]` scripts.
4. Container, process manager, and dev environment configuration.
5. README and other docs.

The order says what to try first, never what to believe. Any source can be
stale, and several can agree and all be wrong. Only a proven result counts.
When a source a reader would trust is wrong, say so in the generated skill's
Gotchas.

## Facts to find

### Surfaces

Which of these the project has, and which a feature can change: browser UI,
HTTP API, CLI, library API, background jobs, scheduled jobs, email, real-time
channels, mobile or desktop app. Each surface in the generated skill gets its
own way in.

### Setup

- The `[setup command]` that takes a fresh checkout to runnable.
- Toolchain version files, and whether this machine's version manager
  resolves them.
- What a fresh checkout or a second working copy lacks: untracked env files,
  local credentials, installed dependencies, a created or migrated database.
  Record where each comes from.
- Tracked files that setup rewrites, and how to restore them.
- Required services and how to tell each is up.
- Outside services that setup, the seed, a check, or the running app
  contacts, package sources aside. Find them by reading those scripts before
  the first run. Record the form of each command that makes no such call.

### Checks

For format, lint, types, tests, build, security scans, and any other check CI
gates on, each that the project configures:

- The exact command, and its run time on this machine.
- The form that runs one file and one test. An agent verifying one feature
  runs that, not the whole suite.
- Which checks CI gates on, and the one command that runs every gate, when
  the project has one.
- The order: fastest first.
- What a check leaves behind that breaks the next one.

### Run the app

- The `[start command]`, the port or address it really serves on, and how to
  pick another port when that one is taken.
- When several start commands work, lead with the one that starts and stops
  as one process and still serves every surface. The others go in a
  reference file.
- The ready signal: a log line, a health route, or a port answering. Never a
  fixed wait. When one command starts several processes, wait for each of them.
- The stop: which process to end. A recorded PID can be a wrapper whose
  children keep running. Wait on the port being free, not a fixed time.
- Dev data: the `[seed command]`, whether it can rerun after the features have
  been driven and left their own data behind, and a dev login or token source.
  Never a real account.
- Outside services the app or its seed contacts when run.

### Drive each surface

- Browser UI: the entry URL, the sign-in steps, the routes of the key flows,
  and the signal that a page has finished rendering. Record the kind of tool
  that drove it and the actions it needs, not the tool's name. Also record a
  way to read page state without a browser, when one exists. When a way in
  fails in the browser and works without it, try it again with the browser
  tool's default options before calling it a fault in the app.
- HTTP API: one complete request with its auth, and the response that shows
  success.
- CLI or library: one invocation that exercises real behavior, and its
  expected output.
- Background and scheduled jobs: how to enqueue one, run it now, and see its
  result.
- Email and real-time channels: where a sent message or pushed update shows.
- Where errors show: the log file, the server output, the browser console.

### Features

- Every feature a user can name, from the routes, menus, commands, and docs.
  Write down the whole list.
- The ones to map, at most 5: those a person would check by hand after any
  change, and those with more than one way in.
- For each mapped feature, every way a user reaches it: a link, a button, a
  keyboard shortcut, a direct address, a command, an API call, a message that
  links to it. Plain HTTP requests to the app's own pages count when it has no
  public API. Search the code for each one. Proof through one way in says
  nothing about the others.
- For each way in: the steps that drive it, and the end state that shows the
  feature worked. An end state is something a user sees or a stored value read
  back, not a success message alone.
- The states where it behaves differently: signed out, empty, not allowed,
  invalid input.

### Domain

- Project terms a newcomer would misread, each in one line.
- Data that must exist before a flow works.

### Gotchas

Anything that cost this session a failed attempt: a command that needs a flag,
a service that must start first, a check that is flaky or slow, a port that
collides, a cache that must be cleared.

## Proving a fact

- A check is proven when it ran and its exit code and run time are recorded.
  A failing check on an unchanged tree is proven as a known failure.
- A start command is proven when the ready signal was seen.
- A way into a surface is proven when one real flow reached an observed
  result: a rendered page read, a response body, command output.
- A way into a feature is proven when this session drove it and read the end
  state. One that was read in the code and not driven is `[not run]`.
- A stop is proven when the port is free and no child process is left.
- A statement is proven when this session observed it. A statement copied
  from a doc or read from the code is a candidate.
