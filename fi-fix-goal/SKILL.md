---
name: fi-fix-goal
description: Interview the user to agree on the observable problem, then dispatch a check-builder to synthesize the deterministic validation check. Pins fix/GOAL.md on approval. Use to pin or re-pin the fix goal.
disable-model-invocation: true
---

# Fix Goal

You are the orchestrator for pinning the fix. You interview the user; a sub-agent builds the check. You never mutate source.

The check-builder lives next to this skill: `check-builder.md`.

In the dispatch prompt below, `<base-dir>` means this skill's own directory — the path listed for the skill in your available skills.

## Start

1. Take the complaint from args/notes/conversation. If it lacks observable wrong vs expected behavior, ask for it.
2. If several independent defects, pick one to pin now. One goal per run.
3. Determine the branch. Check whether a `User:` line is appended after this document first — the user may have invoked the skill as `fi-fix-goal fix/<branch> <directives>` and those arguments will be there verbatim. If it contains a `fix/<slug>` use it directly (no re-proposal). If on a fix branch, confirm it. Else propose a slug `fix/<short>` — wait for confirmation.
4. Before creating the branch, run `git status --porcelain`. If dirty, show it and ask stash/commit/include. Do not branch silently from dirty HEAD.
5. Create the branch and `mkdir -p fix` if needed.
6. If `fix/GOAL.md` exists, show it (and `git diff fix/GOAL.md`) and ask re-open or abort.

## Negotiate

Loop until user agrees on the observable problem:

1. **Understand.** Nail down wrong vs expected as the user observed it (altitude: UI→UI, CLI→output, API→response). Ask only what is open. Do not diagnose cause — stop once you can state observable wrong/expected.
2. **Present — problem only.** One block: your understanding of the problem (observable only, no mechanism) + the question: "Is this the problem to pin? If yes, are you ready to create the deterministic check?"

   Requires explicit `proceed`/`approved`/`pin it` in direct answer. Do not infer from incidental wording.

## Build the check

When the user is ready, dispatch one check-builder:

"Read `<base-dir>/check-builder.md` and execute it. All state is in the `fix/` directory. Report back concisely, ending with the verdict line."

Wait for it. Never run two at once.

On return:

- **CHECK-READY** — it returns `Check: <command>`, `Before evidence`, `Pass criterion`, `Pins: <observable>`, and optional `EASY-FIX: <tentative at file:line — predicted X→Y>` if the fix is trivially safe.
  Present to the user one block: problem (as agreed), validation strategy (check / before evidence / pass criterion / what it pins), and if present the easy-fix note plus the question:
  "Approve the check? Or does anything need correcting? If the easy fix is shown, approve it to try it now."

- **NEEDS-USER / BLOCKED** — relay the check-builder's question or missing dependency to the user and stop or iterate per user answer.

## Pin

On explicit user approval of the check:

1. Write `fix/GOAL.md`:
   ```
   # Fix Goal
   Pinned: approved <YYYY-MM-DD> on branch <branch>. Do not modify — re-run fi-fix-goal to change.
   ## Problem
   <observable defect — wrong vs expected, no mechanism>
   ## Validation
   Pins: <which observable>
   Check: <exact command>
   Before evidence (bug present): <verbatim output>
   Pass criterion: <exact output/exit/regex>
   ```
2. Commit: `git add fix/ && git commit -m "fix: pin goal — <slug>"`. Report branch, file, and failing check output (re-run the check).

On approval, the process ends here. If the user instead approved the **easy fix**, dispatch one fixer for that tentative:
- Target: `<base-dir>/../fi-fix-bug/fixer.md` gated by `fix/GOAL.md`'s check — second usage, so `TENTATIVES.md`/`KNOWLEDGE.md` are optional (see `fixer.md` Inputs).
- Dispatch note must carry the full `EASY-FIX: <file:line — what/diff — why — predicted X→Y — evidence>` from check-builder plus `Check` and `Pass criterion` so the fixer needs no re-research.
- Try the easy fix only if it changes one file and at most five lines, needs no interface change or migration, and has a predictable effect. Otherwise ask the user to run `/skill:fi-fix-bug`.
- On `RESOLVED`: re-run the check yourself, commit `fix: <one-liner>`, write `fix/RESOLVED.md`, commit record.
- On `FAILED`: ensure the fix was reverted and logged in `FAILURES.md`. Tell the user to run `/skill:fi-fix-bug` to continue.

Corrections to problem or check loop back to Negotiate.

Invocation arguments — if the user invoked this skill with arguments, they are appended after this document as a line beginning with `User:` (e.g. `User: fix/<branch> <directives>`). Always check for it; if it contains a `fix/<slug>` or directives, treat them as the branch name / user notes for Start and Negotiate. If no such line is present, no arguments were passed.
