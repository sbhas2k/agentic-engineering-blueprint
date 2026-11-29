# Documentation Upkeep

Durable documents (docs meant to stay true, such as a README or a module doc) go stale as the code they describe moves, and the method treats a document that was true at one commit as evidence about that commit only. [traces: §8]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Owner and trigger per durable doc

Each durable doc's review trigger is tied to its module's paths (the files it describes) changing after the verification marker (the frontmatter shown in the example below), not to a calendar. [traces: §8]
A durable artifact carries a verification marker, and a module path that changed materially after the marker makes the document suspect (not to be relied on) until it is revalidated (checked against the live code, fixed if needed, and the marker updated). [traces: §8]
A plan, report or other working artifact in the working set that has been neither edited nor cited by a live plan, report or module doc for the project's set period (one quarter by default, set in the project values, [Appendix P.2](agentic-development-bible.md#p2-paths)) is archived rather than edited. [new in the public edition]
The owner of an archived artifact is named beside it (a name beside the file, for example an Owner line under its title). [new in the public edition]
A durable doc is never archived for silence but is suspect (not to be relied on) until it is revalidated. [traces: §8]
A stale document is not authoritative (do not cite it as current truth). [traces: §8]
Pruning retires a file through `docs/archive/` in a commit by path (naming the files) with a message flag (`git commit -m`). [traces: §7, §49]
The commit message states why the file is pruned. [new in the public edition]

## Where upkeep lands

A lesson from a lane (one unit of work) lands in a governed document (the Bible, its companions, a module doc or `DESIGN.md`) at lane close (when the lane's work ends), not only in chat or in agent memory. [traces: §92]
A project skill (a repeated procedure you have encoded for your agent; if you keep none, this does not apply) is a governed artifact with an owner: one that references removed paths, or that lacks a safety precondition, is fixed or retired rather than left runnable. [traces: §14.4]
The register's (the list of what is owed, see [register-specification.md](register-specification.md)) derived views (views built from it; if you keep no register, this does not apply) are generated, never hand-edited, and are rebuilt and checked immediately before the commit that lands them. [traces: §87]
Before release, every module document is clearly marked VERIFIED or NOT VERIFIED (the status line of the marker shown in the example below). [traces: §63]

## An example

```text
# the verification marker, at the top of a durable doc (frontmatter)
---
verified_at: <git-commit-sha>
verified_on: <yyyy-mm-dd>
status: VERIFIED
---

# has anything this doc describes changed since the marker? (an empty answer means no)
git log --oneline <verified_at>..HEAD -- <the module's paths>

# pruning a stale plan: move it, then commit both paths with a message
git mv docs/work/plans/old_plan.md docs/archive/
git commit -m "prune: archive old_plan.md, no live document cites it" -- docs/work/plans/old_plan.md docs/archive/old_plan.md
```
