# Skills

A skill is a folder with a `SKILL.md` file that an agent tool loads when you ask for it.

| Skill | What it does |
|---|---|
| [walkthrough](walkthrough/SKILL.md) | an agent takes you through a manual check one item at a time and records your verdict |

From its `## Role` heading on, `walkthrough/SKILL.md` has the same instructions as [templates/walkthrough-guide.md](../templates/walkthrough-guide.md), because the file is built from that template; above the heading it adds its own header and the path of the Bible.

## Before you start

A walk needs a walkthrough document, and you do not write it during the walk. Before the walk, a separate agent does the pre-check: it fills in a copy of [templates/walkthrough.md](../templates/walkthrough.md), runs every check it can script, writes PASS, FAIL or CAN'T-SCRIPT (it could not be scripted) for each one with what it read and its screenshots, and commits that file ([§45](../agentic-development-bible/agentic-development-bible.md#45-manual-verification-rule), step 1).

The document names the address of your app, on a port set aside for agents, and the desktop and mobile widths. Record those ports and widths in [Appendix P.1](../agentic-development-bible/agentic-development-bible.md#p1-machines-and-ports) of your copy of the Bible. The app must already be running, because the Guide never starts it.

## Install

Copy the `walkthrough/` folder into your tool's skills folder. For Claude Code, use the project skills folder that its documentation names.

Also copy `agentic-development-bible/` and `templates/` into your project's top folder, so that `agentic-development-bible/agentic-development-bible.md` is there, because the skill refers to it.

## Start it

Open a new agent session, one that neither made the change nor ran the pre-check. In a tool with slash commands:

```text
/walkthrough docs/testing/<name>_walkthrough.md
```

In any other tool that loads skills, say: walk me through `docs/testing/<name>_walkthrough.md`.

The Guide shows you one check at a time. Send a screenshot, ask it to check for itself, or give your verdict. It keeps a log beside the walkthrough document with your verdicts and replies, commits that log by its path, and never pushes. If you stop halfway, start it again with the same document.

## If your tool has no skills

Paste [templates/walkthrough-guide.md](../templates/walkthrough-guide.md) as the prompt in a new session, with `<walkthrough document>` replaced by your file's path.
