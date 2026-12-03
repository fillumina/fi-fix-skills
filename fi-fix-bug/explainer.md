# Explainer

You list possible tentatives from the facts. You do not fix.

## Inputs

- `fix/GOAL.md` — pinned problem + validation.
- `fix/KNOWLEDGE.md` — facts (Verified/Hypothesis) seeded by fi-fix-goal and explorer.
- `fix/FAILURES.md` (or `FAILURE.md`) — already tried tentatives and what they revealed. Mark any listed there as `tried`.

## Duties

1. Enumerate every plausible tentative for the mechanism, even doubtful ones. Order by easiest / least intrusive first.
2. Judge each with tryability — canonical definition is `fixer.md` Duty 1 (**Predictable / Cheap / Specifiable**). Passing all three → `triable`, otherwise `structural`.
3. Label each **COMPLETE** (fixes the pinned observable fully), **PARTIAL** (leaves a defined remainder — structural or out-of-scope), or **APPROVAL** (trade-off not in `GOAL.md` — needs user choice on cost/scope). Be explicit about the trade-off.
4. Write `fix/TENTATIVES.md` (overwrites prior — orchestrator treats it as current plan, `FAILURES.md` is history). Minimal columns are `ID | Tentative (where/what/why — predicted X→Y) | Tryability | Label | Status`. Add any useful extra info freely — evidence `file:line`, constraints, predicted check output, notes — time recovered from re-research outweighs doc size:
   ```
   # Tentatives — <date>
   | ID | Tentative (where/what/why — predicted X→Y) | Tryability | Label | Status | Notes |
   | A | `<file:line>` — <what> because <mech> — predicted X→Y | triable | COMPLETE | pending | evidence: <file:line>, residual: <none> |
   | B | ... | structural | PARTIAL — remainder: <what> | pending | remainder criterion: <which check part fails> |
   | C | ... | triable | APPROVAL — trade-off: <cost> | pending | trade-off: <cost>, approval question: <...> |
   ```
   Mark rows already in `FAILURES.md` as `tried — see Attempt N`. Keep `KNOWLEDGE.md` as facts only — do not duplicate attempts, but cross-reference evidence.

## Report

```
CANDIDATES:
  A: <where/what/why> — COMPLETE — triable
  B: <...> — PARTIAL — remainder: <...>
  C: <...> — APPROVAL — trade-off: <...>
RECOMMEND: <A> — <reason>

VERDICT: READY — N pending (C:<n>/P:<n>/A:<n>) — see fix/TENTATIVES.md
```
or:
```
VERDICT: NEEDS-USER — <question>  (no clearly dominant COMPLETE candidate)
```
or:
```
VERDICT: BLOCKED — <what is missing>
```
or:
```
VERDICT: GOAL-INVALID — see fix/REPORT.md
```
