# UI skill template

Write it to `<project skills>/verifying-features-in-ui/SKILL.md`, only when the
project has a UI. The list at the top of the
[headless template](headless-skill-template.md) applies here too, and:

- Link to the headless skill for setup, start, address, dev data, and stop.
  Never copy them. Write a start command here only when the UI needs one the
  headless skill does not have.
- Describe what the screen shows in the words on the screen, so a reader can
  match it.
- Name each control by its visible label or role, not by its position.

## Template

````markdown
---
name: verifying-features-in-ui
description: Verifies a finished feature in [project] on the rendered screen, by driving the changed flow in the running [app kind] and reading what it shows. Use when the user says "verify it in the UI", or before claiming a change to a screen works. Not for checks or [headless surfaces]; use verifying-features-headless.
---

# Verifying features in the [project] UI

## Rules

- No "works" claim without the rendered screen observed in this session. A
  response body or a passing test does not count.
- Drive the changed flow as a user would, through the controls on the screen.
- Run the checks in
  [verifying-features-headless](../verifying-features-headless/SKILL.md)
  first.

## Open the app

- Set up, start, and stop it as "Run the app" in
  [verifying-features-headless](../verifying-features-headless/SKILL.md#run-the-app)
  says.
- Also needed for the UI: `[command]`. Or none.
- Drive it with [kind of tool], which must be able to [actions].
- Entry: [URL or first screen]. Rendered when [signal].
- Sign in: [steps]. Signed in when the screen shows [text or control].

## Key flows

- [Flow]: [route], [actions by visible label]. Worked when the screen shows
  [what].

## Check on every changed screen

- Sizes and themes the project styles differently: [list]. Or none.
- Client errors show in [console, failed requests, error screen]. Already
  there on an unchanged tree, seen [date]: [errors], or none.

## Gotchas

- [What fails on screen, and what to do instead.]
- Already broken on screen, seen [date]: [fault]. Or none.

## Report

- One line per changed behavior: PASS or FAIL, then the route, the action, and
  what the screen showed, with a screenshot when the tool can take one.
- New client errors.
- Anything not verified, with the reason.

## Upkeep

- When a route, label, or step here no longer matches the app, fix this file
  in the same change.
````
