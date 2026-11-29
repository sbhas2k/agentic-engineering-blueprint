# Harness Capability Contract

This checklist names the operational capabilities §83 assumes of an orchestration harness. [traces: §83]
A harness is the tool that runs your agents, and you fill in this page for it before you use it to run a lane. [new in the public edition]
Section and appendix numbers on this page refer to the [Bible](../agentic-development-bible/agentic-development-bible.md), and its [glossary](../agentic-development-bible/agentic-development-bible.md#glossary) explains lane, slot chooser, usage-resume and bypass mode. [new in the public edition]
The orchestrator plans, dispatches, reads reports, owns the register and the handoff, and talks to the owner, as [§82.1](../agentic-development-bible/agentic-development-bible.md#821-roles) sets out. [traces: §82.1]

## How to use this contract

Answer every item for the harness you intend to use, and answer it from what you saw the running tool do, not from its settings, its help text or its documentation; this is what read-back means on this page. [new in the public edition]
A checklist answer is a claim until the capability is observed failing and then observed working. [traces: §0A]
A call that says it changed something is verified by reading the state back. [traces: §47A, §83.6]
Model allow-lists are verified by a refused launch, not by a listing. [traces: §88]
Mark each item Yes, No, Could not tell or Not applicable, and write what you checked. [new in the public edition]
An item marked Could not tell counts as not met. [new in the public edition]
If your tool does not show the served model of a review, record the model you asked for and "served model not shown" in the review header and as a deviation. [traces: Appendix R, §92]
If you run one agent at a time with no orchestrator, you may mark an item about the orchestrator or about parallel agents Not applicable, and give the reason. [new in the public edition]
When an item is not met, record it as a deviation rather than taking it silently. [traces: §92]
A deviation says what the route said, what was done instead, why and what it cost. [traces: §92]
Record it in section 8 of the [lane report](../templates/lane-report.md#8-deviations-and-known-defects), writing what this checklist requires where the deviation asks what the route said. [new in the public edition]
Record an unmet item and its deviation before the lane is dispatched (handed to an agent), not after it stalls. [new in the public edition]

## Checklist

1. For every active session, the harness shows which model served it, in the tool's record of the agent and not in the model's own answer. [new in the public edition]
   Before a Challenger's output is trusted, its served model is verified from the returned agent descriptor. [traces: §34]
2. Completion events (notices that an agent has finished) reach the orchestrator. [traces: §83]
3. Error and needs-permission events reach the orchestrator too. [new in the public edition]
   A needs-permission event is the notice that an agent is waiting for someone to approve an action. [new in the public edition]
4. Each call that claims to change state, such as arming a schedule or archiving an agent, can be verified by reading the state back. [traces: §83.6]
   The orchestrator can read every state change across agents. [new in the public edition]
5. An agent's last-activity time is readable, so a hang is detectable. [traces: §83]
6. The harness does not defeat the slot chooser (the project's tool or rule that decides where a test run goes): agents working at the same time can still be held to one test run per machine. [traces: §84]
7. A budget cap (the most usage an agent may spend) and a turn cap (the most steps it may take) can both be set for each agent. [new in the public edition]
   An agent that reaches either cap stops and reports to the orchestrator, and never continues silently. [new in the public edition]
8. After a usage limit, the same agent resumes once the limit resets. [traces: §90]
9. The harness has tool-level deny rules, which make the tool itself refuse a named action, and each one can be trialled red, which means you watch it refuse. [traces: §83.7, §0A]
10. Without such deny rules, bypass mode (tool calls run without a permission prompt) is not used. [traces: §83.7]
11. A session can be restricted to read-only tools. [new in the public edition]

## Answer sheet

Copy this sheet into your repository, for example as `docs/harness/<tool>_capabilities.md`, and fill it in. [new in the public edition]

```text
Harness and version:
Date:
Answered by:
Saved as:
```

| Item | Capability | Yes / No / Could not tell / Not applicable | What I checked |
|---|---|---|---|
| 1 | served model shown for every session | | |
| 2 | completion events | | |
| 3 | error and needs-permission events | | |
| 4 | state changes readable | | |
| 5 | last-activity time | | |
| 6 | one test run per machine | | |
| 7 | budget cap and turn cap | | |
| 8 | resume after a usage limit | | |
| 9 | deny rules, watched refusing | | |
| 10 | no bypass mode without deny rules | | |
| 11 | read-only session | | |

## Two example answers

These two rows are invented to show how to fill in the sheet, and they describe no real tool. [new in the public edition]

| Item | Capability | Answer | What I checked |
|---|---|---|---|
| 1 | served model shown for every session | Could not tell (counts as not met) | the settings named the model I asked for; I found no record of the model that served the session |
| 9 | deny rules, watched refusing | Yes | I denied one harmless command in a scratch folder: the tool refused it, and a command I had not denied still ran |

## Migration recipe

Before you move an ongoing lane to another harness, test each item in the new harness both ways: see the capability fail when it should, then work when it should. [new in the public edition]

## What this contract cannot see

A harness that keeps a private allow-list silent cannot be audited from a listing alone. [traces: §88, §90]
