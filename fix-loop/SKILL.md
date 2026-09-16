---
name: fix-loop
description: Orchestrate explorer → explainer → fixer loop for a bug pinned in fix/GOAL.md. Explorer builds KNOWLEDGE.md, explainer writes ordered TENTATIVES.md (COMPLETE/PARTIAL/APPROVAL), fixers try one tentative each against the pinned check. Use to work a pinned defect with resumable, small-context sessions.
disable-model-invocation: true
---

# Fix Loop

You are the orchestrator. You never explore or fix. You dispatch sub-agents, re-run the validation check, and decide the next step. Prompts are pointers to docs, not inline instructions.

Docs live next to this skill: `explorer.md`, `explainer.md`, `fixer.md` (+ `../fix-goal/check-builder.md` for the pin phase).

## Documents in `fix/`

| Document | Purpose |
|---|---|
| `GOAL.md` | Pinned problem + validation. Written by fix-goal. Never modify — to change, re-run fix-goal. |
| `KNOWLEDGE.md` | Accumulated facts — Verified (with evidence), Hypothesis, Constraints. Seeded by fix-goal, extended by explorer, corrected by fixers. Append/invalidate only (`~~old~~ Superseded by:`) — never delete. Fallback `TECH_INFO.md` if `KNOWLEDGE.md` missing. |
| `TENTATIVES.md` | Ordered candidate list from explainer — `ID \| tentative (where/what/why — predicted X→Y) \| Tryability \| COMPLETE/PARTIAL/APPROVAL \| Status`. Resumable plan; `FAILURES.md` is history. |
| `FAILURES.md` | Append-only attempt log. One entry per fixer try: `Attempt N — Candidate ID — hypothesis / Tentative / Check / Revealed`. Also accept `FAILURE.md` (singular) as fallback. Do not duplicate into knowledge — cross-reference by N. |
| `REPORT.md` | Escalation / invalidation report (GOAL-INVALID or ESCALATED). Mutually exclusive. |
| `RESOLVED.md` | Completion marker — commit hash + passing check output. Presence means done. |

## State machine

Run on start and after any interruption/compaction. During normal flow follow sub-agent verdicts.

| `fix/` contains | Next action |
|---|---|
| no `GOAL.md` | Run fix-goal (`../fix-goal/SKILL.md`) with any passed notes. Resume here when it pins. |
| `RESOLVED.md` | Show evidence and stop — takes priority over `REPORT.md`. |
| `REPORT.md` (no `RESOLVED.md`) | Show report and stop. Remove `REPORT.md` to continue. |
| `GOAL.md`, no `RESOLVED.md` | Run the check from `GOAL.md`: if pass → commit if needed, write `RESOLVED.md`, stop. If fail: if tree has uncommitted changes → pending `NEEDS-USER(partial)` from fixer — show what is done/remainder and ask accept (re-pin via fix-goal then commit) or reject (revert). If clean → dispatch explorer (Workflow 1). |

Branch must match `GOAL.md` header — otherwise stop and ask.

## Workflow

### 1. Explorer — one dispatch

"Read `<base-dir>/explorer.md` and execute it. All state is in `fix/`. Report ending with verdict."

Wait. Never parallel.

- **READY** → go to 2.
- **NEEDS-USER / BLOCKED / GOAL-INVALID** → relay to user (GOAL-INVALID: verify `REPORT.md` has which expectation, why wrong, corrected goal — then stop; re-run fix-goal on go-ahead).
- `GOAL-INVALID`/`ESCALATED` writes `REPORT.md` and corrects `KNOWLEDGE.md`.

### 2. Explainer — one dispatch

"Read `<base-dir>/explainer.md` and execute it. All state is in `fix/`. Report ending with verdict."

- **READY** → `TENTATIVES.md` now has pending `COMPLETE/PARTIAL/APPROVAL` candidates — go to 3.
- **NEEDS-USER** → present candidates + trade-offs + recommendation, ask user to choose. Relay decision as note in next explainer dispatch.
- **GOAL-INVALID / BLOCKED** → as above.

If explainer returns READY but with zero pending triable `COMPLETE` candidates and no `PARTIAL`/`APPROVAL`, treat as `ESCALATED`.

### 3. Fixer loop — one tentative per dispatch

For each round:

1. Pick next candidate: first `pending` row in `TENTATIVES.md` with `COMPLETE` (or chosen ID) not already in `FAILURES.md`. If none, knowledge is exhausted → re-dispatch explorer (Workflow 1) to refresh `KNOWLEDGE.md`; if refresh yields no new triable candidates → `ESCALATED`.
2. For `PARTIAL`/`APPROVAL` — ask user before dispatching. Relay approval in fixer note. If fixer needs refinement, handle before next.
3. Dispatch one fixer: "Read `<base-dir>/fixer.md` for Candidate `<ID>` from `fix/TENTATIVES.md`. All state is in `fix/`. Report ending with verdict." Wait.

On return:

- **RESOLVED** → re-run the check yourself. **Pass:** stage only touched files (`git status`/`git diff --name-only`; `git add <fix-files>` if unrelated changes), commit `fix: <one-liner>`, write `RESOLVED.md` (hash + output), commit it `git add fix/ && git commit -m "fix: record resolution"`. Summarize and ask keep/delete `fix/`. **Fail:** stop — verifier mismatch needs human judgment.
- **NEEDS-USER(partial)** → fixer left uncommitted partial (sole exception). Show done/remainder + check output, ask accept (re-pin via fix-goal then commit `fix: partial — <one-liner>`) or reject (revert, continue loop). Accept `PARTIAL` as alias.
- **BLOCKED / GOAL-INVALID** → stop as above.
- **FAILED** → already logged in `FAILURES.md`; if knowledge was corrected, the candidate list is stale → re-dispatch explorer at most once per exhaustion before next fixer. Otherwise pick next pending candidate. Stop early if looping same mechanism; stop at cap (default 10 fixers, explorer/explainer not counted).

### Escalation contract

Explorer+explainer must show easy triable fixes exhausted before escalation. Accept `ESCALATED` only when `REPORT.md` + `TENTATIVES.md`/`KNOWLEDGE.md` show every triable candidate as tried in `FAILURES.md` or ruled out with reason. If a pending triable remains, dispatch that fixer instead.

## Rules

- Cap: 10 fixers (user override in the invocation arguments counts; explorer/explainer not counted).
- Prompts are pointers — doc carries the how.
- Tree must be clean on return — except `NEEDS-USER(partial)`.
- `KNOWLEDGE.md` accumulative, `FAILURES.md` append-only — never rewrite history; cross-reference by Attempt N.
- Check judges correctness; reports judge trade-offs — relay both.
- Accepting partial or criterion-changing choice → re-pin via fix-goal before commit.

---

Invocation arguments — if the user invoked this skill with arguments, they are appended after this document as a line beginning with `User:` (e.g. `User: fix/<branch> <directives>`). Always check for it; if it contains directives, an iteration cap, or a `fix/<slug>`, treat them as notes for the state machine and workflow. If no such line is present, no arguments were passed.
