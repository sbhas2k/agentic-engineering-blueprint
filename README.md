# Agentic Development Bible

The Agentic Development Bible, called the Bible throughout, is one file: [agentic-development-bible/agentic-development-bible.md](agentic-development-bible/agentic-development-bible.md). It is a method for building software with AI coding agents, written down once so that it can be argued with.

It is for solo developers and small teams running coding agents on a real codebase. That means a project with users, data or money attached, or one heading there. The expensive mistake it targets is a change that runs, reports success and is still wrong ([section 0A, the defect class](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against); § means section).

It assumes a repository, a test command, a person who owns the decisions and an AI coding agent that can read files in the repository. Those are the only prerequisites. The method depends on no particular agent or tool, and carries to any agentic development approach.

## Try it on one task

This is a first taste of the method on one task. Step 1 copies files, and the bug and feature prompts in step 2 only analyse and plan: they change no code. The method publishes no cost figures; [cost-and-measurement.md](agentic-development-bible/cost-and-measurement.md) shows how to cap and measure your own. For real work on a new or an existing project, see [Choose your path](#choose-your-path) below.

1. **Get the files.** Download the ZIP from GitHub (Code, then Download ZIP) or use `git clone`, and copy `agentic-development-bible/` and `templates/` into the root of your project, and `harnesses/` too if you want to check that your agent tool has the capabilities the method needs.

2. **Send a prompt.** Pick the one below that fits your task. Copy it, replace the `<brackets>` with your details, and send it to your agent as the first message of a new session. The prompts name the Bible file, so nothing else is needed for this first try.

Each prompt makes the agent state a **route** first, which says how big and risky the change is: route 1 for a small, low-risk change, route 2 for a normal feature, route 3 for a new module, a major revamp or an architecture change. The steps of each route are under [What the routes involve](#what-the-routes-involve).

### Prompt: fix a bug

Copy this, fill in the `<brackets>`, and send it:

```text
Follow the Agentic Development Bible in agentic-development-bible/agentic-development-bible.md
and the steps in agentic-development-bible/bug-fix-protocol.md. Read section 0 and the bug-fix
steps before you act, and other sections only as the route names them.

The bug: <what happened, what you expected, and where in the code if you know>

State the route, the skipped phases, and whether the risk check applies, first.
Phase: analysis and planning only, as the route requires. If the route has a plan, write it to
docs/work/plans/<short-name>_plan.md. Do not change any code.
If a decision is not already ruled, stop and ask me.
```

**What happens next:** the agent follows route 1 for a small bug with a known cause, otherwise route 2, or route 3 where §0 says so.

### Prompt: add a feature

```text
Follow the Agentic Development Bible in agentic-development-bible/agentic-development-bible.md.
Read section 0 and the sections the route names before you act.

The feature: <what it should do, for whom, and any limits>

State the route and the skipped phases first.
Phase: analysis and planning only, as the route requires. If the route has a plan, write it to
docs/work/plans/<short-name>_plan.md. Do not change any code.
If a decision is not already ruled, stop and ask me.
```

**What happens next:** the agent follows route 2 if the feature fits the existing design, and route 3 for a new module, major revamp or architecture change.

### Prompt: make a small change

```text
Follow the Agentic Development Bible in agentic-development-bible/agentic-development-bible.md, section 0. I expect route 1.

The change: <what to change and where>

State the route, the skipped phases, and whether the risk check applies, before you start.
If it is not route 1, say so and stop.
```

**What happens next:** the agent follows route 1. A review is needed only if the risk check in §0 requires it, for example when the change touches money, tenancy or authorisation.

### After the agent replies

Read its answer and reply to its questions in the same session; it records your ruling. On routes 2 and 3 you then send the next prompt in a new session for the fix, and open another new session for the review, so the agent that wrote the code does not review its own work. On route 1, tell it to continue: the diagram below shows the rest. [Who does what in the bug fix](agentic-development-bible/worked-example.md#who-does-what-in-the-bug-fix) maps every step and prompt of one bug in a single table, and [Example 2 of worked-example.md](agentic-development-bible/worked-example.md#example-2--fix-a-bug-a-request-with-no-api-key-crashes-the-limiter) shows the full form of every prompt for one bug, from the first prompt to the closed lane. To make the method the default in every session, [add the pointer](#make-it-permanent-add-the-pointer).

### Make it permanent: add the pointer

For later tasks, add this pointer to the file your agent reads at the start of every session (AGENTS.md or CLAUDE.md, or whichever instruction or rules file your tool or CLI reads; create it at the repository root if you have none). It is a pointer, not a copy: do not paste the Bible itself. With it in place the agent is told where the method lives at the start of every session, so you do not need to repeat that in each prompt. Paste the snippet as it is. Its one unusual term, KEEP LOCAL, marks a deliberate local exception that you record in docs/DEVIATIONS.md; ignore it until you need one.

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

To check, start a new session and ask the agent where the method for this project lives; if it cannot say, the file was not loaded. If your agent ignores the file, start a task with "for this feature, follow the Bible".

### What the routes involve

This block is for reading, not a prompt. `◄` marks where the prompts above make the agent stop and ask you. A lane is one piece of work that ends in a mergeable state; a slice is one coherent part of a lane, built and reviewed before the next.

```text
Route 1  small, low risk:   analyze ◄ → fix (failing test first, for a bug) → test
                            → manual check if it applies → commit
                            → review only if the risk check requires it
Route 2  normal feature:    analyze → plan ◄ → confidence check → failing tests first → build
                            → test → manual check if it applies → reflect → commit
                            → fresh-session review → fix round → update docs
                            (a Challenger before building, if money, lifecycle, tenancy or an immutable column is involved)
Route 3  new module, major revamp, architecture change: the full pipeline in §0
                            questions, research, challenge, your approval of the architecture ◄, plan ◄,
                            then each slice built and reviewed, then an audit
```

## Choose your path

| You want | Go to |
|---|---|
| A **new project** from scratch | [quick-start.md](agentic-development-bible/quick-start.md) |
| To start on an **existing project** | Apply the four practices of [start-small.md](agentic-development-bible/start-small.md) to your next change, then use [Try it on one task](#try-it-on-one-task) for each change. |
| To adopt the method fully on an **existing project** | Recover its baseline first with Part I of the Bible ([§15 to §30](agentic-development-bible/agentic-development-bible.md#part-i--existing-unstructured-project-workflow)), before changing anything: it freezes the starting point, indexes the repository, inventories its documents and tests, and recovers the architecture. To see how your repository differs from the recommended layout, ask: "Read §7 of agentic-development-bible/agentic-development-bible.md, compare it with this repository, list what is missing, and create nothing yet." Then fill in [Project values](#project-values) and use [Try it on one task](#try-it-on-one-task) for each change. |
| The **smallest useful adoption** | The four practices in [start-small.md](agentic-development-bible/start-small.md), the parts worth keeping even if you keep nothing else: state the route, write the tests first, have each slice reviewed independently on routes 2 and 3, commit by path |
| The **whole method** | Begin with [§0, the operating guide (about 190 lines)](agentic-development-bible/agentic-development-bible.md#0-one-page-operating-guide), [§0A, the defect class it defends against](agentic-development-bible/agentic-development-bible.md#0a-the-defect-class-this-method-defends-against) and [§81, the golden rules](agentic-development-bible/agentic-development-bible.md#81-golden-rules), and read other sections when a task needs them. You do not need to read it all at once, but reading all of it is encouraged. Words you do not know are in the [glossary](agentic-development-bible/agentic-development-bible.md#glossary); what § and the source tags mean, and how to read the rest of the Bible, is in [How to read this](agentic-development-bible/agentic-development-bible.md#how-to-read-this). |
| You already run agents on a **long project** | Read [Why this Bible](#why-this-bible), then the three sections named in the row above, then [cost-and-measurement.md](agentic-development-bible/cost-and-measurement.md) (how to cap and measure the cost) and [when not to use it](agentic-development-bible/why-and-when-to-use.md#when-not-to-use-it). |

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

## What it gives

The Bible governs how work is done on a project: which roles exist, what each of them may decide, and what evidence a change must carry before it is allowed to close. It is not a prompt library and it is not a framework.

Three ideas carry most of it.

- **Roles are separated from models.** The rules name roles such as a Builder, an Implementer, a Reviewer, a Challenger and an Owner; the full list is in [§82](agentic-development-bible/agentic-development-bible.md#82-roles-and-profiles). Which model fills each role lives in one project list, so swapping a model is an edit to that list and never an edit to a rule. A review by the same model that wrote the code must be labelled, so nobody mistakes it for an independent review ([§1](agentic-development-bible/agentic-development-bible.md#1-core-philosophy), [§11](agentic-development-bible/agentic-development-bible.md#11-session-policy), [Appendix R](agentic-development-bible/agentic-development-bible.md#appendix-r)).
- **Proofs come first.** A proof bent to fit a patch proves the patch, not the change.
- **An automated gate counts only once it has been seen failing.** Writing a rule in a document does not stop bad code. The method asks you to turn the rule into an automated check, and to see that check fail on bad code first. The gates meant here are such automated checks: a test, a linter or a CI job.

Two more points:

- **The Challenger.** A reviewer who looks for what is wrong with a plan. It must answer RETAIN, CHANGE or REJECT (keep the plan, change it, or drop it), and it must show a run for every problem it reports. It also lists what it suspected but found not real ([§34](agentic-development-bible/agentic-development-bible.md#34-m4--challenger-review)).
- **Evidence.** A tool saying "done" is not proof until you read the result back. A passing check is evidence, not a verdict ([§47A](agentic-development-bible/agentic-development-bible.md#47a-evidence-rules), [§45](agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule)).

## Project values

In your copy of the Bible, replace each [Appendix P](agentic-development-bible/agentic-development-bible.md#appendix-p--project-values) guidance line with your project's values. In P.4 (tools and gates), write `none` for each tool or gate you do not use. A blank value means a decision not yet made; tell your agent to ask you for any blank value instead of guessing.

## Contents

In `agentic-development-bible/`, next to the Bible:

- **Getting started:** [quick-start.md](agentic-development-bible/quick-start.md) (a new project), [start-small.md](agentic-development-bible/start-small.md) (four practices, then a table of problems and the section for each) and [instruction-file-index.md](agentic-development-bible/instruction-file-index.md) (the instruction file as an index; carries the pointer snippet).
- **Handling a change:** [bug-fix-protocol.md](agentic-development-bible/bug-fix-protocol.md) (bug fixes and hotfixes), [change-classes.md](agentic-development-bible/change-classes.md) (the route and proof for each special change) and [register-specification.md](agentic-development-bible/register-specification.md) (the register of work owed).
- **Examples:** [worked-example.md](agentic-development-bible/worked-example.md) (a feature, then a bug, from first prompt to closed lane) and [case-studies.md](agentic-development-bible/case-studies.md) (six defect classes, and one illustrative review that shared its implementer's mistake).
- **Running it:** [cost-and-measurement.md](agentic-development-bible/cost-and-measurement.md) (budget, turn cap, measurement), [why-and-when-to-use.md](agentic-development-bible/why-and-when-to-use.md) (why it works, and when not to use it), [team-use.md](agentic-development-bible/team-use.md) (team rules) and [documentation-upkeep.md](agentic-development-bible/documentation-upkeep.md) (review trigger and archive rule for durable documents).

Elsewhere: [templates/](templates/) (the standard forms), [harnesses/capability-contract.md](harnesses/capability-contract.md) (the checklist of capabilities a tool must answer before it carries a lane), [skills/](skills/README.md) (a ready-made walkthrough skill) and [CONTRIBUTING.md](CONTRIBUTING.md) (how a change to a binding rule is proposed, challenged and released).

The Bible's appendices include [R](agentic-development-bible/agentic-development-bible.md#appendix-r) (model and context separation), [G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates) (agent safety and security gates), [H](agentic-development-bible/agentic-development-bible.md#appendix-h--humans-in-the-loop) (humans in the loop), [V](agentic-development-bible/agentic-development-bible.md#appendix-v--verification-supplements) (verification supplements), [S](agentic-development-bible/agentic-development-bible.md#appendix-s) (command-set mapping) and [E](agentic-development-bible/agentic-development-bible.md#appendix-e) (role-to-tier mapping).

## Relationship to SuperClaude

The command set this method's phases are named after is SuperClaude_Framework, distributed under the MIT licence: https://github.com/SuperClaude-Org/SuperClaude_Framework.

This project is not affiliated with, and not a fork of, SuperClaude_Framework. It began as the private SuperClaude Development Bible, through four internal versions.

SuperClaude is optional; installing it is your choice. The method names phases and roles, not commands. [Appendix S](agentic-development-bible/agentic-development-bible.md#appendix-s) maps each phase to a SuperClaude command for readers who already use that command set; without it, run each phase by prompt, giving the agent the phase's section and its output path.

## Status and versioning

1.0.1, a revision of the first public edition (1.0.0). Versioning is semantic from here on; [CONTRIBUTING.md](CONTRIBUTING.md) says what each level means. The Bible is derived from the private edition section by section: most sections are carried over after mechanical rewriting and removal of private notes, and the sections rewritten by hand and the parts written for this edition are listed in [How to read this](agentic-development-bible/agentic-development-bible.md#how-to-read-this).

## Roadmap

Later, `protocols/` will hold the Builder and Challenger protocols, `harnesses/` tool-specific guides, and `examples/` more worked examples. These are named here, not created.

Known gaps: flaky tests and suite growth, and container isolation for parallel lanes. [Appendix G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates) stops at the session and the repository: runtime security operations — monitoring, incident programmes, compliance frameworks — are out of scope for this edition.

## Built with this method

[timefence-adguardhome](https://github.com/sbhas2k/timefence-adguardhome) is the author's own public project, built using this method. It is a reference for how the method looks when applied to a real codebase.

## License

Reusing sections inside your own private agent-instruction files is welcome; a link back is appreciated. This states intent; it does not change the licence.

Copyright sbhas2k. Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0); see LICENSE.
