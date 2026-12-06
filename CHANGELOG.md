# Changelog

## 1.0.1 - 2026-12-06

Editorial release; no rule changes. The README now starts with one task to try (get the files, send a prompt), then the choice of path, and the pointer for your agent's instruction file comes after the first task. Repeated passages are removed, the existing-project path is split into a light start and full adoption, and terms such as lane and slice are explained where they first appear. The two bug-fix prompts in the worked example match the README.

## 1.0.0 - 2026-11-29

First public edition. The method began as a private Bible; the README ([Status and versioning](README.md#status-and-versioning)) says how this edition was derived from it.

What this edition contains:

- The Bible: [agentic-development-bible.md](agentic-development-bible/agentic-development-bible.md), the whole method as one document.
- Six appendices new in this edition: [R](agentic-development-bible/agentic-development-bible.md#appendix-r), model and context separation; [G](agentic-development-bible/agentic-development-bible.md#appendix-g--agent-safety-and-security-gates), agent safety and security gates; [H](agentic-development-bible/agentic-development-bible.md#appendix-h--humans-in-the-loop), humans in the loop; [V](agentic-development-bible/agentic-development-bible.md#appendix-v--verification-supplements), verification supplements; [S](agentic-development-bible/agentic-development-bible.md#appendix-s), the command-set mapping (each phase mapped to a command of one command set); and [E](agentic-development-bible/agentic-development-bible.md#appendix-e), the role-to-tier mapping (the tier of model each role needs).
- Getting started: [quick-start.md](agentic-development-bible/quick-start.md), [start-small.md](agentic-development-bible/start-small.md) and [instruction-file-index.md](agentic-development-bible/instruction-file-index.md) (the agent-instruction file as an index).
- Handling a change: [bug-fix-protocol.md](agentic-development-bible/bug-fix-protocol.md) (bug fixes and hotfixes), [change-classes.md](agentic-development-bible/change-classes.md) and [register-specification.md](agentic-development-bible/register-specification.md).
- Learning from examples: [worked-example.md](agentic-development-bible/worked-example.md) (a feature lane, then one bug from prompt to closed lane) and [case-studies.md](agentic-development-bible/case-studies.md).
- Running it: [team-use.md](agentic-development-bible/team-use.md), [cost-and-measurement.md](agentic-development-bible/cost-and-measurement.md), [documentation-upkeep.md](agentic-development-bible/documentation-upkeep.md) and [why-and-when-to-use.md](agentic-development-bible/why-and-when-to-use.md) (why it works, and when not to use the method).
- Forms: [templates/](templates/), the standard forms the method prescribes.
- A skill: [skills/](skills/README.md), a ready-made walkthrough skill built from the Guide's role prompt.
- [harnesses/capability-contract.md](harnesses/capability-contract.md), the tool-neutral checklist of capabilities the tool that runs your agents must answer before it carries a lane.
- [CONTRIBUTING.md](CONTRIBUTING.md), how a change is proposed.
- [timefence-adguardhome](https://github.com/sbhas2k/timefence-adguardhome) is the author's own public project, built using this method and published as a reference.
