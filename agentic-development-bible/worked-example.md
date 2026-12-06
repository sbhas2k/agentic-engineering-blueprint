# Illustrative — invented toy domain; not taken from any real project

# Worked Examples: a rate limit, then a bug fix

The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

# Example 1 — Add a rate limit to a small notes API

This example walks one invented lane (a unit of work that ends in a mergeable state) end to end so that a reader can watch the method's phases take their turns on a small change. [traces: §0, §43]

## Who does what

| Part | Role | Who | What it produces |
|---|---|---|---|
| 1. Plan | Builder | an agent session | the plan file |
| 2. Challenge | Challenger | a fresh agent session (a new agent that has not seen the earlier conversation) | dispositions and a reproduction |
| 3. Proofs red, 4. Implement | Implementer | an agent session | the tests, the fix, the commits |
| 5. Review | Reviewer | a fresh agent session | a verdict: DONE or FIX-REQUIRED |
| 6. Close | Implementer, then the owner (you) | an agent session, then you | the lane report; your decision to go on |

### Model tier for each role

| Part | Role | Model tier (Appendix E) |
|---|---|---|
| 1. Plan | Builder | Tier 1 (reasons and writes) or Tier 2 |
| 2. Challenge | Challenger | Tier 2 (attacks and judges), the designated Challenger model |
| 3. Proofs red, 4. Implement | Implementer | Tier 1 |
| 5. Review | Reviewer | Tier 2, in a fresh session; a different model family is preferred |
| 6. Close | Implementer, then the owner (you) | Tier 1, then you |

