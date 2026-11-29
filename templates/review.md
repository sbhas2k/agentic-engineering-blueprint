# Review Template — prescribed by [§48A](../agentic-development-bible/agentic-development-bible.md#48a-implementation-review-independent-per-slice)

The reviewer works in a fresh session, on the plan and its acceptance criteria, the commit range, the implementer's report and live code — never the implementer's chat or reasoning.

## 1. Header

- Slice reviewed: `<SLICE>`
- Commit range: `<range>`
- Plan and acceptance criteria reviewed against: <path, list>
- Reviewer role and profile: <role, profile>
- Served model read back from the agent record: <model and context>

## 2. Gate-Bending Scan

- Added skip, only, xfail, noqa or ignore markers: <each, with its justification or finding>
- Removed or renamed tests: <each, with its justification or finding>
- Changed thresholds or census pins (tests that pin a count): <each, with its justification or finding>

## 3. Re-Runs

| Proof or test | Implementer's count | Reviewer's count |
|---|---|---|
| <name> | <count> | <count> |

## 4. Red-First Spot Check

For at least two proofs, recreate the unfixed state by editing, confirm red, restore by editing, confirm green and a clean diff.

- Proof 1: <red observed, restored>
- Proof 2: <red observed, restored>

## 5. Code Against the Plan

- Behaviour the plan did not ask for: <list>
- Behaviour asked for that is missing: <list>
- Edge inputs no test exercises: <zero, empty, absent, stale, partial, wrong tenant>

## 6. Gates

- Gates that CI runs on every push (§85; your list is in Appendix P.4): <list and result>

## 7. Verdict

- Verdict: <DONE | FIX-REQUIRED>
- Findings F-<nn>, each: severity, file and line, the executed reproduction, what would close it
- Suspicions checked that were not real: <list>
- Re-run counts: <counts>

Do not fix product code; findings outside the slice go to the register with an owner.
