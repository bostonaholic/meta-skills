# Headless skill template

Write it to `<project skills>/verifying-features-headless/SKILL.md`. The first
list also applies to the [UI template](ui-skill-template.md).

- The section order is exact. The content is a default to adapt.
- Drop a section the project has no use for: a library has no "Run the app".
  Drop every mention of the UI skill when the project has no UI.
- Keep the body at most 100 lines, counted from the title line to the last
  line, blank lines included. Write list items and command blocks, not
  paragraphs.
- The body keeps what every verification needs: the checks, start, ready
  signal, stop, dev login, the main surface's way in, and the gotchas. A
  surface or recipe only some changes need goes in `references/<topic>.md`,
  one file per surface or topic, linked from the line it supports.
- Meet the line cap by moving lines there, never by dropping a proven fact.
  Outside calls stay in the body.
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
name: verifying-features-headless
description: Verifies a finished feature in [project] with commands alone, by running its checks, then driving the changed behavior through [headless surfaces]. Use when the user says "verify the feature", or before claiming a change in this project works. Not for screens; use verifying-features-in-ui.
---

# Verifying features headless in [project]

## Rules

- No "works" claim without output observed in this session.
- Verify the changed behavior itself, not only that the app starts.
- When the change alters a screen, also follow
  [verifying-features-in-ui](../verifying-features-in-ui/SKILL.md).
- Stop every process you started, by PID.
- Report a failure listed under "Known failures" as known, not as new.

## Checks

- Fastest first. Run times are from one idle machine.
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

- Setup, once per checkout: `[setup command]`. A fresh checkout also needs
  [untracked files and where each comes from].
- Start: `[start command]`. Ready when [ready signal].
- Address: [URL or port]. When the port is taken: [how to pick another].
- Dev data: `[seed command]`. Reset: `[reset command]`. Dev login: [where the
  dev login comes from].
- Stop: [how], then [what to clean up].
- Outside calls: `[command]` contacts [service]; [the form that makes none].
  Or none.

## Drive the feature

- [Surface]: [the way in, as steps or one complete command].
- Key flows to recheck after any change: [flow, with its route or command].
- Errors show in [log path, server output].

## Gotchas

- [What fails, and what to do instead.]
- Already broken in the app, seen [date]: [fault]. Or none.

## Report

- One line per changed behavior: PASS or FAIL, then the evidence (the command
  and its output line, or the response).
- Each check run, with its result.
- Anything not verified, with the reason.

## Upkeep

- When a command here fails because the project changed, fix this file in the
  same change.
````
