# Fix Skills

Agent skills for fixing a bug that was reported in prose, without guessing at the cause.

## The problem it solves

A defect arrives as a sentence - "saving sometimes loses the last edit" - and the temptation is to find a plausible cause and fix it. That risks fixing the wrong thing, or something that looks right and is never proven either way, and it leaves no evidence for the next person.

These skills separate three things that are usually tangled together: **what "fixed" means**, **what the mechanism actually is**, and **what change to make**. The first is pinned before any code is touched; the second is explored read-only; only then does anything get edited, and every attempt is judged by a check that was written from the observation, not from a guess at the cause.

## The skills

| Skill | What it does |
|---|---|
| `fix-goal` | Interviews you to agree on the observable problem (wrong vs expected, no mechanism), dispatches a check-builder to synthesize a deterministic validation check, and pins it in `fix/GOAL.md`. Also the only way to re-pin. |
| `fix-loop` | Works a pinned goal: explorer → explainer → fixer, one tentative per round, until the check passes or the candidates are exhausted. |

The two are siblings and reference each other by relative path, so they must be installed together.

## How it works

All state lives in a `fix/` directory in the target repository:

| Document | Purpose |
|---|---|
| `GOAL.md` | The pinned problem and its validation. Written by `fix-goal`, never modified - re-run `fix-goal` to change it. |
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
- **The goal is frozen.** Accepting a partial fix or changing the pass criterion forces a re-pin through `fix-goal`, so "fixed" cannot be redefined to fit the change that was made.

Guards: ten fixer dispatches by default (overridable when invoking), a branch that must match `GOAL.md`, a tree that must be clean on return except for the one partial-work exception, and an escalation that is only accepted once every triable candidate has been tried or ruled out with a reason.

## Install

These skills are user-only (`disable-model-invocation: true`): they stay out of the model's prompt and are invoked deliberately.

```sh
for s in ~/Code/Skills/fix-skills/fix-*/; do
  ln -sfn "$s" ~/.agents/skills/"$(basename "$s")"
done
```

## Use

```
/skill:fix-goal "saving sometimes loses the last edit"
/skill:fix-loop
```

`fix-goal` pins the goal and stops; `fix-loop` works it. `fix-loop` runs `fix-goal` itself if no goal is pinned yet.

## Relation to the plan skills

`fix/GOAL.md` is not something you keep: `plan-merge-squash` lands the branch on `main` while leaving `fix/` and `plan/` out of it entirely. A fix branch is the evidence for the fix, not part of the product.