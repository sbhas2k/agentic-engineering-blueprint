# Contributing

This repository is a public edition of a method for building software with coding agents, and a change to its rule text is an amendment to a governing document (a document that sets rules, here the [Bible](agentic-development-bible/agentic-development-bible.md)), which takes the third route (the full pipeline of [§0](agentic-development-bible/agentic-development-bible.md#change-router), which also governs changes to rules). [traces: §0, §92]
A typo, a broken link or a clearer sentence needs none of the steps below: open an issue or a pull request that says what is wrong. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]
A change to a binding rule (a rule that says what the method requires) is proposed as an issue with evidence, challenged (attacked by an independent reviewer, see [§34](agentic-development-bible/agentic-development-bible.md#34-m4--challenger-review)), and released as a major version; a rule added is a minor version, and an editorial change is a patch. [new in the public edition]

## Before you open a change

Read [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide), [§0A](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against) and [§81](agentic-development-bible/agentic-development-bible.md#81-golden-rules) in the [Bible](agentic-development-bible/agentic-development-bible.md) first: the one-page guide, the defect class the method defends against, and the golden rules (the method's core rules) are the shape of everything else. [traces: §0, §0A, §81]
A claim about a rule is checked against the section that holds it, because a stale summary of a rule is not the rule. [new in the public edition]
A change that alters what the method requires is recorded as a deviation (a written departure from the method, see [§92](agentic-development-bible/agentic-development-bible.md#92-deviations-and-lesson-capture)) with what the route said, what was done instead, why and what it cost; the text is amended from that record, not from memory. [traces: §92]

## How a change is shown

A rule change arrives with a proof that fails on the unchanged text and passes once the change lands (a reproduction that shows the old sentence misleading, or a cited section that does not say what the sentence claims). [new in the public edition]

```text
sentence under challenge: "A route-1 change needs a written plan."
cited section: §0 route 1 (analyze, implement, test; no plan step)
failing proof: the sentence says a plan is needed, and §0 lists none for route 1
```
A change to a rule is challenged before it is accepted, and the challenge returns a verdict and an executed reproduction for every finding. [traces: §0, §34]
A slice of work (one coherent deliverable) is committed by path with a message flag (`git commit -m <message> -- <paths>`, after `git add <paths>` for any new file), and an agent never pushes. [traces: §49]

## Licence

By contributing you license your contribution under CC BY 4.0, the licence of this repository ([LICENSE](LICENSE)). [new in the public edition]
