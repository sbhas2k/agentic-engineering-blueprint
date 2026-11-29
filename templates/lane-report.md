# Lane Report Template — prescribed by [§42](../agentic-development-bible/agentic-development-bible.md#42-when-to-implement), [§50](../agentic-development-bible/agentic-development-bible.md#50-implementation-checkpoint)

Keep this report current at every slice close; point at retained output files, never paste full code or logs.

## 1. Summary

- Lane or slice identifier: `<LANE>`
- Completed slices and task IDs: <list>
- Current slice: <identifier>
- Scored confidence block (§48B): <the scored block, pasted from the dispatch>

## 2. Proof Execution

Record each test run and verification transcript.

| Run | Command | Slot | Counts | Output file |
|---|---|---|---|---|
| <n> | <command> | <machine slot> | <pass/fail counts> | <path> |

## 3. Files Changed

- Files changed: <paths>
- Tests changed: <paths>

## 4. Acceptance Criteria

| Criterion | Evidence |
|---|---|
| <criterion> | <command and observed output, or owner verdict> |

## 5. Decisions

- Decisions taken in this lane: <decision and reason>

## 6. Manual Verification Status

- Manual verification owed or passed: <status per check>

## 7. Review Verdicts

| Slice | Verdict | Commit hashes |
|---|---|---|
| <n> | <DONE or FIX-REQUIRED> | <short hashes> |

## 8. Deviations and Known Defects

- Deviations from the route: <what the route said, what was done instead, why, what it cost>
- Known defects: <list or none>

## 9. Reflection Checklist

Items apply where applicable; every unchecked box carries a reason or a register id. Route 1 is exempt from this checklist (§48).

- [ ] scope completed — nothing beyond it
- [ ] every acceptance criterion has evidence (command + observed output, or owner verdict)
- [ ] every proof was observed red before the fix (slices with behavioural proofs)
- [ ] targeted validation ran through the slot chooser; counts recorded
- [ ] pre-commit gates ran after staging new files (§85) (commits touching backend or CI config)
- [ ] required manual verification passed (§45)
- [ ] architecture and DESIGN.md followed where relevant
- [ ] findings outside the lane registered, not fixed (§87)
- [ ] this lane left no stray files of its own; no foreign files in the commit (other lanes' untracked files are not this lane's to clear)
- [ ] no hidden TODO required for correctness
- [ ] lessons captured in a governed doc (§92)

## 10. Next Action

- Next action: <one line>
