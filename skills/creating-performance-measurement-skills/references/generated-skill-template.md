# Generated skill template

Write the generated skill to
`<project skills>/measuring-performance/SKILL.md`.

- The section order is exact. The content is a default to adapt.
- Drop a section the project has no use for.
- Keep the body at most 100 lines, blank lines included. Write list items and
  command blocks, not paragraphs. Detail that one path needs goes in
  `references/<path name>.md`, linked from that path's line. Profiling can
  move to `references/finding-the-limiter.md`, linked from the body.
- A measurement script goes in `scripts/`. Show its full command in the body.
- Replace every `[placeholder]` with the project's proven value. No
  placeholder survives into the generated skill.
- Add nothing a capable agent already knows. Each line is a fact about this
  project.
- Every number carries the machine and the date it was measured on. A later
  agent on another machine measures the baseline again before comparing.
- Use no harness-specific frontmatter or syntax, so the skill runs in any
  agent.

## Template

````markdown
---
name: measuring-performance
description: Measures how fast [project]'s [paths] run, and compares two versions. Use when the user says "measure performance", or before claiming a change in this project is faster or slower.
---

# Measuring performance in [project]

## Rules

- A difference counts only when it is larger than the variation listed for that
  path in two of three comparisons, in the same direction. Restart both sides
  before each comparison.
- Compare two versions by measuring both now. Never compare a new run with a
  number written here.
- Run against a local, disposable copy only.

## Paths

| Path | What is timed | Baseline | Variation | Limited by |
| --- | --- | --- | --- | --- |
| [path] | [from what to what] | [median, unit, samples] | [largest same-version difference, %] | [cost and its source line] |

- Measured on [machine, core count] on [date], at commit [commit].
- Targets: [target and where the project states it], or none stated.

## Set up

- Production settings: `[command that builds and starts it that way]`. It is
  running that way when [line or response that shows it].
- Cannot match locally: [setting, and what it changes about the number].
- Data: `[command that makes the data]` ([run time]), giving [size], because
  [where the size came from]. Check it: `[count command]`.
- Stop and clean up: `[commands]`.

## Measure one version

```sh
[measurement command]
```

- Good output: [the line with samples, failures, completed work, and timing].
- It failed when [failure count or exit code].

## Compare two versions

```sh
[commands that prepare both copies, then alternate them]
```

- Uncommitted edits reach the copy by `[command]`. Check that the copy holds
  the change: `[command]`.
- Read the result as: [which line, and how to compare it with the variation].

## Find what limits it

- `[profiler command]`, in its own run. The top cost shows at [where].

## Gotchas

- [What makes the number wrong here, and what to do instead.]

## Report

- Verdict first: faster, slower, or no measurable difference.
- Both medians with unit, runs per side, range, failures, and the limiter.
- The change as a share of the whole path, when only part of it was measured.

## Upkeep

- When a command here fails because the project changed, fix this file in the
  same change.
````
