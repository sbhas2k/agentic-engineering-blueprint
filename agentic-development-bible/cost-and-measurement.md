# Cost and Measurement

The method spends model capacity (how much a model may be used) the way it spends review attention: deliberately, and by proving capacity before a lane (one unit of work) is dispatched (handed to an agent) into it. [traces: §90]
If you work alone, you do the orchestrator's part (planning and handing out the work) and you are the owner (the one who decides), and the dispatch is the message you give the agent. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## A budget and a turn cap before dispatch

Set a quota budget (the most usage, in tokens, credits or money, an agent may spend) and a turn cap (the most steps it may take) per agent before it starts, and write both into the dispatch; an agent that reaches either stops and reports to the orchestrator, and never continues silently. [new in the public edition]
A session that hits a resource wall (a usage limit) is resumed in the same session after the reset (when the limit refreshes), never moved to another provider without an owner decision. [traces: §90]
No lane is dispatched into a possibly limited provider whose capacity has not first been proved with a short trial (one small test request). [traces: §90]
If your tool has its own spend or step limit, use it; if not, state the limits in your message and check the usage yourself between steps. [new in the public edition]

## Measuring the method

The [Bible](agentic-development-bible.md) gives no cost figure, because it depends on your provider and the size of the task; the four counts below are how you measure your own. [new in the public edition]
Per lane, count the defects each gate (a check such as a review or a test) found, the defects that escaped to production (found only after release), the fix rounds (the review-and-fix loops after a FIX-REQUIRED verdict), and the quota spent, and record them in the lane report ([templates/lane-report.md](../templates/lane-report.md)); drop or lighten an adopted gate only with that data. [new in the public edition]
The gates to count are the review, the Challenger (the reviewer who looks for what is wrong with a plan), the automated tests and the manual check. [traces: §34, §44, §48A, §45]
A gate that is dropped or lightened for cost is recorded as a deviation (written in the deviation log, docs/DEVIATIONS.md, with what was done instead and why), because a control is never changed silently. [traces: §92]

## An example (invented numbers)

```text
Task: add validation to a signup form
Budget: 50,000 tokens        Turn cap: 10 steps

At step 10 the work is half done, so the agent stops and reports:
  done: the email check    left: the password check    needs: about 20,000 more tokens
You decide: raise the budget by 20,000 tokens and continue in the same session.

After the task, the four counts:
  defects each check found:   review 2, automated tests 1
  defects that escaped:       0
  fix rounds:                 1
  usage spent:                68,000 tokens
```
