---
name: fi-fix-help
description: Explain the fix workflow and suggest the next command.
disable-model-invocation: true
---

# Fix skills quick guide

If the user says where they left off, suggest one next command and explain why. Otherwise, show the sequence below. Give advice only; leave running each command to the user.

1. **Define the fix.** Run `/skill:fi-fix-goal "what went wrong"`. Agree on what happened, what should happen, and a check that shows the difference. The skill records the approved goal and check in `fix/GOAL.md` on the fix branch.
2. **Work the fix.** Unless the goal step already resolved the bug, run `/skill:fi-fix-bug` on the fix branch. It investigates, tries one change at a time, and reruns the pinned check before recording success in `fix/RESOLVED.md`. Run it again on the same branch to resume after an interruption. If the goal or pass criterion needs to change, run `/skill:fi-fix-goal` again before resuming.
3. **Land the fix when ready.** From the resolved fix branch with a clean worktree, run `/skill:fi-fix-merge`. It reruns the check and creates one local commit on `main` without `fix/`. It stops on conflicts and does not push. The fix records stay on the source branch.
