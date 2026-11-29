# Team Use

A team runs the method by giving each lane (one unit of work that ends in a mergeable state) its own working tree or worktree (a separate checkout of the repository), its own report and its own review file, so that two agents never hold the same file. [traces: §89, §16, §50, §48A]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Who is who

| Role | Person or agent | What it does (§82.1) |
|---|---|---|
| Owner | a person | sets the project values, gives the go for promotion; the person who decides |
| Orchestrator | an agent session | plans, dispatches, reads reports, talks to the owner |
| Builder | an agent session | research, brainstorm, architecture, plans |
| Challenger | an agent session, fresh | attacks the plan under the Challenger contract (§34) |
| Implementer | an agent session | one slice: proofs, fix, report, commit by path |
| Reviewer | an agent session, fresh | the per-slice review, in a fresh session |
| Auditor | an agent session, fresh | the audit, in a new session |
| Tester | an agent session | runs exactly the commands it is given and records the counts |
| Pre-checker | an agent session | the scripted browser pre-check; gives evidence, never a verdict |
| Guide | an agent session | walks the owner through the manual checks and records only the owner's verdicts |

## One lane per working tree

Group agents by file disjointness, never by ticket: three defects in one file are one agent, because two agents editing one file would collide. [traces: §89]
A human pushes on the owner's word (the owner is the person who decides). [traces: §85, §49]
The human opens the pull request; the pull request links the lane report ([templates/lane-report.md](../templates/lane-report.md)) and the review file ([templates/review.md](../templates/review.md)); the merge approval is a human's ([Appendix P.5](agentic-development-bible.md#p5-promotion), your project's promotion path and who triggers each step), and the merge keeps the lane's commits and passes the pre-commit gates (the checks run before each commit). [new in the public edition]
A lane lands by path (the commit names its files, never a catch-all add), with a message flag (`git commit -m`, so no editor opens), and no agent pushes. [traces: §49, §85]

## Dispatching a lane

Every dispatch (the written brief for one lane, see [templates/dispatch.md](../templates/dispatch.md)) names its phase (the step of the pipeline in §0 it covers, such as plan or implement), its output path and the in-agent protocols (the rules each dispatch repeats, such as commit by path and no push), and it binds an external runner (a separate agent tool, for example a command-line one) exactly as it binds an internal one. [traces: §83.2, §88]
Delegated parallel investigation is read-only; editing lanes run in parallel only on disjoint files; validation is serialised, one test run per machine (a computer that runs tests: your laptop or a CI runner). [traces: §14, §89, §84]
An unattended run (one with no person watching it) requires its lane plan to be plan-final (challenged, revised and committed) before the first agent starts. [traces: §89]

## Review and close

A slice (one coherent deliverable inside a lane) is complete when a fresh session's (a new agent's) review says DONE, its re-run counts (the pass and fail numbers of the tests) match the implementer's (the agent that wrote the change), and any required manual verification has passed. [traces: §48A, §45]
A FIX-REQUIRED verdict stops the next slice from merging until the fix round (the repair and its re-review) lands. [traces: §48A]
