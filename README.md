# Fix Skills

Agent skills for fixing a bug that was reported in prose, without guessing at the cause.

## The problem it solves

A defect arrives as a sentence - "saving sometimes loses the last edit" - and the temptation is to find a plausible cause and fix it. That risks fixing the wrong thing, or something that looks right and is never proven either way, and it leaves no evidence for the next person.

These skills separate three things that are usually tangled together: **what "fixed" means**, **what the mechanism actually is**, and **what change to make**. The first is pinned before any code is touched; the second is explored read-only; only then does anything get edited, and every attempt is judged by a check that was written from the observation, not from a guess at the cause.

## The skills

| Skill | What it does |
|---|---|
| `fi-fix-help` | Explains the workflow and suggests the next command without running it. |
| `fi-fix-goal` | Interviews you to agree on the observable problem (wrong vs expected, no mechanism), dispatches a check-builder to synthesize a deterministic validation check, and pins it in `fix/GOAL.md`. Also the only way to re-pin. |
| `fi-fix-bug` | Works a pinned goal: explorer → explainer → fixer, one tentative per round, until the check passes or the candidates are exhausted. |
| `fi-fix-merge` | Reruns the pinned check and commits the resolved fix on `main`, leaving `fix/` on the fix branch. |

Install the skills together. `fi-fix-goal` shares the fixer instructions with `fi-fix-bug`; `fi-fix-merge` uses Git directly.

## How it works

All state lives in a `fix/` directory in the target repository:

| Document | Purpose |
|---|---|
| `GOAL.md` | The pinned problem and its validation. Written by `fi-fix-goal`, never modified - re-run `fi-fix-goal` to change it. |
| `KNOWLEDGE.md` | Facts: Verified (with evidence), Hypothesis, Constraints. Append and invalidate, never rewrite. |
| `TENTATIVES.md` | The ordered candidate list, each labelled COMPLETE, PARTIAL (with its remainder) or APPROVAL (a trade-off needing your call). |
| `FAILURES.md` | Append-only log of attempts: what was tried, and what it revealed. |
| `REPORT.md` | Escalation or invalidation, when the pinned goal itself turns out to be wrong. |
| `RESOLVED.md` | Completion marker: the commit and the passing check. |

The loop runs three roles, one dispatch at a time, never in parallel:

- **explorer** traces the mechanism read-only and records evidence as `file:line` or command output;
- **explainer** enumerates every plausible tentative, easiest and least intrusive first, and judges each for tryability;
- **fixer** tries exactly one, makes the minimal revertible change, and runs the pinned check - leaving it if it passes, reverting clean and logging the attempt if it does not.

Then the orchestrator re-runs the check itself before recording success, and commits only the files the fix touched.

## What makes it trustworthy

- **The check is written before the fix**, from the observed behaviour at your altitude (UI→UI, CLI→output, API→response) rather than from an internals hypothesis, so the target cannot quietly drift to fit the code.
- **It is verified, not argued.** The orchestrator re-runs the check after a fixer claims success.
- **History is append-only.** Failed attempts and corrected facts are kept as evidence, which is what shapes the next round and what prevents re-trying the same thing.
- **It is resumable.** Every run re-reads `fix/` and picks up where it stopped, so it survives compaction and interruption.
- **The goal is frozen.** Accepting a partial fix or changing the pass criterion forces a re-pin through `fi-fix-goal`, so "fixed" cannot be redefined to fit the change that was made.

Guards: ten fixer dispatches by default (overridable when invoking), a branch that must match `GOAL.md`, a tree that must be clean on return except for the one partial-work exception, and an escalation that is only accepted once every triable candidate has been tried or ruled out with a reason.

## Requirements

- A coding agent that supports user-invoked skills, can run shell commands, and can delegate work to other agents.
- Git and a repository where you can create branches and commits. To land a fix, you also need a local `main` branch.
- The tools your project needs to run its validation check.

## Install

1. Ask your coding agent to install the four `fi-fix-*` skill directories from this repository into its skills directory.
2. Or copy the four directories there yourself. For Pi, use `~/.agents/skills/`.

Keep the directories side by side and copy their full contents, not just the `SKILL.md` files. All four skills are user-only: run them by name when you need them.

## Use

```
/skill:fi-fix-goal "saving sometimes loses the last edit"
/skill:fi-fix-bug
```

Run `/skill:fi-fix-help` for a guide. Invoke each step yourself: `fi-fix-goal` pins the goal and stops; `fi-fix-bug` works it.

## Land a resolved fix

From the resolved fix branch, with a clean worktree, run `/skill:fi-fix-merge`. It reruns the check from `fix/GOAL.md` and creates one local commit on `main` without `fix/`. If the squash hits conflicts, it stops without committing and leaves the conflicts for you to resolve. The source branch keeps its history and fix records. The skill does not push.