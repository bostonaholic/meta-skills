# Updating an existing verification skill

Use this when the project already has a skill that runs a model checker, a
verifier, or a prover on its code. A model that no longer matches the code can
keep passing. That pass looks like proof and is not.

Edit only the model, the harness, and the skill. Keep the skill's own name,
layout, and what a person wrote.

## Steps

1. **Collect**, for each check the skill runs: the promise, the files covered,
   the command, the bounds, and the commit it was last confirmed at. With no
   commit recorded, use the last commit that changed the verification files,
   and say so.
2. **Run every check as it is** and record the results, before changing
   anything. Also run the skill's other commands. When a command stops at its
   first failure, rerun it so that every check gives a result. A stale model
   can fail first and hide a second problem, so explain a failure only after
   step 5.
3. **Read every change** to covered files since that commit. Look too for
   covered code that moved to another file, and for new code that changes the
   same state. Judge each change by the code and the model, never by its
   commit message alone, which can be wrong. Read the callers of each changed
   function too: they show what the change does to the rest. Put each in one
   group:
   - *No effect*: nothing the model describes changed.
   - *Model is out of date*: a step was split, joined, added, removed, or
     reordered, a step has a different result, or a value has a new range. The
     wording of every promise still holds.
   - *Promise changed on purpose*: the wording of a promise no longer holds,
     and a doc, a test, or the commit message says that this is intended. Cite
     it.
   - *Promise may be broken*: the behavior changed and nothing says that the
     promise did.
4. **Update the model from the code.** Finish the update before running the
   check, so that the result does not shape it. Change the promise only for
   the third group, and record the old wording, the new wording, and the
   evidence.
5. **Run the checks again.**
   - Pass: break the changed code in a separate copy, carry the break into the
     model by the code map, and see the check fail. A check whose covered code
     did not change needs no new break.
   - Fail: replay the steps against the code. A step the code cannot take
     means that the model is wrong. When it can take them all, it is a bug:
     name the commit that brought it in. The bug can hide whether the rest of
     the update is right, so fix it in a separate copy and run every check
     there. When the model was also updated for another change, break that
     change there too.
   - When the project has a separate step that compares the code with the
     model, such as a test that walks the model's steps through the code, prove
     the bug with a model of the code as it is, in a separate copy. In the
     project, keep the model at the promised behavior on that step, so that
     the comparison fails and names the bug until the code is fixed.
6. **Update the skill**: files covered, map, commands, bounds, expected
   output, and the confirmed commit. Record a bug as a known failure: the
   date, the failing line, the steps in the code's names, and the commit. Say
   that the fix removes it. Leave the confirmed commit alone for a bug and for
   a check that could not be finished. When several checks share one confirmed
   commit, any of them holds it back. The confirmed commit must hold the code
   that was checked, so with uncommitted changes to covered files, leave it
   and say what to set it to.
7. **Replay the skill** in a new shell, every command as written.

## Report

One outcome for each check. A check that is a bug and also got a model update
is **bug, model also updated**:

- **in step**: no change altered what the model describes, and it passes
- **updated**: the model now matches the code, and it passes
- **bug**: the code breaks the promise, shown with a model that matches it
- **blocked**: could not be finished, with the reason, and which half ran when
  the model and the code are checked by separate commands

With each: the commits read, what changed in the model and why, the break used
to see it fail when one was needed, and behavior changes and new code that
nothing covers.
