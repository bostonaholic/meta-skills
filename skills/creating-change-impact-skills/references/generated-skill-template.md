# Generated skill template

Write the generated skill to
`<project skills>/checking-change-impact/SKILL.md`.

- The section order is exact. The content is a default to adapt.
- Keep the body at most 100 lines, blank lines included, and wrap them at
  about 80 characters. Write list items and command blocks, not paragraphs.
- Group links by the area of the project a person edits. When the body nears
  its cap, move an area to `references/<area>.md`, and leave in the body that
  area's paths and a link to its file, so a reader knows when to open it.
- Put links that nothing catches first in each area.
- Drop "Files to remake" when it would hold only what the project's framework
  always does, and "Outside this repository" when there is nothing outside.
- Replace every `[placeholder]` with the project's proven value. No
  placeholder survives into the generated skill.
- Write paths as they are in the project. Never cite a line number, because it
  moves.
- Add nothing a capable agent already knows. Each line is a fact about this
  project.
- Use no harness-specific frontmatter or syntax, so the skill runs in any
  agent.

## Template

````markdown
---
name: checking-change-impact
description: Lists what else breaks in [project] when a file changes and a search does not show it. Use when the user says "what could this break", or before finishing a change to [the areas below].
---

# Checking change impact in [project]

## How to use this

- List the changed files: `[version control command]`.
- Read every near side once, then follow each one that matches a changed file
  or what the change does: open the far side and run its check.
- A far side that has to change is a change too. Match it against the list
  again.
- A link marked **nothing catches it** passes every check while broken. Look
  at the far side by hand.
- The list is not complete. It holds the links proven on [date], at commit
  [commit].

## [Area]

- **[Near side path or pattern]** → `[far side path or pattern]`
  - Joined by: [the shared name, format, order, or list].
  - Caught by: `[command]`, or **nothing catches it**: [how to see it].
  - Broken at commit [commit]: [what fails today]. Only when it is.

## Files to remake

- After changing `[source]`, run `[command]`. It rewrites `[output]`.

## Outside this repository

- [Consumer], which reads [what]. Source: [where the project says so, or the
  user on date].

## Report

- One line per matching link: the far side, updated or not affected, and the
  evidence.
- Any link found during the change that is missing here.

## Upkeep

- When a change removes a link or adds one, fix this file in the same change.
- When a test or type now catches a link marked **nothing catches it**, name
  that check here.
````
