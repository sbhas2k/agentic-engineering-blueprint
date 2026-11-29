# Session Handoff Template — prescribed by [§13](../agentic-development-bible/agentic-development-bible.md#13-universal-save-rule)

A handoff records only the items in the resume block; do not include full source, full logs, research stored elsewhere, brainstorm transcripts or conversation history (§13).

## 1. Resume Block

- Where each environment stands: <development HEAD, staging, production tag>
- Lanes live, frozen and done: <agent identifiers, report paths, commit hashes>
- Owner checks still owed: <the list, or a pointer to the queue your register tool generates; carry over every item still owed>
- Heartbeats or schedules armed and who owns them: <list>
- The release path from here: <steps>
- Next action: <one line>
- The orchestrator's stash of its own lane, only if it made one (§89): <what was stashed>

## Starting a Session

This note is not part of the handoff record. A new session reads the newest handoff and the owner queue, lists the live agents (§13, §83.8), and checks the working tree for other writers (§83.8, §16). The full session routine is in §0.
