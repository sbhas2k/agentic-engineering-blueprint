# Plan Template — prescribed by [§38](../agentic-development-bible/agentic-development-bible.md#38-m8--detailed-plan)

Fill in every field before implementation begins; leave a field blank only with a stated reason.

## 1. Identity

- Lane or slice identifier: `<LANE>`
- Objective: <one sentence>
- Route through the Change Router: <route number and the phases it skips>
- verified_at: <commit sha the plan's claims were verified against>

## 2. Scope

- In scope: <files, modules and behaviour the change reaches>
- Out of scope: <what the change deliberately does not touch>
- Dependencies: <other slices, decisions or artefacts this waits on>

## 3. Slice Breakdown

List the vertical slices in execution order; each slice is independently reviewable.

| Slice | Objective | Exact paths when known | Acceptance criterion |
|---|---|---|---|
| <n> | <what changes> | <paths> | <observable result> |

## 4. Per-Slice Detail

For each slice, state:

- Task ID and parent vertical slice
- Owned files: <the paths this slice may change>
- Proves and does not prove, as a table:

  | Proves | Does not prove |
  |---|---|
  | <what the slice's proofs show> | <what they do not show> |

- Expected files and components
- Implementation actions
- Edge and error cases
- Acceptance criteria
- Required automated tests
- Manual verification where required
- Security requirements
- Rollback considerations where relevant

## 5. Owner Rulings and Freezes

- Pre-delegated owner rulings the lane may need: <rulings>
- What freezes the lane: <conditions>

## 6. Verification Plan

- Proofs to be written before implementation: <list>
- Test command and slot: <command, machine slot>
- Manual checks owed: <list>

Fill this form in before implementing; the implementation follows the filled plan.
