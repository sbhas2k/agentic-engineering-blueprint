# Instruction-File Index

Point whatever file your agent tool reads first for standing instructions (AGENTS.md or CLAUDE.md, or whichever instruction or rules file your tool or CLI reads) at the Bible ([agentic-development-bible.md](agentic-development-bible.md), the long reference for this method) by pasting the snippet below into it, and create that file at the repository root if you have none; if you use more than one tool, paste it into each tool's file. [new in the public edition]
Where the instruction file and the Bible disagree about how work is done, the Bible wins unless the deviation log ([§92](agentic-development-bible.md#92-deviations-and-lesson-capture)) records a KEEP LOCAL (a deliberate local exception, recorded in `docs/DEVIATIONS.md`) for that difference. [new in the public edition]
Copy the `agentic-development-bible/` folder into your repository root so the path in the snippet exists; to check, start a new session and ask the agent where the method for this project lives, and if it cannot say, the file was not loaded. [new in the public edition]
The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Standing Instructions as an Index

The instruction file is an index that points to per-module documents and area rules rather than repeating them; the snippet below is the first entry, and you add a line for each module document and area-rules file as you create them, for example `- Orders: docs/modules/orders/orders.md`. [new in the public edition]
Load only the sections and module docs a task needs, on demand. [traces: §10, §12]
Do not copy the Bible into this file. [new in the public edition]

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
