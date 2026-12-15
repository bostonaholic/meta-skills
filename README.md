# meta skills

Skills for creating skills. Each one runs inside a project and writes a skill
specific to that project, so an agent stops spending tokens rediscovering the
project's commands, ports, and domain on every task.

| Skill                                                                                            | Say                                      | Writes                                                                                                       |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [creating-feature-verification-skills](skills/creating-feature-verification-skills/SKILL.md)     | "create a feature verification skill"    | `verifying-features`: the project's proven checks, how to start and drive its app, its key flows.            |
| [creating-invariant-verification-skills](skills/creating-invariant-verification-skills/SKILL.md) | "create an invariant verification skill" | `verifying-invariants`: one costly promise the code makes, the command that checks it, and when to rerun it. |