The tiers come from [Appendix E](agentic-development-bible.md#appendix-e) and which model fills each tier is a project value in [Appendix P](agentic-development-bible.md#appendix-p--project-values), so a model is swapped by editing that list and not the rules. [traces: Appendix E, Appendix P, §82]

### Example only: Claude and ChatGPT models (replace as models change)

| Role | Tier | Claude only | ChatGPT only | Mixed (Claude and ChatGPT) |
|---|---|---|---|---|
| Builder | Tier 1 | Opus 5.5 | GPT 5.4 | Opus 5.5 |
| Challenger | Tier 2 | Fable 5.2, in a fresh session (using a thinking mode is your choice) | GPT 5.4, in a fresh session (the reasoning level is your choice) | GPT 5.4, in a fresh session (the reasoning level is your choice) |
| Implementer | Tier 1 | Opus 5.5 | GPT 5.4 | Opus 5.5 |
| Reviewer | Tier 2 | Opus 5.5 in a fresh session under a different profile (a separate role entry with its own role prompt) | GPT 5.4 in a fresh session under a different profile (a separate role entry with its own role prompt) | GPT 5.4, in a fresh session |

## 1. Plan — route the change and open the slice

State the route and the phases it skips before any work starts. [traces: §0]
Route this change as a normal feature: it fits the existing architecture and touches no money, lifecycle, tenancy or immutable data. [traces: §0]
Keep the Challenger because uncertainty about the design matters here: the change adds a shared boundary that every notes endpoint will pass through. [traces: §0, §34]
Record the objective and its acceptance criteria in the lane plan. [traces: §38]
Decompose the objective into task 1.1 as the first vertical slice (one coherent deliverable inside the lane). [traces: §37, §38]
Carry the rollback considerations in the plan before implementation begins. [traces: §38]

```text
docs/work/plans/rate-limit_plan.md
  route: 2 (normal feature); skips: research, builder brainstorm, architecture
  objective: stop one caller from flooding the notes API
  Slice 1 — task 1.1: add a fixed-window limiter to the notes API
    (3 requests per 60 seconds per caller; a window is a fixed stretch of time with its own count)
  exempt: local callers
  key: client address
  acceptance: over-limit requests receive HTTP-429; under-limit requests pass unchanged
  rollback: remove the limiter from notes.py; there is no data to migrate
```

## 2. Challenge — the adversarial contract

Dispatch one fresh Challenger session narrowed to the plan. [traces: §34]
The Challenger returns structured dispositions: RETAIN (keep the plan as it is), CHANGE (alter it) and REJECT (drop the idea). [traces: §34]

| Finding | Disposition | Evidence |
|---|---|---|
| finding 1 | RETAIN | The limit (3 requests) and the window (60 seconds) are right for the notes API. |
| finding 2 | CHANGE | The plan keys the limiter by client address; behind the proxy every caller shares one address, so one caller can exhaust the limit for all. |
| finding 3 | REJECT | The plan exempts local callers from the limit; dropped, because the limit applies to everyone. |

The challenge report carries an executed reproduction for finding 2, shown here; it ran against the unchanged API, where the planned limiter does not yet exist, and prints the address the API sees for two callers who arrive through the same proxy. [traces: §34, §47A]

```text
# docs/work/brainstorm/bucket_key_check.py
from notes import handle

# two different callers; both arrive through the same proxy
a = {"remote_addr": "proxy-1", "api_key": "key-A", "time": 0}
b = {"remote_addr": "proxy-1", "api_key": "key-B", "time": 0}
handle(a); handle(b)
print('caller A -> client address seen by the API:', a["remote_addr"])
print('caller B -> client address seen by the API:', b["remote_addr"])
print('same key for two callers:', a["remote_addr"] == b["remote_addr"])

$ python docs/work/brainstorm/bucket_key_check.py
caller A -> client address seen by the API: proxy-1
caller B -> client address seen by the API: proxy-1
same key for two callers: True
```

The reproduction demonstrates that the planned key is the same for two callers behind the proxy, and the contract requires each finding to carry its command and observed output. [traces: §34]
Finding 2 is CHANGE, so the plan is amended to key the limiter by the caller's api key instead of the client address. [traces: §34]
The challenge also records a list of suspicions that turned out not to be defects, so nobody investigates them twice. [traces: §34]

On route 2, readiness is scored before the implement slice, and 0.90 or higher is needed to proceed. [traces: §0, §48B]

```text
# scored by the dispatching orchestrator before implementation (written for this page)
duplicate     0.25 x 1  the toy notes API has no limiter yet
architecture  0.25 x 1  N/A: this toy has no architecture or module document yet
root cause    0.20 x 1  N/A: a new feature, with no defect to explain
docs verified 0.15 x 1  N/A: the slice relies on no library behaviour
blast radius  0.15 x 1  notes.py and test_limiter.py, both owned by the slice
total 1.00
```

## 3. Proofs Red — write the proof before the fix

Write the failing proof before changing application code. [traces: §44]

```text
# test_limiter.py
import unittest
from notes import handle

def req(key, t):
    return {"remote_addr": "proxy-1", "api_key": key, "time": t}

class LimiterTest(unittest.TestCase):
    def test_over_limit_gets_429(self):
        statuses = [handle(req("over", t)) for t in (0, 1, 2, 3)]
        self.assertEqual(statuses, [200, 200, 200, 429])

    def test_one_caller_cannot_use_up_another(self):
        for t in (0, 1, 2, 3):
            handle(req("A", t))
        self.assertEqual(handle(req("B", 4)), 200)
        self.assertEqual(handle(req("A", 5)), 429)
```

Run the proof suite and observe it red on the unchanged notes API. [traces: §44]

```text
$ python -m unittest test_limiter        (output trimmed to the failing assertions)
FF
FAIL: test_one_caller_cannot_use_up_another
AssertionError: 200 != 429
FAIL: test_over_limit_gets_429
AssertionError: Lists differ: [200, 200, 200, 200] != [200, 200, 200, 429]
Ran 2 tests
FAILED (failures=2)
```

## 4. Implement — the smallest complete change

Apply the smallest complete change that turns the proof green. [traces: §42, §43]

```text
# notes.py
LIMIT, WINDOW = 3, 60
_seen = {}   # api_key -> (window_start, count)

def handle(request):
    key = request["api_key"]
    start, count = _seen.get(key, (request["time"], 0))
    if request["time"] - start > WINDOW:      # a new window begins
        start, count = request["time"], 0
    if count >= LIMIT:
        return 429
    _seen[key] = (start, count + 1)
    return 200
```

Run targeted validation and record the counts (for example, 2 passed, 0 failed). [traces: §46]

```text
$ python -m unittest test_limiter
..
Ran 2 tests
OK
```

Commit in the order tests red, corrections, fix, report (the report is committed in part 6). [traces: §44, §49]

## 5. Review — independent, then a fix round

Submit the slice to a reviewer in a fresh session. [traces: §48A, §11]
The first review round returns the verdict FIX-REQUIRED with one finding about the window boundary: a request at exactly 60 seconds is still counted in the old window. [traces: §48A]
Reproduce the finding as a proof that fails on the unchanged code, then make the minimal fix. [traces: §44, §48A]

```text
# test_limiter.py  (new proof)
    def test_new_window_starts_at_exactly_60_seconds(self):
        for t in (0, 1, 2):
            handle(req("C", t))
        self.assertEqual(handle(req("C", 60)), 200)

$ python -m unittest test_limiter        (output trimmed)
F..
FAIL: test_new_window_starts_at_exactly_60_seconds
AssertionError: 429 != 200
Ran 3 tests
FAILED (failures=1)

# notes.py  (the minimal fix: one character)
-    if request["time"] - start > WINDOW:
+    if request["time"] - start >= WINDOW:

$ python -m unittest test_limiter
...
Ran 3 tests
OK
```

The reviewer re-reviews only the fix commits and returns the verdict DONE. [traces: §48A]

## 6. Close — the lane report

Commit by path with a descriptive message (`git commit -m "message" -- path1 path2`, after `git add path` for a new file) and record the short hash <sha> in the lane report. [traces: §49]
Write the lane report with the completed slice, the counts and the review verdict. [traces: §50]
Carry the reflection checklist in the lane report (see [templates/lane-report.md](../templates/lane-report.md)) before closing the lane. [traces: §48]
Record any finding outside the slice in the register (the list of what is owed, see [register-specification.md](register-specification.md)) rather than fixing it here. [traces: §87]
The last step of route 2 is to update the module document. [traces: §0]

```text
# docs/modules/notes/notes.md, only the line added is shown (written for this page)
Each api_key may make 3 requests in 60 seconds; the next one in that window gets 429.
```

# Example 2 — Fix a bug: a request with no API key crashes the limiter

This example takes one bug in the toy notes API that Example 1 builds, from your first prompt to the closed lane. [new in the public edition]
The prompts and the agent replies are written for this page, while the test output comes from running the toy code in a scratch repository, and each commit hash is shown as a placeholder. [new in the public edition]
Nothing here runs by itself: you start the work with a prompt, and the agent follows the method because the prompt tells it to read the rules. [new in the public edition]
In this walk you send every prompt yourself; where an orchestrator agent runs the lane, it sends the later prompts and brings you its questions. [new in the public edition]

## Workflow at a glance

```text
You send the prompts and give the verdicts. [n] is the step number.

Round 1
-------

  [1] You
      bug + prompt 1 → session 1 (orchestrator)
          ↓
  [2-5] Session 1
      route → cause → register any other problem found → plan → score
      → one question to you
      files: ord_s2_plan.md, ORD.md (the register)
          ↓
  [6] You
      reply with your ruling → session 1 records it in the plan
      then prompt 2 → session 2 (implementer)
          ↓
  [7-8] Session 2
      failing proofs → fix
      screen bug: screen step A (browser tests fail), B (fix until they pass)
          ↓
  [9] Manual check needed?
      ├─ no                → [10]
      └─ yes (screen bug)  → C pre-checker → D Guide → E your verdict
                              FAIL: implementer fixes → pre-check again
                                    → you verify again
                              checks pass: → [10]
          ↓
  [10] Session 2
      report → commits
      files: ord_s2_report.md, ord_s2_tests.txt
          ↓
  [11] You
      prompt 3 → session 3 (reviewer)
          ↓
  [12] Session 3
      re-runs the proofs
      puts the unfixed code back by editing → tests fail
      restores the fix by editing → tests pass, no leftover change
      file: ord_s2_review.md
          ↓
      verdict?
          ├─ DONE            → [16]
          └─ FIX-REQUIRED    → [13]

Fix round
---------

  [13] You
      your decision, if one is needed + prompt 4 → session 2 (same session)
          ↓
  [14] Session 2
      failing proof → plan correction → fix → report → commits
          ↓
  [15a] You
      prompt 5 → session 3
          ↓
  [15b] Session 3
      reviews only the fix commits and re-runs the proofs
          ↓
      verdict?
          ├─ DONE            → [16]
          └─ FIX-REQUIRED    → repeat [13] to [15b], at most three rounds

  Instead of a fourth round: escalation
      session 2 stops, records the evidence and a proposed next step
      in its report; the question comes to you; it resumes after approval

  If you stop while a finding is still open
      session 2 records a deviation in its report
      session 1 opens a register entry for the finding
      the slice is NOT complete

Close
-----

  [16] You
      prompt 6 → session 2: closes the lane report, updates the module document
          ↓
      prompt 7 → session 1: writes session_handoff_<date>.md
          ↓
      you decide on the push
```

## Who does what in the bug fix

| Step | Who | What happens |
|---|---|---|
| Before you start | **You** | copy `agentic-development-bible/` and `templates/` into your repository |
| 1 | **You** | report the bug and send prompt 1 |
| 2 to 5 | Agent, session 1 (orchestrator) | route, cause, plan, score, then stop with a question |
| 6 | **You** | reply to session 1, which records your ruling; then send prompt 2 in a new session |
| 7 to 10 | Agent, session 2 (implementer) | failing proofs, fix, tests, report, commits |
| 11 | **You** | send prompt 3 in another new session |
| 12 | Agent, session 3 (reviewer) | review, round 1: here the verdict is FIX-REQUIRED |
| 13 | **You** | only if the verdict is FIX-REQUIRED (steps 13 to 15): send the finding back to session 2 (prompt 4) |
| 14 | Agent, session 2 | failing proof, plan correction, fix, report, commits |
| 15 | **You**, then the session 3 agent | send prompt 5; review, round 2: DONE |
| 16 | **You**, then the session 2 and session 1 agents | close the lane and write the handoff; you decide on the push |

To follow along, start a scratch repository with the code and tests as Example 1 leaves them, saved as `notes.py` and `test_limiter.py` at its root, and create the `docs/` folders that the steps name. [new in the public edition]
Keep the first comment line of each file, because the line numbers on this page count it, make sure `notes.py` has the one-character fix from part 5, and start `docs/modules/notes/notes.md` with the line from part 6. [new in the public edition]

## Step 1 — You: report the bug and send prompt 1

```text
# prompt 1: send this to a new agent session
ORD-S2 · Orchestrator — a request with no API key crashes the notes API

Follow the Agentic Development Bible in agentic-development-bible/agentic-development-bible.md
and the steps in agentic-development-bible/bug-fix-protocol.md. Read section 0 and the bug-fix steps before you act.

The bug:
  A client sent a request without an api_key. The notes API crashed instead of answering.
  Code: notes.py. Tests: test_limiter.py. I do not know the cause.

Phase: analyze, then plan. Do not change any code.
Output path: docs/work/plans/ord_s2_plan.md

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: docs/work/reports/ord_s2_report.md
  Commit by path per green slice.
  No push.
  No amend, reset, rebase, push --force or checkout --; never stash.

State the route and the skipped phases first. If a decision is not already ruled, stop and ask me.
```

## Step 2 — Agent: choose the route

State the route and the skipped phases before work starts. [traces: §0]

```text
ORD-S2 · route 2
why: the cause was not known when the bug was reported (bug-fix-protocol.md, step 1)
skipped: research and Challenger (no money, lifecycle, tenancy or immutable column; attended run)
```

The Challenger is not mandatory here, because the lane touches no money, lifecycle, tenancy or immutable column and the run is attended. [traces: §0]

## Step 3 — Agent: find the cause and check the evidence

Find the root cause in live code, not in a comment or a document about other code. [traces: §48B]

```text
# notes.py, the live line
    key = request["api_key"]
```

Before a finding is reported, check that it is reachable, that the instrument is connected, confirm it with a different instrument, and read changed state back. [traces: §47A]

```python
# repro.py: the agent calls the entry point directly, outside the test suite
import notes

def show(label, request):
    try:
        print(label, '->', notes.handle(request))
    except Exception as e:
        print(label, '->', type(e).__name__, e)

show('no api_key     ', {'time': 0})
show('empty api_key  ', {'api_key': '', 'time': 0})
show('list as api_key', {'api_key': ['a'], 'time': 0})
print('counters held:', notes._seen)
```

```text
$ python repro.py
no api_key      -> KeyError 'api_key'
empty api_key   -> 200
list as api_key -> TypeError cannot use 'list' as a dict key (unhashable type: 'list')
counters held: {'': (0, 1)}
```

| Check | Evidence |
|---|---|
| Reachable | the `handle` function is the entry point, and the call above reaches the failing line |
| Instrument connected | the existing tests import the same `handle` from `notes.py`: 3 passed |
| Different instrument | `repro.py`, a script outside the test suite |
| State read back | the empty key created a counter: `{'': (0, 1)}` |

```text
# the report named one fault; the agent also finds that an empty key is accepted, and that
# a key that is not text gets past this line and crashes on the next one
# while reading the code, the agent also sees that old counters are never removed
$ python -c "import notes
for i in range(1000): notes.handle({'api_key': 'k%d' % i, 'time': i * 60})
print('counters held after 1000 one-off keys:', len(notes._seen))"
counters held after 1000 one-off keys: 1000
```

A finding outside the lane gets a register entry with an owner before the work that found it proceeds. [traces: §87]

```markdown
# docs/register/ORD.md

- Identifier: ORD-004
- Title: the limiter never removes old counters
- Status: OPEN
- Owner: the project owner
- Route: 2
- Opened: ORD-S2

- What is owed: a way to remove counters whose window has passed
- Origin: found by lane ORD-S2 while reading notes.py (1000 one-off keys held 1000 counters)
```

An unknown closer is left out, never filled with a placeholder. [traces: §87]

## Step 4 — Agent: write the plan and score it

On route 2 the plan is written to a file before any code changes. [traces: §0, §38]

```text
# docs/work/plans/ord_s2_plan.md (shortened; the full form is templates/plan.md)
verified_at: <sha-base>
task ID: 1.1            parent slice: ORD-S2
objective: a request with no usable api_key gets a clear answer and creates no counter
dependencies: none
source paths: notes.py, test_limiter.py (the files this slice owns)
expected components: the handle function
actions: four failing proofs, then one check at the top of the handle function
edge and error cases: key missing, key empty, key not text
acceptance criteria:
  AC 1 a missing, empty or non-text key gets the status the owner rules
  AC 2 such a request creates no counter
  AC 3 the three existing tests still pass
required automated tests: the four new proofs and the three existing tests
test command and slot: python -m unittest test_limiter, this machine
manual verification: none (the tests can observe every criterion)
security requirements: the limiter does not authenticate; this slice decides no authorisation
rollback: revert the fix commit; there is no data to migrate
owner ruling needed: which status such a request gets
what freezes the lane: no ruling on that status
```

On routes 2 and 3, readiness is scored before each implement slice and before an implementer is dispatched, and 0.90 or higher is needed to proceed. [traces: §48B]
The dispatching orchestrator is the scorer. [traces: §48B]

| Check | Weight | Score | Evidence |
|---|---|---|---|
| Duplicate | 0.25 | 1 | `git grep -n "api_key"`: one place reads it in the app code, `notes.py` line 6 |
| Architecture | 0.25 | 1 | `docs/modules/notes/notes.md`, the limit line, read this session; the change keeps the limit. This toy has no architecture document |
| Root cause | 0.20 | 1 | `notes.py` line 6, and the output in step 3 |
| Docs verified | 0.15 | 1 | N/A: the slice relies on no library behaviour |
| Blast radius | 0.15 | 1 | the change reaches `notes.py` and `test_limiter.py`, and the slice owns both |
| **Total** | | **1.00** | |

## Step 5 — Agent: stop and ask you

A decision that no pre-delegated ruling covers is a freeze, not a guess: the lane stops and reports `frozen` with the question. [traces: §47]
The question comes one per message, in plain words, with a concrete example and the recommended option first. [traces: §86]

```text
# session 1's reply (written for this page)
ORD-S2 · frozen · plan at docs/work/plans/ord_s2_plan.md · score 1.00
route 2; cause: notes.py line 6; also found: ORD-004 registered, not fixed

Question: a request arrives with no api_key, for example {"time": 0}. What should it get?
  A (recommended): status 400, bad request. The request is broken and there is no caller to count.
  B: count all such requests together as one caller, so they can get 200 or 429.
```

## Step 6 — You: answer and send prompt 2

A ruling is quoted verbatim where it is used. [traces: §86]
Every dispatch names its phase, its output path and the in-agent protocols. [traces: §83.2]

```text
# your reply to session 1
you:       A. A request with no usable api_key gets 400.
session 1: recorded in the plan.
```

Session 1 writes your ruling into the plan before you send the next prompt. [new in the public edition]

```text
# docs/work/plans/ord_s2_plan.md, the lines session 1 changes
  AC 1 a missing, empty or non-text key gets 400
owner ruling: "A. A request with no usable api_key gets 400."
what freezes the lane: red outside this lane, or a decision that no ruling covers
```

```text
# prompt 2: send this to a new agent session; then wait for its reply
ORD-S2 · Implementer — a request with no usable api_key gets 400

Follow agentic-development-bible/agentic-development-bible.md and
agentic-development-bible/bug-fix-protocol.md. Read section 0 and the bug-fix steps before you act.

Owner ruling, verbatim: "A. A request with no usable api_key gets 400."

Phase: implement task 1.1 from docs/work/plans/ord_s2_plan.md. Do not start another task.
Output path: docs/work/reports/ord_s2_report.md

Scored confidence block (§48B), from session 1: total 1.00
  duplicate 0.25 x 1 · architecture 0.25 x 1 (docs/modules/notes/notes.md, read this session)
  root cause 0.20 x 1 · docs verified 0.15 x 1 (N/A: no library behaviour)
  blast radius 0.15 x 1

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: docs/work/reports/ord_s2_report.md
  Commit by path per green slice, with a message flag.
  No push.
  No amend, reset, rebase, push --force or checkout --; never stash.

Return to chat only: tag, commit hashes, three lines.
```

## Step 7 — Agent: write the failing proofs first

Proofs come before implementation, and only a proof seen to fail on the unchanged code counts. [traces: §44]
A separate test-writing session is required when the behaviour is subtle, a regression would be costly, the implementer would carry confirmation bias or the security risk is high. [traces: §44]

```python
# the agent records that none of these applies here, then adds four tests
# test_limiter.py, the import line changed
from notes import _seen, handle

# test_limiter.py, added inside LimiterTest
    def test_missing_api_key_gets_400(self):
        self.assertEqual(handle({"time": 0}), 400)

    def test_empty_api_key_gets_400(self):
        self.assertEqual(handle(req("", 0)), 400)

    def test_api_key_that_is_not_text_gets_400(self):
        self.assertEqual(handle(req(["a"], 0)), 400)

    def test_rejected_request_creates_no_counter(self):
        handle(req("", 0))
        self.assertNotIn("", _seen)
```

```text
$ python -m unittest test_limiter > docs/work/reports/ord_s2_tests.txt 2>&1
# from that file (trimmed)
EFE...F
ERROR: test_api_key_that_is_not_text_gets_400
TypeError: cannot use 'list' as a dict key (unhashable type: 'list')
ERROR: test_missing_api_key_gets_400
KeyError: 'api_key'
FAIL: test_empty_api_key_gets_400
AssertionError: 200 != 400
FAIL: test_rejected_request_creates_no_counter
AssertionError: '' unexpectedly found in {'': (0, 2), 'C': (60, 1), 'A': (0, 3), 'B': (4, 1), 'over': (0, 3)}
Ran 7 tests
FAILED (failures=2, errors=2)
```

```text
git commit -m "test: a request with no usable api_key must get 400 (red)" -- test_limiter.py
# commit <sha-red>
```

## Step 8 — Agent: make the smallest change

Make the smallest complete change. [traces: §42]
Before choosing which tests to run, grep the test tree for every spelling the change replaces. [traces: §46]

```text
$ git grep -n "api_key" -- test_limiter.py        (on <sha-base>)
test_limiter.py:6:    return {"remote_addr": "proxy-1", "api_key": key, "time": t}
# one helper builds the requests; the change renames nothing
```

```diff
 def handle(request):
-    key = request["api_key"]
+    key = request.get("api_key")
+    if not isinstance(key, str) or not key:   # no usable key: nothing to count
+        return 400
     start, count = _seen.get(key, (request["time"], 0))
```

```text
$ python -m unittest test_limiter >> docs/work/reports/ord_s2_tests.txt 2>&1
# from that file (trimmed)
.......
Ran 7 tests
OK

$ python repro.py        (a second instrument: it reads the counters back, outside the tests)
no api_key      -> 400
empty api_key   -> 400
list as api_key -> 400
counters held: {}
```

```text
git commit -m "fix: a request with no usable api_key gets 400" -- notes.py
# commit <sha-fix>
```

## Step 9 — Agent: decide whether you must check by hand

Manual verification is mandatory when the acceptance criteria include behaviour that automated tests cannot convincingly prove. [traces: §45]

```text
manual verification: not applicable
# all three criteria are status codes and a counter that code can read
# for a bug on a screen, see "If your bug is on a screen" near the end of this page
```

## Step 10 — Agent: write the report, commit and reply

Commit in the order tests red, corrections, fix, report, as separate commits, so that the failing run stays in history. [traces: §44]
Commit by path with a message flag, and never push. [traces: §49]

```text
# docs/work/reports/ord_s2_report.md (this lane needed no corrections commit)
1. Summary: lane ORD-S2; task 1.1 implemented
   Scored confidence block (§48B), total 1.00:
     duplicate     0.25 x 1  one place reads api_key in the app code, notes.py line 6
     architecture  0.25 x 1  docs/modules/notes/notes.md, the limit line, read this session
     root cause    0.20 x 1  notes.py line 6 and the repro.py output
     docs verified 0.15 x 1  N/A: the slice relies on no library behaviour
     blast radius  0.15 x 1  notes.py and test_limiter.py, both owned by the slice
2. Proof execution: command python -m unittest test_limiter; slot: this machine
   red run (7 run, 2 failures, 2 errors), green run (7 passed);
   output kept in docs/work/reports/ord_s2_tests.txt
3. Files changed: notes.py. Tests changed: test_limiter.py
4. Acceptance criteria:
   AC 1 the three new status tests passed
   AC 2 test_rejected_request_creates_no_counter passed; repro.py shows counters held: {}
   AC 3 three existing tests passed
5. Decisions: owner ruling "A. A request with no usable api_key gets 400."
6. Manual verification: not applicable
7. Review verdicts: pending
8. Deviations: none. Known defects: ORD-004 (registered, not fixed)
9. Reflection checklist:
   [x] scope completed, nothing beyond it
   [x] every acceptance criterion has evidence
   [x] every proof was observed red before the fix
   [ ] targeted validation ran through the slot chooser — reason: this toy has no chooser;
       the command, slot and counts are in section 2
   [ ] pre-commit gates — reason: this toy has no lint selection or architecture tests
   [x] required manual verification passed (none required)
   [x] architecture and design documents followed where relevant (the module document;
       this toy has no architecture or design document)
   [x] findings outside the lane registered, not fixed
   [x] no stray files of this lane; no foreign files in the commit (session 1 wrote the plan
       and ORD.md for this same lane, so they are included on purpose)
   [x] no hidden TODO required for correctness
   [ ] lessons captured in a governed document — reason: the module document follows the review
10. Next action: independent review
```

Every unchecked box carries a reason or a register id. [traces: §48]

```text
git add docs/work/plans/ord_s2_plan.md docs/work/reports/ord_s2_report.md
git add docs/work/reports/ord_s2_tests.txt docs/register/ORD.md
git commit -m "report: ORD-S2 plan, report, test output and ORD-004" -- \
  docs/work/plans/ord_s2_plan.md docs/work/reports/ord_s2_report.md \
  docs/work/reports/ord_s2_tests.txt docs/register/ORD.md
# commit <sha-report>
```

The return to chat is the tag, the commit hashes and three lines. [traces: §42]

```text
# session 2's reply (written for this page); repro.py was a throwaway, deleted and never committed
ORD-S2 · <sha-red> (red), <sha-fix> (fix), <sha-report> (report)
a request with no usable api_key now gets 400 and creates no counter
7 tests passed; manual check not applicable; ORD-004 registered
next: independent review
```

## Step 11 — You: start the review in a new session

The reviewer works in a fresh session, never the implementer's, and does not read the implementer's chat or reasoning. [traces: §48A]
The light review tier is enough here, because the slice touches no money, tenancy or authorisation, immutable column, lifecycle state or the test harness itself. [traces: §48A]
Which model reviews follows the family rule in §82.3. [traces: §48A]

```text
# prompt 3: send this to another new agent session
ORD-S2 · Reviewer — review the api_key fix

Follow §48A in agentic-development-bible/agentic-development-bible.md.
Phase: analyze (review) and test (re-runs). Light tier.
Inputs: docs/work/plans/ord_s2_plan.md, docs/work/reports/ord_s2_report.md,
  the commits after <sha-base>, and the live code.
Output path: docs/work/reports/ord_s2_review.md (use templates/review.md)
Report path: that same file.

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the slice gets a register entry. Do not fix product code.
  Prove by breaking: for at least two proofs, bring back the unfixed state by editing,
  see red, restore by editing, see green and a clean diff.
  One test run per machine.
  Commit by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.
```

## Step 12 — Agent: review, round 1

The reviewer re-runs the proofs, brings back the unfixed state by editing for at least two of them, and reads the changed code against the plan. [traces: §48A]
The reviewer does not fix product code. [traces: §48A]

```text
# the unfixed line put back by editing turns all four new proofs red
$ python -m unittest test_limiter        (unfixed line restored; output trimmed)
EFE...F
FAILED (failures=2, errors=2)

$ python -m unittest test_limiter        (fix restored by editing; git diff is empty)
.......
Ran 7 tests
OK
```

```python
# repro_blank.py: reading the new line, the reviewer tries an input that no test tries
import notes
print('spaces-only api_key ->', notes.handle({'api_key': '   ', 'time': 0}))
print('counters held:', notes._seen)
```

```text
$ python repro_blank.py
spaces-only api_key -> 200
counters held: {'   ': (0, 1)}
```

```text
# docs/work/reports/ord_s2_review.md, round 1 (written for this page; shortened,
# the full form is templates/review.md)
slice: ORD-S2 · commits: after <sha-base>, up to <sha-report>
reviewed against: docs/work/plans/ord_s2_plan.md, AC 1 to AC 3
reviewer: Reviewer, light tier · served model: <read back from the agent record>
gate-bending scan: no skip, only, xfail, noqa or ignore marker added; no test removed or
  renamed; no threshold or census pin changed
re-runs: implementer 7 passed, reviewer 7 passed
red-first spot check: the four new proofs red on the unfixed line, green after; diff clean
code against the plan: a key of only spaces is accepted and creates a counter; no test tries it
gates that CI runs on every push: this toy has no CI
verdict: FIX-REQUIRED
findings:
  F-01 · medium · notes.py line 7 · repro_blank.py: a spaces-only key gets 200
    and leaves the counter {'   ': (0, 1)}
    closes when: a proof is seen red, then such a key gets 400 and creates no counter
suspicions checked that were not real: none
```

```text
git add docs/work/reports/ord_s2_review.md
git commit -m "review: ORD-S2 round 1" -- docs/work/reports/ord_s2_review.md
# commit <sha-review-1>
```

A bug inside the change under review goes into the fix round, and a bug outside it gets a register entry and is not fixed here. [traces: §48A, §87]
If the verdict is DONE, skip steps 13 to 15 and go to step 16; if it is FIX-REQUIRED, go on to step 13. [new in the public edition]

## Step 13 — You: send the finding back

If the verdict is FIX-REQUIRED, the findings go back to the implementer, with a failing proof for each before its fix. [traces: §48A]
The same session is used where possible, because it has the context. [traces: §48A]
Your earlier ruling did not say whether a key of only spaces is usable, so this prompt settles it in your words. [new in the public edition]

```text
# what you decide after reading the review file; prompt 4 quotes it
you: A key made only of spaces is not usable either.
```

```text
# prompt 4: send this to session 2
ORD-S2 · Implementer — fix review finding F-01

The review says FIX-REQUIRED. Read docs/work/reports/ord_s2_review.md.
Owner ruling, verbatim: "A key made only of spaces is not usable either."

Phase: implement. Fix F-01 only, with its failing proof first.
Output path: docs/work/reports/ord_s2_report.md

Scored confidence block (§48B) for the fix: total 1.00
  duplicate     0.25 x 1  one place checks the key, notes.py line 7
  architecture  0.25 x 1  docs/modules/notes/notes.md, the limit line, read this session
  root cause    0.20 x 1  notes.py line 7 accepts any text that is not empty
  docs verified 0.15 x 1  Python's documentation: strip with no characters named removes whitespace
  blast radius  0.15 x 1  notes.py, test_limiter.py and the plan

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: docs/work/reports/ord_s2_report.md
  Commit by path per green slice, with a message flag.
  No push.
  No amend, reset, rebase, push --force or checkout --; never stash.

Return to chat only: tag, commit hashes, three lines.
```

## Step 14 — Agent: failing proof first, then the fix

```python
# test_limiter.py, added inside LimiterTest
    def test_blank_api_key_gets_400_and_no_counter(self):
        for blank in ("   ", "\u00a0"):   # plain spaces and a no-break space
            self.assertEqual(handle(req(blank, 0)), 400)
            self.assertNotIn(blank, _seen)
```

```text
$ python -m unittest test_limiter >> docs/work/reports/ord_s2_tests.txt 2>&1
# from that file (trimmed)
.F......
FAIL: test_blank_api_key_gets_400_and_no_counter
AssertionError: 200 != 400
Ran 8 tests
FAILED (failures=1)
```

```text
git commit -m "test: a blank key must get 400 (red)" -- test_limiter.py
# commit <sha-red-2>
```

The plan did not list this input either, so the agent corrects the plan in a commit of its own. [new in the public edition]

```text
# docs/work/plans/ord_s2_plan.md, the two lines corrected
edge and error cases: key missing, key empty, key not text, key blank (only whitespace)
  AC 1 a missing, empty, blank or non-text key gets 400
```

```text
git commit -m "plan: ORD-S2 covers a blank key" -- docs/work/plans/ord_s2_plan.md
# commit <sha-plan-2>
```

```diff
-    if not isinstance(key, str) or not key:   # no usable key: nothing to count
+    if not isinstance(key, str) or not str.strip(key):   # no usable key: nothing to count
```

```text
$ python -m unittest test_limiter >> docs/work/reports/ord_s2_tests.txt 2>&1
# from that file (trimmed)
........
Ran 8 tests
OK

$ python repro_blank.py
spaces-only api_key -> 400
counters held: {}
```

```text
git commit -m "fix: a blank key gets 400" -- notes.py
# commit <sha-fix-2>
```

```text
# docs/work/reports/ord_s2_report.md, the lines that changed
1. Summary, added: scored confidence block for the fix, total 1.00:
     duplicate     0.25 x 1  one place checks the key, notes.py line 7
     architecture  0.25 x 1  docs/modules/notes/notes.md, the limit line, read this session
     root cause    0.20 x 1  notes.py line 7 accepts any text that is not empty
     docs verified 0.15 x 1  Python's documentation: strip with no characters named removes whitespace
     blast radius  0.15 x 1  notes.py, test_limiter.py and the plan
2. Proof execution, fix round: same command and slot; red run (8 run, 1 failure),
   green run (8 passed); added to docs/work/reports/ord_s2_tests.txt
4. Acceptance criteria:
   AC 1 the missing, empty, non-text and blank-key tests passed
   AC 2 the no-counter test and the blank-key test passed; repro_blank.py shows counters held: {}
   AC 3 three existing tests passed
5. Decisions, added: owner ruling "A key made only of spaces is not usable either."
7. Review verdicts: round 1 FIX-REQUIRED (F-01); round 2 pending
10. Next action: review round 2
```

```text
git commit -m "report: ORD-S2 fix round" -- \
  docs/work/reports/ord_s2_report.md docs/work/reports/ord_s2_tests.txt
# commit <sha-report-2>
```

```text
# session 2's reply (written for this page); repro_blank.py was a throwaway too
ORD-S2 · <sha-red-2> (red), <sha-plan-2> (plan), <sha-fix-2> (fix), <sha-report-2> (report)
a blank key now gets 400 and creates no counter
8 tests passed
next: review round 2
```

## Step 15 — You, then the reviewer: review again

The reviewer's own later rounds on the same change may stay in its session. [new in the public edition]
The reviewer then re-reviews only the fix commits and re-runs the slice's proofs. [traces: §48A]

```text
# prompt 5: send this to session 3
ORD-S2 · Reviewer — round 2, finding F-01

Re-review only the fix round commits: <sha-red-2>, <sha-plan-2>, <sha-fix-2> and
<sha-report-2>. Re-run the slice's proofs.
Phase: analyze (review) and test (re-runs). Light tier.
Output path: docs/work/reports/ord_s2_review.md (add round 2)
Report path: that same file.

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the slice gets a register entry. Do not fix product code.
  Prove by breaking: bring back the old line by editing, see red, restore by editing,
  see green and a clean diff.
  One test run per machine.
  Commit by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.
```

```text
$ python -m unittest test_limiter        (old line restored; output trimmed)
.F......
FAILED (failures=1)

$ python -m unittest test_limiter        (fix restored by editing; git diff is empty)
........
Ran 8 tests
OK
```

```text
# the review file, round 2 (written for this page; shortened)
slice: ORD-S2 · commits: <sha-red-2>, <sha-plan-2>, <sha-fix-2>, <sha-report-2>
gate-bending scan: no skip, only, xfail, noqa or ignore marker added; no test removed or
  renamed; no threshold or census pin changed
re-runs: implementer 8 passed, reviewer 8 passed
red-first spot check: the blank-key proof red on the old line, green after; diff clean
fix round commits: nothing outside F-01
F-01: closed by <sha-fix-2>
verdict: DONE
findings: none
```

```text
git commit -m "review: ORD-S2 round 2" -- docs/work/reports/ord_s2_review.md
# commit <sha-review-2>
```

If the verdict is DONE, go to step 16; if it is FIX-REQUIRED again, repeat steps 13 to 15, within the limit of three rounds. [new in the public edition]
For a later fix round, send prompt 4 again with the new finding numbers, and your new decision if there is one. [new in the public edition]
There are at most three rounds, and a fourth is escalation, not another attempt. [traces: §48A]
On escalation the agent stops, records the evidence and a proposed next step in the lane report, and resumes only after approval. [traces: §47]
Here the agent that stops is the implementer in session 2, and its question comes to you. [new in the public edition]
If you decide to stop while a finding is still open, record that as a deviation in the lane report and open a register entry for the finding; the slice is not complete. [new in the public edition]
In that case session 2 records the deviation in its lane report, and session 1, which owns the register, opens the entry. [new in the public edition]

## Step 16 — You, then the agents: close the lane

A slice is complete when the latest review says DONE, the reviewer's re-run counts match and any required manual verification has passed. [traces: §48A]

```text
# prompt 6: read the latest verdict, then send this to session 2
ORD-S2 · Implementer — close the lane

The latest review says DONE. Close lane ORD-S2.
  In the lane report: record every review round and the commit hashes, tick or explain
  every reflection box, and set the next action.
  Update docs/modules/notes/notes.md, including any lesson from the review.

Phase: save. Output path: docs/work/reports/ord_s2_report.md

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: docs/work/reports/ord_s2_report.md
  Commit by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.

Return to chat only: tag, commit hashes, three lines.
```

If round 1 said DONE, there is no F-01: the report lists round 1 only, the commit list runs up to `<sha-review-1>` and then adds `<sha-close>`, and the F-01 row in the table below does not apply. [new in the public edition]
In that case the module document gets no blank-key wording, and gets a lesson only if the review taught one. [new in the public edition]
Record the verdict and the commit hashes in the lane report. [traces: §48A, §50]
The reflection gate runs at lane close as well as at slice close, and its checklist is part of the lane report. [traces: §48]

```text
# docs/work/reports/ord_s2_report.md, the lines that changed at close (in this walk, after two rounds)
7. Review verdicts: round 1 FIX-REQUIRED (F-01) on <sha-red>, <sha-fix> and <sha-report>,
   review <sha-review-1>; round 2 DONE on <sha-red-2>, <sha-plan-2>, <sha-fix-2> and
   <sha-report-2>, review <sha-review-2>
8. Deviations: none. Known defects: ORD-004 (registered, OPEN)
9. Reflection checklist:
   [x] lessons captured in a governed document: docs/modules/notes/notes.md
   (the other boxes stand as in step 10)
10. Next action: the session handoff, then the owner decides on the push
```

The last step of route 2 is to update the module document. [traces: §0]
A module document follows the canonical module format. [traces: §27]
Every lesson lands in a governed document at lane close, not only in chat or agent memory. [traces: §92]

```text
# docs/modules/notes/notes.md, only the lines added are shown
A request whose api_key is missing, empty, blank or not text gets 400 and creates no counter.
Lesson (F-01): where a rule rejects empty text, also test text made only of whitespace.
```

```text
git add docs/modules/notes/notes.md
git commit -m "report: ORD-S2 closed" -- docs/work/reports/ord_s2_report.md \
  docs/modules/notes/notes.md
# commit <sha-close>
```

The orchestrator owns the register and the handoff. [traces: §82.1]
The lane report and the session handoff are updated before a lane closes. [traces: §13]
The handoff records only what is on each environment, the lanes with their agent ids, report paths and commit hashes, the owner checks still owed, the armed heartbeats and schedules, the release path and the next action. [traces: §13]

```text
# prompt 7: when session 2 has replied, send this to session 1
ORD-S2 · Orchestrator — session handoff

Lane ORD-S2 is closed. Read docs/work/reports/ord_s2_report.md.
Write the session handoff with what §13 lists, using templates/handoff.md.

Phase: save. Output path: docs/work/reports/session_handoff_<date>.md

In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: docs/work/reports/session_handoff_<date>.md
  Commit by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.

Return to chat only: tag, commit hashes, three lines.
```

```text
# docs/work/reports/session_handoff_<date>.md (written for this page)
1. Resume block
   environments: this toy has no dev, staging or production
   lanes: ORD-S2 done · agents <agent ids> · report docs/work/reports/ord_s2_report.md
     commits <sha-red>, <sha-fix>, <sha-report>, <sha-review-1>, <sha-red-2>,
     <sha-plan-2>, <sha-fix-2>, <sha-report-2>, <sha-review-2>, <sha-close>
   owner checks still owed: none
   heartbeats and schedules: none
   release path: nothing is pushed; a push waits for the owner's go
   next action: the owner decides on the push; ORD-004 stays OPEN in the register
```

```text
git add docs/work/reports/session_handoff_<date>.md
git commit -m "handoff: ORD-S2 closed" -- docs/work/reports/session_handoff_<date>.md
```

Agents never push, and only your explicit go triggers a push. [traces: §49, §85]

## Where each fact is recorded

| Information | Where it goes |
|---|---|
| What the bug was and what fixed it | plan, lane report, commits |
| F-01, found and fixed in review | review file, lane report, commits |
| ORD-004, found outside the change | register, stays OPEN; also listed in the lane report |
| Current status and next action | lane report, session handoff |

This walk opens no register entry for the reported bug or for F-01, because both were fixed inside the lane. [new in the public edition]
If the bug you were given already had a register entry, move it to CLOSED only with evidence that it is fixed, as [register-specification.md](register-specification.md) describes. [new in the public edition]

## If your bug is on a screen

The bug above has no screen, so this second, shorter bug on a notes web page shows the extra steps. [new in the public edition]
The browser test output, the pre-check values and the screenshots come from running the toy page in a real browser, with the first fix left incomplete on purpose to show the loop. [new in the public edition]
The prompts, the agent replies, the walkthrough sheet, the Guide's messages and your verdicts are written for this page. [new in the public edition]
A screen bug follows steps 1 to 16 above in the same way, and screen steps A to E show what is added, with the manual check at step 9. [new in the public edition]
The toy notes page and its test setup are not part of this download, so you cannot run this part from it; use it with your own page, test tool and app address. [new in the public edition]
Browser tests here means frontend tests that drive the real page, written with a tool such as Playwright, and you can use whichever tool your project already has. [new in the public edition]
An agent can also look at the page through a browser tool (for example Claude in Chrome or OpenCode Browse, among others), which can serve the pre-check but is not by itself a saved test you can run again. [new in the public edition]

```text
# the bug, as you report it
the notes page says "Saved" even when the limiter rejects the note, and my text is gone
```

```text
# acceptance criteria in the plan, docs/work/plans/notes_page_plan.md
AC 1 when a note is accepted, the page says Saved and empties the box
AC 2 when a note is rejected, the page says: Not saved. Try again later.
AC 3 when a note is rejected, the text stays in the box
AC 4 a person can see at a glance that the note was not saved     (a test cannot judge this)
```

| Screen step | Who | What happens |
|---|---|---|
| A, B | Agent (implementer) | writes the browser tests, sees them fail, then fixes and re-runs until they pass |
| C | **You** start it; agent (pre-checker, new session) | runs the scripted checks and fills in the walkthrough sheet |
| D | **You** start it; agent (Guide, another new session) | reads the evidence and takes you through one check at a time |
| E | **You** | give the verdict on each check |

On route 2 this manual step comes after the automated tests and before the report commit and the review. [traces: §0]

### Screen step A — Agent: write the browser tests and see them fail

```text
# extra lines in prompt 2 for a bug on a screen
This bug is on a screen. Write browser tests with <your browser test tool> for every criterion a test can judge.
See them fail on the unchanged page before you fix anything.
After each change, run them again. While any test fails, fix the code and run them again.
Do not weaken, skip or delete a test to get a pass.
If a failure shows the plan is wrong, or something outside your files goes red, stop and tell me.
```

```python
# test_notes_page.py, the three tests (setup code not shown)
    def test_saved_note_says_saved_and_empties_the_box(self):
        save_note(self.page, 'one')
        self.assertEqual(self.page.inner_text('#status'), 'Saved')
        self.assertEqual(self.page.input_value('#note'), '')

    def test_rejected_note_says_not_saved(self):
        self.save_all('one', 'two', 'three', 'four')   # the fourth is over the limit
        self.assertEqual(self.page.inner_text('#status'), 'Not saved. Try again later.')

    def test_rejected_note_keeps_the_text(self):
        self.save_all('one', 'two', 'three', 'four')   # the fourth is over the limit
        self.assertEqual(self.page.input_value('#note'), 'four')
```

```text
# the toy serves the page to the test browser directly, so no server is started
$ python -m unittest test_notes_page        (on the unchanged page; output trimmed)
FF.
FAIL: test_rejected_note_keeps_the_text
AssertionError: '' != 'four'
FAIL: test_rejected_note_says_not_saved
AssertionError: 'Saved' != 'Not saved. Try again later.'
Ran 3 tests
FAILED (failures=2)
```

The browser tests are proofs, so they come before the fix and must be seen to fail on the unchanged code. [traces: §44]
At slice completion, the targeted validation includes UI and end-to-end tests where they apply. [traces: §46]

### Screen step B — Agent: fix, run, and repeat until the tests pass

After each change the agent runs the tests again, and while any test fails it fixes the code and runs them again. [traces: Appendix V.4]
The agent does not weaken, skip or delete a test to get a pass. [new in the public edition]
A proof bent to fit a patch proves only the patch. [traces: §44]
If a failure shows the plan is wrong, the agent stops and escalates. [traces: §47]
Something red outside the lane's own files is a freeze, and the agent does not touch it. [traces: §47]

```text
# loop 1: the first fix changes the message only
-  await fetch('/notes', {method: 'POST', body: note.value});
-  document.getElementById('status').textContent = 'Saved';
+  const reply = await fetch('/notes', {method: 'POST', body: note.value});
+  document.getElementById('status').textContent = reply.ok ? 'Saved' : 'Not saved. Try again later.';

$ python -m unittest test_notes_page        (output trimmed)
F..
FAIL: test_rejected_note_keeps_the_text
AssertionError: '' != 'four'
Ran 3 tests
FAILED (failures=1)
```

```text
# loop 2: the agent reads that failure and fixes the next line
-  note.value = '';
+  if (reply.ok) note.value = '';

$ python -m unittest test_notes_page
...
Ran 3 tests
OK
```

The tests are committed while they are red and the fix once they pass, as separate commits. [traces: §44]
Each new test file gets a CI-delta sentence: does it touch network, timing, child processes, wall-clock, gitignored files or environment defaults? [traces: §85]

```text
# docs/work/reports/notes_page_report.md, the line for the new test file
CI-delta, test_notes_page.py: network: none, the toy answers the test browser itself;
  timing: a fixed 100 ms wait; child processes: it starts a browser; wall-clock: none;
  gitignored files: none; environment defaults: it needs the test tool and its browser installed
```

### Screen step C — Agent: pre-check and fill in the walkthrough sheet

Manual verification has three steps: a pre-check, a Guide that verifies that evidence and walks you through the checks, and your verdict. [traces: §45]
The pre-checker runs every check it can script, using browser automation first, and records for each one PASS, FAIL or CAN'T-SCRIPT with the values read and screenshots at desktop and mobile widths. [traces: §45]
Mobile evidence comes from device emulation, never from resizing a window. [traces: §45]
The pre-check runs on the agent ports only, never on yours. [traces: §45]
A machine PASS is evidence, never a verdict. [traces: §45]
The filled-in sheet is committed by path before the walk starts. [traces: §45]

```text
# pre-check prompt: send this to a new agent session
NOTES-PAGE · Pre-checker — check the not-saved message before the owner's walk

Follow §45 in agentic-development-bible/agentic-development-bible.md.
Phase: pre-check. Output path: docs/testing/notes_page_walkthrough.md (use templates/walkthrough.md)
App address: <agent-port address>. Do not start or stop a server.
For each check: script what you can with <your browser test tool>, read the values, and take a screenshot
at desktop width and with a mobile device emulation. Mark what you cannot script CAN'T-SCRIPT.
You give evidence, not a verdict. Do not fix anything.
In-agent protocols:
  If something goes red outside this lane, freeze; do not touch it.
  Register before fix: a finding outside the lane gets a register entry, not a fix.
  Prove by breaking: confirm a check can fail before you trust it.
  One test run per machine.
  Report path: the output path above.
  Commit the sheet by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.
```

```text
$ python precheck.py
desktop | width 1280 | status: 'Not saved. Try again later.' | box: 'four'
mobile | width 390 | status: 'Not saved. Try again later.' | box: 'four'
```

```text
# docs/testing/notes_page_walkthrough.md, filled in by the pre-checker (shortened)
App address: <agent-port address>     Commit: <sha-page-fix>     Widths: 1280 and 390
Log file: docs/testing/notes_page_walkthrough_walk_<date>.md
Browser tests: test_notes_page.py, 3 passed; output in docs/work/reports/notes_page_tests.txt

Check 1: a rejected note says so and keeps the text
  Where to go: the Notes page
  Before you start: three notes saved in the last 60 seconds
  May be deferred: no
  Do: type four, press Save note.  Don't: reload the page
  PASS looks like: the page says Not saved. Try again later. and the box still holds four
  Pre-check: PASS; status and box as expected at both widths; check1_desktop.png, check1_mobile.png
  Verdict:

Check 2: the failure is visible at a glance
  Where to go: the same screen, after check 1
  Before you start: check 1 done
  May be deferred: no
  Do: look at the message.  Don't: read the code first
  PASS looks like: you can tell without reading carefully that the note was not saved
  Pre-check: CAN'T-SCRIPT; a script cannot judge what a person notices
  Verdict:
```

```text
git add docs/testing/notes_page_walkthrough.md
git commit -m "pre-check: the notes page walkthrough" -- docs/testing/notes_page_walkthrough.md
```

After the automated tests and the pre-check, the agent pauses to say the walkthrough is ready, and does not go on to the next slice until you pass the required manual checks. [traces: §45]

```text
# the pre-checker's reply (written for this page)
Slice NOTES-PAGE automated verification passed. Pre-check filled in
docs/testing/notes_page_walkthrough.md (1 PASS, 1 CAN'T-SCRIPT).

Walkthrough ready: check 1 of 2 — a rejected note says so and keeps the text.
```

### Screen step D — You: ask a Guide to walk you through the delivery

The Guide is a session that neither implemented nor pre-checked the slice. [traces: Appendix H.3]
The Guide gives its own recommendation on each check before your verdict, and only your word is the verdict. [traces: Appendix H.3]

The Guide marks each item MET, NOT MET or CAN'T-JUDGE, using the rules in [templates/walkthrough-guide.md](../templates/walkthrough-guide.md). [new in the public edition]
If your tool supports skills, the same Guide instructions come ready to install, as described in [skills/README.md](../skills/README.md). [new in the public edition]

```text
# Guide prompt: send this to another new agent session
NOTES-PAGE · Guide — walk me through the not-saved message

You are the Guide. Follow templates/walkthrough-guide.md.
Walkthrough document: docs/testing/notes_page_walkthrough.md
Phase: manual verification, the walk. Output path: the log file the document names.
The delivery includes browser tests (test_notes_page.py). Read them, their output and the
pre-check screenshots as evidence, and tell me what they do and do not cover.
For each item say MET, NOT MET or CAN'T-JUDGE with what you saw, give your recommendation,
then wait for my verdict. One check at a time.
In-agent protocols:
  The log is the only file you write. Fix nothing. Do not start or stop a server.
  If a test must be run, use one test run per machine.
  Commit the log by path, with a message flag. No push.
  No amend, reset, rebase, push --force or checkout --; never stash.
```

```text
# the Guide's first check (written for this page; shortened, the full format is in
# templates/walkthrough-guide.md)
Check 1: a rejected note says so and keeps the text (1 of 2)
The browser tests cover the message text and the kept text. They do not cover how it looks.

item | expected | seen | result
1.1 message  | Not saved. Try again later. | the same, in both screenshots | MET
1.2 text box | four                        | four, in both screenshots     | MET

My recommendation: PASS. Both facts are visible at both widths.
Your verdict: PASS, FAIL, SKIP or DEFERRED?
```

### Screen step E — You: look, then give your verdict

You can paste your own screenshot, and the Guide judges each item from what is visible in it. [new in the public edition]
An ambiguous note from you counts as FAIL, not PASS. [traces: §45]

```text
you:    pass
Guide:  recorded PASS for check 1.

# check 2 of 2
item | expected | seen | result
2.1 noticed at a glance | stands out as a failure | plain black text, like the rest of the page | CAN'T-JUDGE
My recommendation: CAN'T-JUDGE. Whether you notice it is your call.
Your verdict: PASS, FAIL, SKIP or DEFERRED?

you:    fail. it looks like ordinary text, I would miss it.
Guide:  recorded FAIL for check 2, with your words.
```

If a check fails, the failure is recorded and the walk goes on with the checks that can still give a valid result; then the slice is fixed, the automated tests and the pre-check run again, and you are asked to verify again the checks that need it. [traces: §45]

```text
# send this to the implementer's session
Check 2 failed. My words: "it looks like ordinary text, I would miss it."
Fix it, run the browser tests until they pass, and commit by path with a message flag. No push.
No amend, reset, rebase, push --force or checkout --; never stash.
```

```text
# the agent adds an error style: bold red for the not-saved message
$ python -m unittest test_notes_page
...
Ran 3 tests
OK
# commit <sha-style>
```

The implementer fixes and runs the browser tests, and the pre-check goes back to the pre-checker's session. [new in the public edition]

```text
# then send this to the pre-checker's session
The fix for check 2 is committed on <sha-style>. Run the pre-check again, update
docs/testing/notes_page_walkthrough.md with the new commit, values and screenshots, and
commit it by path with a message flag. Do not fix anything. No push.
No amend, reset, rebase, push --force or checkout --; never stash.
```

```text
$ python precheck.py
desktop | width 1280 | status: 'Not saved. Try again later.' | box: 'four'
mobile | width 390 | status: 'Not saved. Try again later.' | box: 'four'
# new screenshots show the message in bold red

# the pre-checker's reply (written for this page)
Slice NOTES-PAGE automated verification passed. Sheet updated and committed.
Walkthrough ready: check 2 of 2 — the failure is visible at a glance.
```

```text
# the second walk of check 2, back in the Guide's session (written for this page)
Guide:  2.1 | the message is bold red in both screenshots | CAN'T-JUDGE whether you notice it
        Your verdict: PASS, FAIL, SKIP or DEFERRED?
you:    pass
```

When the checks pass, the lane goes on with step 10 above: the report, the commit and then the review. [new in the public edition]

## What you end up with

Apart from the forms in the first row, these files are examples of what your project holds after the lane, and they are not part of this download. [new in the public edition]

| File | Written or changed by |
|---|---|
| the forms used: [dispatch](../templates/dispatch.md), [plan](../templates/plan.md), [lane report](../templates/lane-report.md), [review](../templates/review.md), [register entry](../templates/register-entry.md), [handoff](../templates/handoff.md); for a screen bug also [walkthrough](../templates/walkthrough.md) and [Guide](../templates/walkthrough-guide.md) | (templates you copied in) |
| `docs/work/plans/ord_s2_plan.md` | session 1; session 2 corrects it in the fix round |
| `docs/register/ORD.md` | session 1 |
| `test_limiter.py`, `notes.py` | session 2 |
| `docs/work/reports/ord_s2_report.md`, `ord_s2_tests.txt` | session 2 |
| `docs/work/reports/ord_s2_review.md` (both rounds) | session 3 |
| `docs/modules/notes/notes.md` | session 2, at lane close |
| `docs/work/reports/session_handoff_<date>.md` | session 1, at lane close |
| screen bug: `test_notes_page.py` and the page it tests | implementer |
| screen bug: `docs/testing/notes_page_walkthrough.md` | pre-checker |
| screen bug: `docs/testing/notes_page_walkthrough_walk_<date>.md` | Guide |
