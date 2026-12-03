---
name: fi-fix-merge
description: Squash a resolved fix into one local commit on main, without its fix records.
disable-model-invocation: true
---

# Land a resolved fix on main

1. Start on the `fix/<slug>` branch to land. If the user names a branch, it must be the current one. Require a clean worktree and index, no Git operation in progress, and a local `main` branch that does not already track a root `fix` path. If any of these checks fail, stop before switching branches.
2. Require `fix/GOAL.md` and `fix/RESOLVED.md` to be tracked at `HEAD`. Check that the branch named in `fix/GOAL.md` matches the current branch. Record the current commit, then run the pinned check and apply its stated pass criterion. Continue only if it passes and the same branch and commit are still checked out with a clean worktree and index.
3. Run `git switch --no-overwrite-ignore main`, then `git merge --squash --no-overwrite-ignore <verified-commit>` using the commit from step 2. Run the merge only if the switch succeeds. On any failure, report what happened and leave the Git state as it is for inspection.
4. Run `git diff --cached --quiet -- ':(top,literal)fix'`. Exit 0 means no fix records are staged. On exit 1, remove only those records with `git restore --source=HEAD --staged --worktree -- ':(top,literal)fix'`, then rerun the diff command and require exit 0. Stop and report any other result or failed restore.
5. Run `git diff --cached --quiet`. On exit 0, report that there is nothing to commit. On exit 1, write a message that describes the fix and run `git commit -m "<message>"`. Stop on any other result or failed commit and leave the Git state as it is for inspection. After success, report the commit on `main`. Leave the source branch and its records intact. Do not push or delete the branch.
