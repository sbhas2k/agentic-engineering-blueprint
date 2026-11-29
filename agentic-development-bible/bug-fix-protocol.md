# PART 1 — THE BUG-FIX STEPS

A defect is fixed through the same loop as any change, with the proof first. [traces: §43, §44]
This page is a companion to the [Bible](agentic-development-bible.md); if you are new to the method, read [start-small.md](start-small.md) first. [new in the public edition]
Use Part 1 for an ordinary defect; use Part 2 only when the defect is live in production, users are affected and it cannot wait for the normal cycle. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Step 1 — Route the change

Route the change (the three routes are defined in [§0](agentic-development-bible.md#change-router): route 1 is trivial or low risk, route 2 is a normal feature that fits the existing architecture, route 3 is a new module, a major revamp, an architecture change or security-critical work): a small bug with a known cause is route 1; otherwise route 2, or route 3 where §0 puts it; a money, lifecycle, tenancy or immutable-column lane (one unit of work) makes the Challenger (an independent reviewer who challenges the plan, in a fresh session) mandatory on route 2. [traces: §0, §92]

## Step 2 — Find the root cause

Find the root cause in live code, not in a comment or a doc about other code, and ask whether the environment changed under correct code. [traces: §48B, §3.1, §0A]

## Step 3 — Check the evidence

Before the finding is reported or the fix is called proven ([§47A](agentic-development-bible.md#47a-evidence-rules)): is it reachable, is the instrument (whatever you check with: a test, a log, a query) connected, is it confirmed with a different instrument, is the state read back. [traces: §47A]

## Step 4 — Reproduce it as a failing proof

Reproduce it as a proof that fails on the unchanged code, using a separate test author when the bug is subtle or costly. [traces: §44]

## Step 5 — Confidence check

Run a confidence check of at least 0.90 on routes 2 and 3 (the orchestrator, the agent that plans and hands out the work, scores five weighted checks before each slice: duplicate, architecture, root cause, docs verified and blast radius; see [§48B](agentic-development-bible.md#48b-confidence-gate)). [traces: §48B]

## Step 6 — Make the smallest change

Make the smallest change, and run targeted validation after grepping for every spelling the fix replaces. [traces: §42, §46]

## Step 7 — Escalate if the plan is wrong

If the fix shows the plan or the architecture is wrong, stop and escalate; an unruled decision is a FREEZE (the lane stops and reports `frozen` with the question, and other lanes carry on; see [§47](agentic-development-bible.md#47-failure--escalation-loop)). [traces: §47]

## Step 8 — Commit in order

Commit in this order: tests red, then corrections, then fix, then report, by path (naming the files, with `git commit -m <message> -- <paths>`; add any new file first with `git add <paths>`) and with no rewrite (no `--amend`, `reset` or `rebase`; see [§49](agentic-development-bible.md#49-commit)). [traces: §44, §49]

## Step 9 — Independent review

On routes 2 and 3, review independently ([§48A](agentic-development-bible.md#48a-implementation-review-independent-per-slice)): light tier (the review every slice gets, in a fresh session), or Challenger-grade (by the designated Challenger or a fresh Auditor session) for money, tenancy, authorisation, immutable data, lifecycle or the test harness. [traces: §48A]

## Step 10 — Manual verification

Verify manually where automation cannot prove the behaviour. [traces: §45]

## Step 11 — Findings outside the bug

A finding outside the bug gets a register entry (an entry in the register, see [register-specification.md](register-specification.md)), not a fix. [traces: §87]

## Step 12 — Rollback considerations

Carry rollback considerations in the plan. [traces: §38, §64]

## Step 13 — Durable docs and the lane report

Update the durable docs (docs meant to stay true, such as a README or a module doc) only if behaviour changed, and write the lane report (the record of one lane's work, see [templates/lane-report.md](../templates/lane-report.md)). [traces: §0, §42, §50]

# PART 2 — THE HOTFIX SECTION

## Declare and scope

A hotfix is a defect that is live in production, with user impact, that cannot wait for the normal cycle. [new in the public edition]
The owner declares a hotfix; the orchestrator may propose one with evidence, but cannot declare it. [new in the public edition]
State the route and the phases skipped: a small known-cause defect is route 1; otherwise route 2, or route 3 where §0 puts it. [traces: §0, §92]
What may be compressed: research artifacts and architecture ceremony, as on route 1. [traces: §0]
On a hotfix, the §48B confidence gate may become a short written check. [new in the public edition]
On a route-2 lane touching money, tenancy, immutable data or lifecycle state, the pre-implementation Challenger of §0 is skipped and recorded as a skipped phase; the Challenger-grade review of the fix is owed as §48A already requires, and its questions include the root cause shown in live code and the blast radius. [new in the public edition]
What may never be skipped on a hotfix: the failing proof, the independent review, the pre-commit gates, a rollback path, the register entry (one for the hotfix itself, recording the defect and anything it defers or owes) and the lesson capture. [new in the public edition]
## Fix and review

Find the root cause in live code, and ask what changed in the environment. [traces: §48B, §0A]
Check reachability, a connected instrument, a different instrument, and read the state back. [traces: §47A]
Reproduce the defect as a proof that fails on the unchanged code before fixing it. [traces: §44]
Make the minimal diff: only what the failing proof needs; any refactor or adjacent fix becomes a register entry for the normal cycle. [traces: §42, §87]
Review in a fresh session: light tier by default; Challenger-grade for money, tenancy, authorisation, immutable data, lifecycle state or the test harness. [traces: §48A]
A route-1 bug fix that is not a hotfix has no independent review unless the risk check of §0 calls for one. [traces: §0]
A hotfix is the exception: it always has an independent review, on any route, because the review is on the never-skip list above. [new in the public edition]
Run the pre-commit gates (the checks run before each commit), then commit by path in the order tests red, corrections, fix, report. [traces: §85, §49, §44]
## Deploy and verify

Name the rollback path before deploying. [traces: §38, §64]
A hotfix deploys through the same promotion path as any release, never around it. [new in the public edition]
The owner's go triggers the push. [traces: §85]
A hotfix touching money, tenancy, lifecycle or security owes the fresh-Auditor release audit after deploy rather than before. [new in the public edition]
The owed audit is carried by an open register entry of its own until it is done; prose in a closed entry carries nothing. [traces: §87]
Verify after deploy: run the post-deployment smoke test and read back the state the fix changed. [traces: §77, §47A]
Manual verification under §45 is still owed before the hotfix lane closes; where it cannot precede the deploy, the owner says so and the check follows the post-deploy read-back. [new in the public edition]
## Close the lane, and if the fix fails

The hotfix lane does not close until the post-hoc obligations (the duties that follow the deploy) are done: the full run of the tests and the pre-commit gates, the [§75](agentic-development-bible.md#75-fresh-auditor-final-session) release audit where one is owed, the register entry, a lesson in a governed doc (the Bible, its companions, a module doc or `DESIGN.md`), the reflection checklist of §48 in the lane report (owed on any route for a hotfix), and a normal-cycle follow-up for anything deferred. [new in the public edition]
If the fix itself fails in production, the owner, or the person who holds the promotion path ([Appendix P.5](agentic-development-bible.md#p5-promotion), who triggers each step), rolls back first and diagnoses second; an agent proposes the rollback with the evidence and never executes it. [new in the public edition]
Then return to the normal loop for the diagnosis: escalate if the plan or architecture is wrong. [traces: §47]

# AN EXAMPLE

```text
# the commit order of a bug fix; a new file is added by path first
git add tests/test_limiter.py
git commit -m "test: red proof for the bug" -- tests/test_limiter.py
git commit -m "fix: the smallest change" -- src/limiter.py
git add docs/work/reports/limiter_fix_report.md
git commit -m "report: lane report" -- docs/work/reports/limiter_fix_report.md
```

For the full bug-to-closed walk of one invented bug, from the dispatch prompt to the register entry, see Example 2 in [worked-example.md](worked-example.md#example-2--fix-a-bug-a-request-with-no-api-key-crashes-the-limiter). [new in the public edition]
