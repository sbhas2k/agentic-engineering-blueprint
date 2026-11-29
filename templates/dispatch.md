# Dispatch Template — prescribed by [§83.2](../agentic-development-bible/agentic-development-bible.md#832-dispatch-contract)

The output path is not optional; work returned only in chat dies with the session.

## 1. First Line

`<LANE> · <role> — <subject>`

## 2. Phase and Output

- Phase: <phase name>
- Phase command, where a command set is used: <command or none>
- Output path: <path the work is written to>

## 3. Context

- Inputs: <paths to the plan, architecture documents and prior reports>
- Scored confidence block (§48B): <paste the scored block, including N/A rows with reasons>

## 4. Instructions

State the actionable steps, in order, and the expected output artefacts.

## 5. In-Agent Protocols

Restate all of these in every dispatch:

- Freeze on red; do not touch the frozen artefact.
- Do not change the approved plan or architecture inline. If you see a better design, stop and report it so the owner can choose (§47).
- Register before fix: a finding outside the lane gets a register entry, not a fix.
- Prove by breaking: confirm an instrument can fail before trusting it.
- One test run per machine.
- The report path is <path>.
- Commit by path per green slice, with a message flag.
- No push.
- No amend, reset, rebase, push --force or checkout --; never stash.

## 6. Expected Return

- Return to chat only: tag (the lane's tag, as in `<tag>_report.md`), commit hashes, three lines.
