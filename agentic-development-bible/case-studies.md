# Case Studies in Silent Failure

These case studies describe the defect class (the kind of bug) the method (described in the [README](../README.md)) is built against. [traces: §0A]
Cases 1 to 6 each ran, reported success, and were silently wrong, and each was found by accident rather than by a gate. [traces: §0A]
Cases 1 to 6 are real incidents from the method's own development project, recorded in that project's registers and reports and listed together in [§0A](agentic-development-bible.md#0a-the-defect-class-this-method-defends-against); this edition does not publish those records, and the lines that say why no gate saw each case are this edition's explanation, not a quotation. [new in the public edition]
In these cases a gate is an automated check that is supposed to stop a bad change, and its instrument is the way it observes what it checks. [new in the public edition]
What the cases share: a check that cannot fail, or cannot see what it checks, reports success while the work is wrong. [traces: §0A]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Case 1 — A writer and a reader on different keys

Mechanism: one writer stored its metrics under one key while a reader read a different key. [traces: §0A]
Why no gate saw it: the job logged success on every run and the reader simply returned nothing, so nothing looked wrong. [new in the public edition]
The gate that would: a check with a different instrument (a different way of observing the result), a read of the stored value through the reader's key, would have failed at once. [traces: §0A, §47A]

## Case 2 — Correct code on a sleeping thread

Mechanism: correct logic lived on a background thread that slept through the time at which the file it fetches is published, so it never produced the file. [traces: §0A]
Why no gate saw it: the fetch never ran while the file existed, so it produced no file, and no check had been written to require one. [new in the public edition]
The gate that would: a state read-back (a check that waits for the file to appear, then reads back that it exists) requiring an observable change before completion would have caught the sleeping thread. [traces: §0A, §47A]

## Case 3 — A test that stopped testing anything after a refactor

Mechanism: a refactor disconnected an assertion from live execution while the test kept passing vacuously (passing without testing anything). [traces: §0A]
Why no gate saw it: the test kept passing because the patch it relied on no longer took effect, so the assertion evaluated an object no longer under test. [new in the public edition]
The gate that would: a prove-by-breaking mutation (deliberately breaking the code) that makes the test fail when the unit is broken would have exposed the vacuity. [traces: §0A]

## Case 4 — A sweep that counts an unreadable file as clean

Mechanism: a security sweep met an unreadable file and counted it as having no findings. [traces: §0A]
Why no gate saw it: the sweep's reader could not parse the file, and the run still reported zero parse failures instead of saying it could not read it. [new in the public edition]
The gate that would: a fail-closed contract (treat "could not read" as a failure, not as clean), requiring every unparseable file to be reported, would have raised it. [traces: §0A]

## Case 5 — A gate whose hardcoded file list puts the live instance outside its view

Mechanism: a gate checked a hardcoded file list while the live instance lived in a directory outside that list. [traces: §0A]
Why no gate saw it: the gate's check could not fail for any file outside its list, so it reported compliance for what it saw. [new in the public edition]
The gate that would: a walk rule (a rule that walks the whole directory tree), requiring every file to be checked or explicitly excluded, would have caught the unviewed instance. [traces: §0A]

## Case 6 — A ruling built on a stale comment

Mechanism: a decision cited a stale comment that described behaviour the live code no longer had. [traces: §0A]
Why no gate saw it: the decision rested on comments that were already false when it was made, and nothing checked them against the live code. [new in the public edition]
The gate that would: a source-of-truth rule (when sources disagree, which one wins), requiring decisions to be read from live code rather than from comments, would have prevented it. [traces: §0A, §3]

## Case 7 — A review by the session that wrote the code (illustrative)

Mechanism: in this illustration, written for this edition and not a recorded incident, an implementer (the AI session that wrote the code) wrote a helper that rounded half a cent down where the plan said up, and the review was a further prompt to the same session (another message in the same chat), which read the helper with the same wrong belief about the rounding rule and passed it. [new in the public edition]
Why no gate saw it: the tests had been written with the same belief, so they passed, and the review shared the implementer's context and its mistake. [new in the public edition]
The gate that would: a reviewer in a fresh session, from another vendor family (all the models of one maker) where one is available, or with only one family a fresh session under a different profile (a separate role entry with its own role prompt), given the plan's rounding rule and the diff rather than the implementer's chat, would have read the rule afresh with no earlier reading to repeat. [traces: §11, §48A, §82.3]
To start using the method in a small way, see [start-small.md](start-small.md). [new in the public edition]
