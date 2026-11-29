# Agentic Development Bible

The Agentic Development Bible, called the Bible throughout, is one file: [agentic-development-bible/agentic-development-bible.md](agentic-development-bible/agentic-development-bible.md). It is a method for building software with AI coding agents, written down once so that it can be argued with.

**Start here:** you do not need to read the whole Bible at once, but reading all of it is encouraged for a complete understanding. Begin with [§0, the one-page operating guide](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide) and [§0A, the defect class it defends against](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against). Then use [start-small.md](agentic-development-bible/start-small.md) for the smallest useful adoption, or [quick-start.md](agentic-development-bible/quick-start.md) for a new project, and read other sections when a task needs them. In the companion pages and the other places listed under [What it is](#what-it-is), rule sentences end with a short tag such as `[traces: §43]` (the rule comes from section 43 of the Bible) or `[new in the public edition]` (it was written for this edition). Most of the Bible's own text, the templates and the skill have no tags; an untagged rule there still applies. Words you do not know are defined in the [glossary](agentic-development-bible/agentic-development-bible.md#glossary) at the end of the Bible.

## Why this Bible

This Bible is for **persistent development**: keeping a project on course across many sessions, not only getting its first version working.

A coding agent cannot be relied on to remember earlier sessions, and it can lose track during long work. As a project grows:

- **It can lose track of the design:** what the application should do, and its technical architecture (how it is built). Small changes can move it away from what was agreed.
- **It can fix one thing and reopen another:** a new change can bring back a fixed problem or break a working feature.

The method keeps this knowledge in the repository, not only in the chat:

- Architecture and module documents record the design and how each part works. A session checks that they are current before relying on them.
- A better design does not replace the agreed one until the owner approves it.
- A fix starts with a proof, usually a test that fails before the fix. Keep that proof so it can catch the problem if it returns. When a change is reviewed, removing or renaming a test must be justified.
- The register records work still owed. Before planning, a session reads the open entries for the areas it will change.

**These safeguards are not automatic guarantees.** People and agents must follow them. A proof catches a returning problem only when it runs and checks the affected behaviour. The full test suite does not run after every slice, so some breaks may be found later.

For more on the reasoning, see [Why and When to Use the Method](agentic-development-bible/why-and-when-to-use.md).

## What it is

[`agentic-development-bible/agentic-development-bible.md`](agentic-development-bible/agentic-development-bible.md) is one document, read in order, that governs how work is done on a project: which roles exist, what each of them may decide, and what evidence a change must carry before it is allowed to close. It is not a prompt library and it is not a framework. It is the method a team of agents follows, kept in version control beside the code it governs.

Three ideas carry most of it.

- **Roles are separated from models.** The rules name roles such as a Builder, an Implementer, a Reviewer, a Challenger and an Owner; the full list is in [§82](agentic-development-bible/agentic-development-bible.md#82-roles-and-profiles). Which model fills each role lives in one project list, so swapping a model is an edit to that list and never an edit to a rule.
- **Proofs come first.** A change starts with a proof, a test or check you write first, that fails on the unchanged code. A proof bent to fit a patch proves the patch, not the change.
- **An automated gate counts only once it has been seen failing.** Writing a rule in a document does not stop bad code. The method asks you to turn the rule into an automated check, and to see that check fail on bad code first. The gates meant here are such automated checks: a test, a linter or a CI job.

Wherever this text says "agent-instruction file", read whatever your tool uses for standing instructions: AGENTS.md or CLAUDE.md, or whichever instruction or rules file your tool or CLI reads. The method depends on no particular agent or tool, and carries to any agentic development approach.

Rule sentences in Appendices R, G, H and V, in the companion documents (listed under Status and versioning), in [CONTRIBUTING.md](CONTRIBUTING.md) and in the [harness capability contract](harnesses/capability-contract.md) end with a tag, and so does one line in [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide): `[traces: §N]` names the section or sections of the Bible the sentence is drawn from, and `[new in the public edition]` marks a sentence that has no source section and was written for this edition.

## Who it is for

Solo developers and small teams running coding agents on a real codebase. That means a project with users, data or money attached, or one heading there. The expensive mistake is a change that runs, reports success and is still wrong.

It assumes a repository, a test command, a person who owns the decisions and an AI coding agent that can read files in the repository. Nothing else is needed to start.

## What is distinctive

- **Roles, not models.** The rules talk about roles (for example Builder, Reviewer, Challenger), not named models. A review by the same model that wrote the code must be labelled, so nobody mistakes it for an independent review ([§1](agentic-development-bible/agentic-development-bible.md#1-core-philosophy), [§11](agentic-development-bible/agentic-development-bible.md#11-session-policy), [§82](agentic-development-bible/agentic-development-bible.md#82-roles-and-profiles), [Appendix R](agentic-development-bible/agentic-development-bible.md#appendix-r)).
- **The problem it targets.** Not crashes. Code that runs, reports success and is still wrong ([§0A](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against)).
- **The Change Router.** Every change takes one of three routes, chosen by its size and risk: route 1 for a trivial or low-risk change, route 2 for a normal feature that fits the existing architecture, route 3 for a new module, a major revamp, an architecture change or a security-critical change. You state the route before work starts ([§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide)).
- **The Challenger.** A reviewer who looks for what is wrong with a plan. It must answer RETAIN, CHANGE or REJECT (keep the plan, change it, or drop it), and it must show a run for every problem it reports. It also lists what it suspected but found not real ([§34](agentic-development-bible/agentic-development-bible.md#34-m4--challenger-review)).
- **Evidence.** A tool saying "done" is not proof until you read the result back. A passing check is evidence, not a verdict ([§47A](agentic-development-bible/agentic-development-bible.md#47a-evidence-rules), [§45](agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule)).

## How to use this

First get the files: on GitHub use Code, then Download ZIP (or `git clone`), and copy `agentic-development-bible/` and `templates/` into your repository, and `harnesses/` too if you will use the harness checklist. Then add a short pointer to the file your agent reads at the start of every session (AGENTS.md or CLAUDE.md, or whichever instruction or rules file your tool or CLI reads; create it at the repository root if you have none). The snippet below is a pointer, not a copy: it tells the agent where the method lives and to load only what a task needs. Do not paste the Bible itself. With it in place the agent knows the method without being told in each prompt. To check, start a new session and ask the agent where the method for this project lives; if it cannot say, the file was not loaded. If your agent ignores the file, start a task with "for this feature, follow the Bible".

```text
## How work is done
This project follows the method in
agentic-development-bible/agentic-development-bible.md.
The Bible governs how work is done here; unless the deviation log
(docs/DEVIATIONS.md, Bible §92) records a KEEP LOCAL for the difference,
the Bible wins.
Load only the sections a task needs (Bible §10, §12): start from §0,
then read the sections the route names. Do not copy the Bible into this file.
Project values (machines, paths, profiles, gates) live in this project's
copy of Appendix P (in
agentic-development-bible/agentic-development-bible.md).
```

The deviation-log line lets you keep a deliberate local exception to a rule: you record it in the deviation log (docs/DEVIATIONS.md, [§92](agentic-development-bible/agentic-development-bible.md#92-deviations-and-lesson-capture)) and mark it KEEP LOCAL.

If your project already exists, start with Part I of the Bible, from [§15](agentic-development-bible/agentic-development-bible.md#15-objective): ask your agent to index the repository and recover its current state before changing anything.

### Start in an hour

Read [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide) and [§0A](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against). Then take the smaller start in [start-small.md](agentic-development-bible/start-small.md), or, for a new project, [quick-start.md](agentic-development-bible/quick-start.md).

1. Read [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide), [§0A](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against) and [§81](agentic-development-bible/agentic-development-bible.md#81-golden-rules). The one-page guide, the defect class and the golden rules are the shape of everything else.
2. Ask your agent to create the [§7](agentic-development-bible/agentic-development-bible.md#7-directory-structure) layout if it is missing, or to compare your repository with [§7](agentic-development-bible/agentic-development-bible.md#7-directory-structure) and list what differs; you decide what to adopt. For example: "Read §7 of agentic-development-bible.md, compare it with this repository, list what is missing, and create nothing yet." The layout is one architecture document, one document per module, a plan and a report per lane (a lane is one unit of work that ends in a mergeable state), and a register for what is owed (a list of open findings, each with an owner, a state and the condition that closes it).
3. In your copy of the Bible, replace each [Appendix P](agentic-development-bible/agentic-development-bible.md#appendix-p--project-values) guidance line with your project's values:

   | Heading | Guidance |
   |---|---|
   | P.1 Machines and ports | which hosts and ports agents may use, which machines are test slots (a test slot is a machine where tests may run, for example a CI runner such as a GitHub Actions runner, your own machine, or a remote machine; each machine is one slot, [§84](agentic-development-bible/agentic-development-bible.md#84-test-slots-and-machine-limits)) with the most agents and workers each may run and the least free memory it must keep, which machines are yours alone, and the screenshot widths, desktop and mobile (mobile evidence comes from device emulation), for the browser pre-check ([§45](agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule)) |
   | P.2 Paths | where each [§7](agentic-development-bible/agentic-development-bible.md#7-directory-structure) artifact lives, if you moved it, the release directory `<release-dir>` ([§62](agentic-development-bible/agentic-development-bible.md#62-release-principle)), which has no default (for example `release/`), and the period after which an unmaintained working artifact is archived (one quarter by default) |
   | P.3 Profiles | which model fills each role, which model maker's models (the family) you use most, the designated Challenger model, and each model's capability tier (how strong it is rated, for example strongest, general, or fast and cheap) with the date it was placed ([Appendix R](agentic-development-bible/agentic-development-bible.md#appendix-r)5) |
   | P.4 Tools and gates | fill in the ones you use and write `none` for the rest (`none` is a decision, a blank is not): the lint selection, architecture tests, the register view tool (it rebuilds the register's views, [§87](agentic-development-bible/agentic-development-bible.md#87-register-and-governance)), the slot chooser (it picks which test slot a run uses, [§84](agentic-development-bible/agentic-development-bible.md#84-test-slots-and-machine-limits)), the orchestration harness (it dispatches agents and waits for them, [§83](agentic-development-bible/agentic-development-bible.md#83-orchestration-harness)), the secret scanner ([Appendix G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates)) and the project's test-harness rule ([§46](agentic-development-bible/agentic-development-bible.md#46-test-command)) your commits must pass |
   | P.5 Promotion | how a change reaches production, and who triggers each step |
   | P.6 Project skills | the repeated procedures you have encoded, what each cannot see, and the pinned plugins, skills and tool servers ([Appendix G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates)) |
   | P.7 Data | the data-handling rules for each environment |

   A blank value means a decision not yet made. Tell your agent to ask you for any blank value instead of guessing.

4. Later, once steps 1 to 3 are done (this one is a whole feature, not part of the hour), run one normal feature (a route-2 change) through [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide) end to end:
   1. analyse and plan;
   2. check your confidence: the threshold is 0.90 or higher ([§48B](agentic-development-bible/agentic-development-bible.md#48b-confidence-gate));
   3. write the tests first and watch them fail;
   4. implement, then run the tests;
   5. verify by hand where it applies;
   6. reflect, writing the checklist in the [lane report](templates/lane-report.md) (the record of this piece of work);
   7. commit by path (name the files; never add everything);
   8. have it reviewed in a fresh session (a new agent that has not seen your conversation); if the verdict is FIX-REQUIRED, fix the findings, writing a failing proof for each first, and have the fix reviewed until the verdict is DONE;
   9. update the module document.

That is enough to feel where the method is heavier than your project needs. The four practices of start-small.md (stating the route for each change, writing the tests first, an independent review, and committing by path: [§0](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide), [§44](agentic-development-bible/agentic-development-bible.md#44-automated-test-authorship-rule), [§48A](agentic-development-bible/agentic-development-bible.md#48a-implementation-review-independent-per-slice), [§49](agentic-development-bible/agentic-development-bible.md#49-commit)) are the parts worth keeping even if you keep nothing else.

## Relationship to SuperClaude

The command set this method's phases are named after is SuperClaude_Framework, distributed under the MIT licence: https://github.com/SuperClaude-Org/SuperClaude_Framework.

This project is not affiliated with, and not a fork of, SuperClaude_Framework.

This began as the private SuperClaude Development Bible, through four internal versions; this is its public edition, and its phase names follow the SuperClaude command set.

SuperClaude is optional; installing it is your choice. The method names phases and roles, not commands. [Appendix S](agentic-development-bible/agentic-development-bible.md#appendix-s) maps each phase to a SuperClaude command for readers who already use that command set: with it installed, the phase commands in [Appendix S](agentic-development-bible/agentic-development-bible.md#appendix-s) work as written, except the ones its command guards mark Not used or Replaced; without it, run each phase by prompt, giving the agent the phase's section and its output path.

## Status and versioning

1.0.0, the first public edition. Versioning is semantic from here on: a major version when a binding rule changes, a minor one when a rule is added, a patch when wording changes without changing what the rule requires.

[agentic-development-bible.md](agentic-development-bible/agentic-development-bible.md) is derived from the private edition section by section: most sections are carried over after mechanical rewriting of paths, names and commands and removal of private notes (§3, §8, §10, §11, §27, §29, §42, §43, §44, §47 and §81 also have additions or corrections), plus the index tables of [Appendix T](agentic-development-bible/agentic-development-bible.md#appendix-t--templates), two dropped sections and one dropped appendix, each marked as such, and one moved to [Appendix S](agentic-development-bible/agentic-development-bible.md#appendix-s); 26 sections were rewritten by hand to remove private detail while keeping their rules, and are listed in the preamble; the preamble, the appendices R, G, H, V, S and E, the glossary and every sentence tagged [new in the public edition] were written for this edition.

## Roadmap

In 1.0.0, `agentic-development-bible/` holds the Bible, with six appendices new in this edition (R, G, H, V, S, E); every new rule in R, G, H and V is marked as such:

- [Appendix R](agentic-development-bible/agentic-development-bible.md#appendix-r) separates the choice of model from the choice of context for each role.
- [Appendix G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates) sets out the safety and security gates for an agent session; its scope stops at the session and the repository, and runtime security operations — monitoring, incident programmes, compliance frameworks — are out of scope for this edition.
- [Appendix H](agentic-development-bible/agentic-development-bible.md#appendix-h--humans-in-the-loop) sets out the humans in the loop: who holds the verdict and what a human review must record.
- [Appendix V](agentic-development-bible/agentic-development-bible.md#appendix-v--verification-supplements) collects the verification supplements for test doubles, time-triggered behaviour, a run without CI and browser tests.
- [Appendix S](agentic-development-bible/agentic-development-bible.md#appendix-s) is the command-set mapping, and [Appendix E](agentic-development-bible/agentic-development-bible.md#appendix-e) is the role-to-tier mapping.

Companion documents in `agentic-development-bible/`:

- [quick-start.md](agentic-development-bible/quick-start.md) is the one-page start for a new project; [start-small.md](agentic-development-bible/start-small.md) is the four-item minimum viable adoption with its table of problems and the section to read for each; [instruction-file-index.md](agentic-development-bible/instruction-file-index.md) describes the instruction file as an index and carries the pointer snippet.
- [bug-fix-protocol.md](agentic-development-bible/bug-fix-protocol.md) carries the normal bug-fix steps and the hotfix section; [change-classes.md](agentic-development-bible/change-classes.md) gives the route and the proof each specialized change class takes; [register-specification.md](agentic-development-bible/register-specification.md) describes the register's entry fields, states, derived views and no-tool minimum.
- [worked-example.md](agentic-development-bible/worked-example.md) holds two examples: one invented lane through the main phases, then one invented bug from the dispatch prompt to the closed lane; [case-studies.md](agentic-development-bible/case-studies.md) walks six defect classes the method defends against, and one illustrative case of a review that shared its implementer's mistake.
- [cost-and-measurement.md](agentic-development-bible/cost-and-measurement.md) sets the budget, the turn cap and the per-lane measurement; [why-and-when-to-use.md](agentic-development-bible/why-and-when-to-use.md) says why the method works and when not to use it; [team-use.md](agentic-development-bible/team-use.md) carries the team rules for a working tree, a pull request and a review per lane; [documentation-upkeep.md](agentic-development-bible/documentation-upkeep.md) gives a durable document its review trigger and its archive rule.

[CONTRIBUTING.md](CONTRIBUTING.md) at the root states how a change to a binding rule is proposed, challenged and released.

Also new in 1.0.0: [templates/](templates/) holds the standard forms — the plan, the lane report, the dispatch, the handoff, the manual walkthrough, the review and the register entry, each the form a section already prescribes, and the Guide's role prompt for [§45](agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule) step 2. [harnesses/capability-contract.md](harnesses/capability-contract.md) is the tool-neutral checklist of operational capabilities a harness must answer before it carries a lane. [skills/](skills/README.md) holds a ready-made walkthrough skill, built from the Guide's role prompt.

Later, `protocols/` will hold the Builder and Challenger protocols, `harnesses/` tool-specific guides, and `examples/` more worked examples. These are named here, not created.

Known gaps, not in 1.0.0: flaky tests and suite growth, and container isolation for parallel lanes.

## Built with this method

[timefence-adguardhome](https://github.com/sbhas2k/timefence-adguardhome) is the author's own public project, built using this method. It is a reference for how the method looks when applied to a real codebase.

## License

Reusing sections inside your own private agent-instruction files is welcome; a link back is appreciated. This states intent; it does not change the licence.

Copyright sbhas2k. Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0); see LICENSE.
