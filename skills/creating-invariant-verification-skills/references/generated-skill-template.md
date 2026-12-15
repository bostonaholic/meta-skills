# Generated skill template

Write the generated skill to `<project skills>/verifying-invariants/SKILL.md`.

- The section order is exact. The content is a default to adapt.
- Keep the body at most 100 lines, blank lines included. Write list items and
  command blocks, not paragraphs. Detail goes in a reference file, linked from
  the line it supports.
- One promise per skill run. A second promise added later gets its own
  sections in the same file, or its own reference file when the body is full.
- Replace every `[placeholder]` with the project's proven value. No
  placeholder survives into the generated skill.
- The description names the covered files, so an agent changing one of them
  loads the skill.
- Explain the tool's output in plain words. The reader does not know the tool.
- Covered files include the ones that pin the language or library version the
  promise rests on.
- With a harness on the real code there is no model to keep in step. The code
  map then links each step the check prints, and each fake, to the code behind
  it, and says which lines keep the promise. The lines about updating the model
  are dropped.
- With a known finding, add `references/known-findings.md`: the exact lines the
  check prints for each one, its steps in the code's names, and what the check
  printed for the fixed copy. A later change is judged by whether it adds a
  line that is not there.
- Use no harness-specific frontmatter or syntax, so the skill runs in any
  agent.

## Template

````markdown
---
name: verifying-invariants
description: Checks that [promise, in a few words] in [project]. Use when the user says "verify the invariants", or after changing [covered files].
---

# Verifying invariants in [project]

## The promise

- [One sentence a user would understand.]
- When it breaks: [the harm, one sentence].
- Status on [date]: holds, or broken in [n] known ways, listed in
  [known findings](references/known-findings.md).

## Does my change need this

```sh
[command that lists changes to the covered files since the confirmed commit]
```

- Confirmed at commit [full commit hash]. No output means nothing to do.
- New code that changes [the state the promise is about] also needs it, even
  in a file the command does not list. Find it: `[search command]`.

## Run the check

```sh
[check command]   # [run time]
```

- Needs: [tool and version], from `[install command]`. Version: `[command]`.
- Pass: [the line it prints, with the number of cases].
- Fail: [the line it prints, and how to read the steps below it].
- Cannot judge: [the line it prints]. This is not a pass.

## When it fails

1. Compare the failing lines with the known findings. One that is not listed
   is new.
2. Follow its steps in the code, using the map below.
3. The code cannot take one of the steps: the check is wrong. Fix the check.
4. The code can take every step: it is a bug. Report the steps in the code's
   names. Never change the promise or the check to get a pass.

## Code map

| In the model | In the code | What it does |
| --- | --- | --- |
| [step or value] | `[path]`, `[function]` | [one line] |

## After changing covered code

1. Read the change, then update each row of the map it touches, and the model
   to match. Work from the code, before running the check.
2. Run the check.
3. See it fail: [the break to make, described by its effect, with one example
   edit], which adds [the failing line]. Undo the break and run the check
   again.
4. Once the checked code is committed and no new way to fail is left, set the
   confirmed commit to that commit, in a later commit.

## Scope

- Covers: [bounds, such as how many requests and how many retries].
- Assumes: [what the model takes as given, and where that comes from].
- Leaves out: [what a pass does not say].
````
