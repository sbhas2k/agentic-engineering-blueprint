# Register Specification

A register records what is owed (the obligations) and the architectural drift (the code departing from the documented architecture) that a lane (one unit of work) may not fix in place. [traces: §87]
This page is a companion to the [Bible](agentic-development-bible.md); if you are new to the method, read [start-small.md](start-small.md) first. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Entry fields

Each register entry carries a set of fields with a fixed meaning. [traces: §87]
The core fields are the identifier, the title, the status, the owner (a role or an engineer), the route (the route the work would take), the opened point and the closed point (each a slice or milestone identifier). [new in the public edition]
The body of an entry carries what is owed, its origin (the lane or finding that registered it) and its closer (what discharges it); the entry template is [templates/register-entry.md](../templates/register-entry.md). [new in the public edition]
Identifiers are written as `<PREFIX>-<n>` (the prefix is a short name you choose for an area of the project; the number may carry a slice letter), for example `ORD-004` or `ORD-S2`. [new in the public edition]
Identifiers are cited as text, never as paths, so a rename of the directory cannot break a citation. [traces: §87]
A closer field never carries a placeholder such as `none` or `unassigned`; an unknown closer omits the field, because absence means unknown. [traces: §87]

## Allowed states

An entry holds exactly one status from the allowed set. [new in the public edition]
The allowed states are OPEN and CLOSED. [new in the public edition]
A project may add states of its own, so long as each one means either still owed or discharged. [new in the public edition]
An entry opens as OPEN, and moves to CLOSED only with evidence that its obligation is discharged. [new in the public edition]

| State | Meaning |
|---|---|
| OPEN | the obligation is still owed |
| CLOSED | the obligation is discharged, with evidence |

A manual gate (a check a person does by hand) that closing a tranche (a batch of identifiers a roadmap assigns to one delivery slot) does not discharge is carried by an OPEN identifier of its own before that tranche's entries close. [traces: §87]
In plain words: give an outstanding hand check its own OPEN entry before you close the batch, and do not leave it in the closing note. [traces: §87]

## Derived views

The derived views are generated from the entries, never hand-edited. [traces: §87]
A tool (the register view tool, listed in [Appendix P.4](agentic-development-bible.md#p4-tools-and-gates)) rebuilds the views, and its build plus its own check runs immediately before a by-path commit. [traces: §87]
The primary derived view lists the OPEN entries, ordered by route. [new in the public edition]
A tool can also generate a status index (every identifier with its status) and a tranche rollup (the entries each tranche covers, with their status); where the Bible asks for either view and you have no tool, read the register files instead. [new in the public edition]
In a two-lane tree (a working tree hosting two lanes), the derived views are never rebuilt over another lane's half-written edit. [traces: §87]
A new field on the derived line is taught to the tool first, before the documentation and before any entry uses it. [traces: §87]

## No-tool minimum

A project with no tracking software keeps the register at its minimum form. [new in the public edition]
The minimum is one Markdown file per prefix in `docs/register/`, with a status line per entry. [new in the public edition]
A project can operate the register from this file structure alone. [new in the public edition]
With no tool there are no derived views to rebuild, so the rules about the tool apply only once you have one. [new in the public edition]

## Governance

Register before fix: a finding outside the lane gets an entry with an owner, registered before the work that found it proceeds. [traces: §87]
A tranche or milestone value must be named by the roadmap's covers-list (the roadmap is what assigns work to delivery slots; if you keep none, this rule does not apply), and the roadmap amendment lands first, in the same commit. [traces: §87]

## An example entry

```text
Identifier: ORD-004
Title: Retry count is not reset after a failed payment
Status: OPEN
Owner: payments engineer
Route: 2
Opened: ORD-S2
What is owed: reset the retry count when a payment fails
Origin: found while fixing the checkout slice
Closer: tests/test_retry.py::test_count_resets_after_failure passes
```
