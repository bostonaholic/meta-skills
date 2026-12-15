# Updating an existing verification skill

Use this when the project already has a verification skill. Its facts go stale
as the project changes, and a stale fact costs a later agent more than a
missing one.

Edit only the skill's own directory. Keep its name, its layout, and what a
person wrote. Its body keeps the line limit from the
[generated skill template](generated-skill-template.md): when it is full, move
detail to a reference file.

Before the first command, read every command the skill lists, the setup, seed,
and check scripts, and the code behind each mapped way in, for calls to outside
services. A skill that lists a command does not make it safe to run. The main
file's rule on outside services applies to each one. Copy the development data
somewhere safe, and put it back at the end.

## Steps

1. **Find the starting commit.** Use the one the skill records as last checked
   in full. With none recorded, use the last commit that changed the skill, and
   say so.
2. **Run every command in it** as written, before changing anything. Fix each
   stale one from the project's current files, as
   [discovery](discovery.md) says.
3. **Compare the map with the code.**
   - List the features the project has today, as [discovery](discovery.md)
     says. Do this even when nothing changed since the starting commit: the
     last check may have missed one. Compare the list with the map's files and
     with its "Features with no file yet" line, and correct that line.
   - Read what changed since the starting commit in the places that define ways
     in: routes, menus, commands, shortcuts, links in messages.
   - Write down each feature with no file, each file with no feature, each way
     in the map lacks, and each one that is gone. Name the source file that
     shows it.
   - A skill with no feature files gets them now, from the
     [generated skill template](generated-skill-template.md).
4. **Drive every mapped feature** through every way in, the unchanged ones too.
   A change elsewhere can break a feature nobody touched.
5. **Decide which side is wrong** when the app and the map disagree:
   - The change was intended: the code, its tests, or a commit message says so.
     Fix the map.
   - Nothing says it was intended: the app may be broken. Leave the map as it
     is, and report what the map says, what the app does, and the commit that
     changed it. Never edit the map to match a bug.
   - The way in works by hand and the written steps no longer drive it: fix the
     steps.
6. **Add what is missing**, up to 5 feature files in total. When the map is
   full, replace a file only when the user agrees. List the rest under
   "Features with no file yet".
7. **Record the commit** that was checked, and the date, only when steps 2 to 4
   covered everything. A way in that cannot be driven outside production, or
   without reaching an outside service, and is marked `[not run]` with that
   reason, counts as covered. Otherwise leave
   the old one and say what was skipped.

Then go on with step 6 of the main procedure. In step 7, one tester round is
enough, on a feature whose file changed.

## Report

Add to the main report:

- the starting commit and the commit checked
- each fact fixed, with the reason
- each feature file added, changed, or removed
- each place where the app looks broken, apart from the map fixes
