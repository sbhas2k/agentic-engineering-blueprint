# Start Small

Start with the core of the method, and add the other practices later, when you run into the problem each one solves. [new in the public edition]

Section numbers such as §0 or §44 refer to sections of [agentic-development-bible.md](agentic-development-bible.md): open that file and search for the section number, for example "44.". [new in the public edition]

The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Minimum Viable Adoption

Start with these four practices, before anything else. [new in the public edition]

1. Before starting a change, state its route and the steps you skip: the Change Router (the part of [§0](agentic-development-bible.md#0-one-page-operating-guide) that sorts changes by size and risk) puts a change on route 1 (trivial or low risk), route 2 (a normal feature that fits the existing architecture) or route 3 (a new module, a major revamp, an architecture change or a security-critical change), and route 1, for example, skips the confidence check. [traces: §0]
2. Have the agent write the proofs first, and make sure you see them fail on the unchanged code: a proof is a check written before the change, and only a proof seen to fail on the unchanged code counts. [traces: §44, §82.1]
3. On route 2 (a normal feature) and route 3 (a new module, a major revamp or a risky change), review each slice in a fresh session (route 1 has no slice review, except a hotfix on any route or where the risk check of §0 calls for one) and prefer a reviewer from a different model family (the models of one maker) than the implementer's, per the family rule of [§82.3](agentic-development-bible.md#823-reviewer-family). [traces: §48A, §82.3]
4. When you commit, name the files, as in `git commit -m "message" -- path1 path2` (stage a new file first with `git add path`), and never use `git add -A`, which sweeps in everything. [traces: §49]

In these practices a slice is one coherent deliverable inside a larger piece of work, and a fresh session is a new agent that has not seen the conversation in which the work was written; the [glossary](agentic-development-bible.md#glossary) in agentic-development-bible.md defines both. [new in the public edition]

## If You Hit a Problem

When one of these problems shows up, read the section named for it and adopt its practice. [new in the public edition]

| Problem | Section to read | What it gives you |
|---|---|---|
| A check passes but nobody ever saw it fail | [§0A](agentic-development-bible.md#0a-the-defect-class-this-method-defends-against) | The defect class and the four rules that follow it |
| Documents drift from the code they describe | [§8](agentic-development-bible.md#8-artifact-staleness) | The verification marker and when a document is suspect; [documentation upkeep](documentation-upkeep.md#an-example) shows how to check what changed |
| A release breaks and there is no way back | [§38](agentic-development-bible.md#38-m8--detailed-plan) | The rollback considerations carried in the plan |
| A fix is attempted before the cause is known | [§48B](agentic-development-bible.md#48b-confidence-gate) | A confidence check (0.90 or higher) before each piece of implementation |
| Problems found outside the current piece of work are quietly fixed, or deferred work has no home | [§87](agentic-development-bible.md#87-register-and-governance) | The register: the list of what is owed, one entry each with an owner and a state, and its views |
| Whether a change needs a challenge is unclear | [§34](agentic-development-bible.md#34-m4--challenger-review) | The Challenger: a reviewer whose job is to find what is wrong with a plan, and the verdicts it must give |
