# Manual Walkthrough Template — prescribed by [§45](../agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule)

Fill one block per check. Machine pass is evidence, never a verdict; a pre-check line with no values read is CAN'T-JUDGE, not PASS.

## 1. Header

- Slice identifier: `<SLICE>`
- Pre-filled document path: <path, committed by path before the walk starts>
- Widths used: <desktop width and mobile width>
- App address: <address of the app under test, on the agent ports>
- Commit: <the commit the walk runs against>
- Log file: <path, or leave empty and the Guide creates one beside this document>

## 2. Checks

For each check:

### Check <n> — <title>

- Where to go: <route or screen>
- Before you start: <data or state that must exist>
- May be deferred: <yes | no>
- What to do and not do: <steps>
- What PASS looks like: <observable result>
- Pre-check: <PASS | FAIL | CAN'T-SCRIPT> — values read — screenshot references (desktop and mobile)
- Verdict: leave empty; the owner's verdict is recorded in the log (§45 step 3)
- Evidence: <the pre-check's screenshot or note; what the owner shows or says goes in the log>

## 3. Verdict Table

Leave the Owner verdict column empty; the owner's verdicts are recorded in the log (§45 step 3).

| Check | Pre-check | Owner verdict |
|---|---|---|
| <n> | <state> | |

## 4. Passes Carried Over

Leave empty in the first walk. In a walk after a fix, list every check that passed earlier and is left out of this walk. The owner may add any of them back (§45).

| Check | Commit the PASS was given on | Why the fix cannot affect it |
|---|---|---|
| <n> | <short hash> | <reason> |

## 5. Outcome

- If a check fails: record the failure and go on with the checks that can still give a valid result, stopping early only as §45 says. Then fix the slice, rerun automated tests and the pre-check, and request the walk again for the checks that need it (§45).
