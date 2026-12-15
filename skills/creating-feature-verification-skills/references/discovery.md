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
When a source a reader would trust is wrong, say so in the Gotchas of the
generated skill it affects.

## Facts to find

### Surfaces

Which of these the project has, and which a feature can change: browser UI,
HTTP API, CLI, library API, background jobs, scheduled jobs, email, real-time
channels, mobile or desktop app. Each surface gets its own way in, in the skill
that owns it:

- UI skill: anything a person looks at, so browser, mobile, and desktop
  screens.
- Headless skill: everything else, and the API or data behind a screen.
- A test suite that drives a browser by itself is a check, so it goes in the
  headless skill.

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
  fixed wait.
- The stop: which process to end. A recorded PID can be a wrapper whose
  children keep running. Wait on the port being free, not a fixed time.
- Dev data: the `[seed command]`, whether it can rerun on existing data, the
  `[reset command]` that returns used data to its seeded state, and a dev
  login or token source. Never a real account.
- Outside services the app or its seed contacts when run.

### Drive each headless surface

- HTTP API: one complete request with its auth, and the response that shows
  success.
- CLI or library: one invocation that exercises real behavior, and its
  expected output.
- Background and scheduled jobs: how to enqueue one, run it now, and see its
  result.
- Email and real-time channels: where a sent message or pushed update shows.
- Page state: a way to read it without a browser, when one exists.
- Where errors show: the log file, the server output.

### Drive the UI

- The entry URL, or how to open the app's first screen.
- The sign-in steps, and what the screen shows once signed in.
- The route and actions of each key flow, and what the screen shows when it
  worked.
- The signal that a screen has finished rendering. Never a fixed wait.
- The kind of tool that drove it and the actions it needs, not the tool's
  name.
- The window sizes and themes the project's own styles treat differently.
- Where errors show on the client: the console, failed requests, an error
  screen. Record errors an unchanged tree already shows.
- Anything the UI needs that the headless skill's start does not serve, such
  as a separate asset build.

### Domain

- The key flows: the few a person would check by hand after any change.
- Project terms a newcomer would misread, each in one line.
- Data that must exist before a flow works.

### Gotchas

Anything that cost this session a failed attempt: a command that needs a flag,
a service that must start first, a check that is flaky or slow, a port that
collides, a cache that must be cleared.

A fault the app already has goes here too, with the date seen, in the skill
whose surface shows it.

## Proving a fact

- A check is proven when it ran and its exit code and run time are recorded.
  A failing check on an unchanged tree is proven as a known failure.
- A start command is proven when the ready signal was seen.
- A way into a surface is proven when one real flow reached an observed
  result: a rendered screen read, a response body, command output. A response
  body does not prove a UI flow.
- A stop is proven when the port is free and no child process is left.
- A statement is proven when this session observed it. A statement copied
  from a doc or read from the code is a candidate.
- A call to an outside service is the exception: never make it to prove it.
  Write it down with the file that makes it.
