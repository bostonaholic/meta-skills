# Discovery

Where links hide in a project, and how to prove one. Placeholders in square
brackets stand for whatever this project uses.

## Where links hide

A link is two places that must agree, with nothing that forces them to. Look
for each kind the project can have:

- **Data crossing a language or process.** Field names one side writes and
  another reads: a server and its client, a service and a worker, a program
  and a script that parses its output. Types copied by hand onto both sides.
- **Names held as strings.** Jobs, events, channels, routes, templates,
  translation keys, feature flags, settings, metric names, and dispatch by a
  built-up name.
- **Case changes.** The same name spelled two ways on two sides. A search for
  one spelling misses the other.
- **Stored data.** Columns read by hand-written queries, saved values whose
  meaning lives in code, cached entries written in an old format, search
  indexes, files already on disk.
- **Lists kept in step.** An allowed set repeated in a validator, a menu, a
  type, and a doc.
- **Order and time.** Code that counts on another thing having run first, on a
  clean-up happening, or on one event per action.
- **Generated files.** Output that goes stale when its source changes, and the
  `[command]` that remakes it.
- **Build and deploy.** Paths, versions, and variables named in CI, container,
  and deploy files.
- **Defaults far away.** A shared base, wrapper, or setting that changes many
  callers that never name it.

## What version history adds

- Files in different directories that change in the same commit again and
  again. Leave out lock files, formatting sweeps, and dependency bumps.
- A commit followed soon by a fix in another place, and reverts. The fix names
  the side that was forgotten.
- History proposes a link. Only breaking it proves one. A young project's
  history may propose nothing, so read the code as well.

## Testing one candidate

1. **Search.** In the copy, search the whole project for the exact name the
   edit changes, as it is spelled on the near side. When a result shows both
   the other side and that it has to change, drop the candidate.
   - An edit that adds something has no old name to search. Search for an
     existing thing of the same kind, such as another key in the same list.
     Drop the candidate when that leads to the far side.
   - A result that shows the line but hides what goes wrong there is not
     enough to drop it.
2. **Break it.** Make the edit a person would really make on one side: rename
   the field, add the new value, change the format. Update everything the
   search finds. Leave the other side alone.
3. **Run the checks**, cheapest first: types, lint, the nearest tests, then the
   full suite when those pass. Record the first one that fails because of the
   edit, and its failing line.
4. **Look at the behavior** when every check passes. Run the far side and
   record what a user would see: an empty field, a wrong label, a job that
   never runs. A break with no visible effect is not a link.
5. **Undo the edit** and confirm the copy is unchanged before the next one.

A link can be broken in the project already. Show the failure on the unchanged
copy, then show that fixing the far side cures it. Report it as a bug too.

## What to record for each link

- The near side: the path or pattern that gets edited.
- The far side: the path or pattern that must change with it.
- What joins them, in a few words.
- What catches a break: the exact command and its failing line, or `nothing`
  and how to see the break by hand.
