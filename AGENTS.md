# meta-skills

Skills that create project-specific skills. Each skill here runs inside some
other project and writes a skill for that project.

## Layout

| Path                                | Purpose                                     |
| ----------------------------------- | ------------------------------------------- |
| `skills/<name>/SKILL.md`            | Entrypoint: frontmatter plus the procedure. |
| `skills/<name>/references/`         | Files only this skill reads.                |
| `skills/<name>/agents/openai.yaml`  | Codex display name and default prompt.      |
| `.claude-plugin/plugin.json`        | Claude Code plugin manifest.                |

## Rules for every skill here

1. **Generic.** A skill here names no language, framework, or tool. It uses
   placeholders such as `[test command]` and `[manifest file]`. A named
   technology biases every project the skill runs in toward it.
2. **The generated skill is specific.** It names the project's real commands,
   paths, and tools, and holds only facts about that project.
3. **Proven output.** A skill here writes a command into a generated skill
   only after running it and seeing the result.
4. **Agent-agnostic.** A skill is `SKILL.md`, `references/`, `scripts/`, and
   `agents/openai.yaml`. No hooks and no harness-specific frontmatter or
   substitutions, in the skill or in what it generates.
5. **Short.** `name` starts with a gerund. `description` is at most 300
   characters, third person, with a `Use when the user says "<phrase>"`
   clause. The `SKILL.md` body is at most 100 lines, as list items. Detail
   goes in `references/`, each file linked from `SKILL.md`.
6. **Fresh-context subagents.** A step that starts a subagent says to start it
   with fresh context, never a fork of the parent conversation.

## Verification

```sh
claude plugin validate . --strict
```

Then run the changed skill in a throwaway clone of a real project and read
what it generates.
