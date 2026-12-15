# Generated skill template

Write the generated skill to `<project skills>/verifying-features/SKILL.md`.

- The section order is exact. The content is a default to adapt.
- Drop a section the project has no use for: a library has no "Run the app".
- Keep the body at most 100 lines, counted from the title line to the last
  line, blank lines included. Write list items and command blocks, not
  paragraphs.
- The body keeps what every verification needs: the checks, start, ready
  signal, stop, dev login, the main surface's way in, and the gotchas. A
  surface or recipe only some changes need goes in `references/<topic>.md`,
  one file per surface or topic, linked from the line it supports.
- Each mapped feature gets `references/features/<feature>.md`, at most 5 files,
  linked from the body. The body says which feature each file covers and
  nothing more about it.
- A surface that needs state carried between commands, such as a sign-in, may
  get one script in `scripts/`. Show its commands in the body.
- A command that writes a log or PID file names a path the project ignores
  and its setup does not clear.
- Replace every `[placeholder]` with the project's proven value. No
  placeholder survives into the generated skill.
- Add nothing a capable agent already knows. Each line is a fact about this
  project.
- Mark what depends on the machine or the day: run times come from one
  machine, and a known failure carries the date it was seen.
- Use no harness-specific frontmatter or syntax, and name a kind of tool
  ("a browser automation tool"), never one harness's tool, so the skill runs
  in any agent.

## Template

````markdown
---
name: verifying-features
description: Verifies a finished feature in [project] by running its checks, then driving the changed behavior in the running [app kind]. Use when the user says "verify the feature", or before claiming a change in this project works.
---

# Verifying features in [project]

## Rules

- No "works" claim without output observed in this session.
- Verify the changed behavior itself, not only that the app starts.
- Stop every process you started, by PID.
- Report a failure listed under "Known failures" as known, not as new.

## Checks

- Before the first one, once per checkout: `[setup command]`. A fresh checkout
  also needs [untracked files and toolchain versions, and where each comes
  from].
- Fastest first. Run times are from one machine, [idle or its load].
- Run the single-test form for the area you changed, then the checks CI gates
  on.

```sh
[format or lint command]        # [run time]
[type check command]            # [run time]
[test command] [one test]       # one test
[test command] [one file]       # one file
[full test command]             # [run time]
[build command]                 # [run time]
[other check CI gates on]       # [run time]
[command that runs every gate]  # [run time]
```

- Known failures on an unchanged tree, seen [date]:
  - [check]: [its failing output line], or none.

## Run the app

- Start: `[start command]`. Ready when [ready signal].
- Address: [URL or port]. When the port is taken: [how to pick another].
- Dev data: `[seed command]`. Dev login: [where the dev login comes from].
- Stop: [how], then [what to clean up].
- Outside calls: `[command]` contacts [service]; [the form that makes none].
  Or none.

## Drive the feature

- [Surface]: [the way in, as steps or one complete command].
- Changed a feature below? Read its file and drive every way in that the
  change can reach:
  - [Feature]: [features/[feature].md](references/features/[feature].md)
- Features with no file yet: [names].
- Errors show in [log path, server output, console].

## Gotchas

- [What fails, and what to do instead.]

## Report

- One line per changed behavior: PASS or FAIL, then the evidence (the command
  and its output line, the response, or what the page showed).
- Each check run, with its result.
- Anything not verified, with the reason.

## Upkeep

- When a command here fails because the project changed, fix this file in the
  same change.
- When a change adds, moves, or removes a way into a feature, fix that
  feature's file in the same change.
- Last checked in full at commit [full commit hash], on [date].
````

## Feature file template

Keep it under about 40 lines. Write it from the user's side: no source paths
except the one that shows where a way in is defined.

````markdown
# [Feature]

[What it does for the user, one sentence.]

- Needs: [data, role, or setting, and the command that provides it].

## Ways in

| Way in | Drive it | It worked when |
| --- | --- | --- |
| [link, shortcut, address, command, or API call] | [steps or one complete command] | [end state a user sees, or a stored value and how to read it] |

## Other states

- [Signed out, empty, not allowed, invalid]: [what the user sees].

## Gotchas

- [What wastes or spoils a check of this feature.]
- Looks like a fault in the app, seen [date]: [what it does]. Only when there
  is one.
````
