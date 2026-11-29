# Quick Start for a New Project

Copy `agentic-development-bible/` and `templates/` into your repository, then reference the Bible ([agentic-development-bible.md](agentic-development-bible.md), the long reference for this method) from the file your agent reads first, so every session knows where the method lives. [new in the public edition]

For a smaller start, see [start-small.md](start-small.md). [new in the public edition]

Section numbers such as §3 or §25 refer to sections of [agentic-development-bible.md](agentic-development-bible.md): open that file and search for the section number, for example "25.". [new in the public edition]

The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

Here a slice is one coherent deliverable inside a larger piece of work, and a fresh session is a new agent that has not seen the conversation in which the work was written; the [glossary](agentic-development-bible.md#glossary) in agentic-development-bible.md defines both. [new in the public edition]

## 1. Create the Files, in Order

1. Decide which source you trust when two disagree: for what the app does today, trust the running code over the documents and ask your agent to inspect the code rather than infer it from the documents; for what the app should do, trust your own requirement and the approved design documents over the code, and if the code differs from an approved design, report the difference as drift and record it instead of silently rewriting the design to match. [traces: §3]
2. Ask your agent to lay out the repository as [§7](agentic-development-bible.md#7-directory-structure) shows (it is the default layout; if you move a path, record it in Appendix P.2), with modular directories and a module doc per module. [traces: §7]
3. Fill in your project values under the headings of [Appendix P](agentic-development-bible.md#appendix-p--project-values): the owner sets them ([§82.1](agentic-development-bible.md#821-roles)), you can add each one when you decide it, and a blank means a decision not yet made. [traces: Appendix P, §82.1, Appendix E]
4. Point the agent-instruction file (the file your agent reads at the start of every session: AGENTS.md or CLAUDE.md, or whichever instruction or rules file your tool or CLI reads) at the Bible, as the snippet in [instruction-file-index.md](instruction-file-index.md) does. [new in the public edition]
5. Take the standard forms for plans, reviews and reports from [templates/](../templates/). [new in the public edition]

## 2. Run the Development Pipeline

6. Following the Bible, run the new-project pipeline from N0 to N7 ([§53](agentic-development-bible.md#53-n0--intent)–[§60](agentic-development-bible.md#60-n7--vertical-application-structure), in the table below); N8, implementing module by module ([§61](agentic-development-bible.md#61-n8--implement-module-by-module)), is part 3: it begins after the gate of step 7, and the gate of step 8 runs inside it, for each module the work adds or reshapes. [traces: §25, §36, §53, §54, §55, §56, §57, §58, §59, §60, §61]

| Stage | Name | Section |
|---|---|---|
| N0 | Intent | [§53](agentic-development-bible.md#53-n0--intent) |
| N1 | Design constitution | [§54](agentic-development-bible.md#54-n1--design-constitution) |
| N2 | Research questions | [§55](agentic-development-bible.md#55-n2--research-questions) |
| N3 | Research | [§56](agentic-development-bible.md#56-n3--research) |
| N4 | Builder brainstorm | [§57](agentic-development-bible.md#57-n4--builder-brainstorm) |
| N5 | Challenger review | [§58](agentic-development-bible.md#58-n5--challenger-review) |
| N6 | App architecture | [§59](agentic-development-bible.md#59-n6--app-architecture) |
| N7 | Vertical application structure (high-level app slices, if useful) | [§60](agentic-development-bible.md#60-n7--vertical-application-structure) |
| N8 | Implement module by module | [§61](agentic-development-bible.md#61-n8--implement-module-by-module) |

7. Pass the application architecture gate before implementation begins: a review of the application architecture document against the design constitution, with findings classed CRITICAL, MAJOR or MINOR, where you resolve the critical findings, resolve the major ones unless you explicitly accept them, and get human approval before the architecture counts as authoritative. [traces: §25]
8. Pass the module architecture gate where the work adds or reshapes a module: a review of the module's architecture document against the design constitution and the application architecture, with findings classed CRITICAL, MAJOR or MINOR, and you get human approval before planning. [traces: §36]

## 3. Take the First Slice

9. Open the slice with a clear plan and a stated scope. [traces: §38, §39, §43]
10. On routes 2 and 3, score readiness before the implementer starts: five weighted checks, with 0.90 or higher needed to proceed. [traces: §48B]
11. Have the agent write the proofs first, and make sure you see them fail on the unchanged code: a proof is a check written before the change, and only a proof seen to fail on the unchanged code counts. [traces: §44, §82.1]
12. Have the agent make the smallest complete change and run targeted validation. [traces: §42, §46]
13. Where the acceptance criteria include behaviour that automated tests cannot convincingly prove, verify it by hand before the slice is complete. [traces: §45]
14. On routes 2 and 3, have the agent write the reflection checklist in the lane report. [traces: §48]
15. Commit by path with a descriptive message: name the files, as in `git commit -m "message" -- path1 path2` (stage a new file first with `git add path`), and never use `git add -A`, which sweeps in everything. [traces: §49]
16. Get an independent review in a fresh session on the required tier: the light tier (the review every slice gets), or the Challenger-grade tier (a deeper review, [§48A](agentic-development-bible.md#48a-implementation-review-independent-per-slice)) where the slice touches money, tenancy, authorisation, an immutable column, lifecycle state or the test harness. [traces: §48A]
17. Update the module document. [traces: §0]
