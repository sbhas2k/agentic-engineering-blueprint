# Change Classes

This companion document defines the handling rules for specialized classes of engineering changes. [traces: §0]
This page is a companion to the [Bible](agentic-development-bible.md); if you are new to the method, read [start-small.md](start-small.md) first. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]
Each class takes the route its size and reach give it under the change router ([§0](agentic-development-bible.md#change-router)), and its proof is the proof its route requires. [traces: §0]
If one change fits more than one class, follow the rules of each and take the strictest route. [new in the public edition]

## Refactor

A refactor changes structure while preserving behaviour, so it takes the route its size and reach give it under the change router. [traces: §0]
Whatever the route, the proof of a behaviour-preserving change is green-to-green: characterisation tests (tests that pin what the code does now) observed green on the unchanged code, then green after, with the proof files (the test files) unchanged between the runs. [new in the public edition]
A mutation of the refactored region (a deliberate small break) is applied and observed red, then restored by editing it back, never by `git checkout`, `restore` or `stash` ([§44](agentic-development-bible.md#44-automated-test-authorship-rule)), before the green-to-green pair is trusted, because a proof that was never shown to fail is no data. [traces: §44, §47A]
This is the one exception to the unchanged proof files above: where a refactor renames a spelling the proof files hold, those files may change in that spelling alone, and the rename is recorded in the lane report. [new in the public edition]
A slice (one coherent deliverable inside a lane) runs load (read the minimum context), implement, test, reflect, forward-update, report, commit and review in that order. [traces: §43]

## Dependency and Supply Chain

A patch or minor bump with no security advisory and no new package stays route 1 with the lockfile diff read; a major version, an advisory that the change fixes or that a version being adopted carries, a new dependency, direct or transitive (pulled in by another package), or a build-tool change is route 2: who publishes it, what it runs at install, what it replaces, and the version recorded with the reason. [new in the public edition]
The advisory check is the ecosystem's audit command (for example `npm audit` or `pip-audit`) run against the lockfile (the file that records exact versions), and on route 1 its result and the lockfile diff's added and removed package names (a new package makes it route 2) go in the commit message. [new in the public edition]
A change to the lockfile is a dependency change, even when no other file was edited. [new in the public edition]
A build-tool change is planned with its rollback considerations carried before it runs. [traces: §38]

## Data, Schema, Backfill

1. Expand: the deployed code writes the new shape before the backfill starts, and keeps writing the old shape until the contract step. [new in the public edition]
2. Migrate: rows written while the backfill runs are caught by a re-run that stops at zero rows moved or by writing both shapes at once, and the read-back compares sampled content and not only a count. [new in the public edition]
3. Before the irreversible step (the one that cannot be undone, such as dropping the old column), the restore point (a backup or snapshot you can return to) is taken and a restore is trialled on a copy of the data. [new in the public edition]
4. Contract: the contract step (removing the old shape) runs only after the backfill is complete (a re-run moves zero rows, or both shapes have been written throughout), every reader and writer uses the new shape, that state has been deployed and observed, and the restore trial has passed, and it ships as a separate deploy. [new in the public edition]

```text
# renaming the column orders.total to orders.amount
1 expand:   add the column amount; deploy code that writes both total and amount
2 migrate:  backfill amount from total; re-run until it moves 0 rows; compare sampled values
3 restore:  take a snapshot; restore it onto a copy and check the data
4 contract: once every reader and writer uses amount, deployed and observed, drop total in a separate deploy
```

The review tier for immutable data changes is Challenger-grade. [traces: §48A]
The rollback considerations for a data change are carried in the plan before it runs. [traces: §38]

## Deprecation and Removal

Announce, measure use, remove behind a register entry; use is measured by the call count the readers emit, the number is carried in the register entry that holds the removal, and the removal proof greps every spelling and deletes the tests that asserted the behaviour, each with a reason. [new in the public edition]
A removal of an interface others consume is also a breaking change, handled below. [new in the public edition]
Every spelling is grepped across the codebase before deletion. [traces: §46]
A removal that must wait is carried by a register entry with an owner. [traces: §87]

## Performance

Measure a baseline with the instrument that will judge the result, before the change; re-measure with the same instrument under the same conditions, enough times that the difference exceeds the run-to-run spread (how much the same measurement varies from one run to the next); confirm the difference with a second instrument where one exists, verify perceived performance by hand, and claim only the measured difference. [new in the public edition]
The performance slice is planned in the lane plan before it is made. [traces: §38, §42]
Perceived performance is verified by hand. [traces: §45]

## Spike

Exploratory code lives on a branch that is never merged; its output is a written finding; any code kept is rebuilt through the route its size and reach give it, never by merging the branch. [new in the public edition]
Code rebuilt from a spike arrives in a commit whose red proof precedes the green, so the commit order shows the code was rebuilt proof-first. [traces: §44]
The finding is written into a governed document, not left on the branch. [traces: §92]

## Breaking Change and Contract

A change to an interface others consume is route 2 at least, with a contract test (a test of what the interface now promises) observed red against the old behaviour for the breaking part, and a migration note (what changed and what consumers must do). [new in the public edition]
Consumers inside the codebase are found by the grep of every spelling and owned by the slice under the blast-radius check ([§48B](agentic-development-bible.md#48b-confidence-gate): every file, schema, generated mirror (a generated copy of another file), census pin (a test that pins the count of a set of things) and test spelling the change reaches belongs to the slice). [traces: §46, §48B]
The migration note is part of the slice plan, not an afterthought. [traces: §35, §38]
