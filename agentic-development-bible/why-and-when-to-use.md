# Why and When to Use the Method

The tag at the end of each sentence tells you where it comes from: "traces" followed by a section number means the sentence restates that section of the Bible, and "new in the public edition" means it was written for this edition and has no source section. [new in the public edition]

## Why it works

The method (described in the [README](../README.md)) favours artifacts over chat: a plan, a diff, a proof file and a review file outlive the session that made them, and a chat does not. [traces: §1]
The default pipeline separates the role that makes a claim (the implementer, who writes the change) from the role that checks it (the reviewer), so the implementer's own word never closes a slice, one coherent piece of the work. [traces: §1, §82]
A proof, a check you write before the change, is written to fail on the unchanged code, and an automated gate counts only once it has been seen failing, because a gate never observed failing is indistinguishable from one that cannot fail. [traces: §0A, §44]
Skipping those choices is paid for in code that runs, reports success and is silently wrong (see [case-studies.md](case-studies.md) for examples). [traces: §0A]

## When not to use it

Do not use the method for one-off scripts, for throwaway exploration whose code never ships (a spike is a short throwaway experiment; how far it may go is set in [change-classes.md](change-classes.md)), or for work with nobody who will read the proofs and give a verdict (the owner, the person who owns the decisions: you, if you work alone). [new in the public edition]
A small change to code that is kept or shipped is not an exception to the method: it is route 1 (the lightest of the three routes in [§0](agentic-development-bible.md#0-one-page-operating-guide), for a trivial or low-risk change: follow the route 1 flow in §0, with no research artifacts, no Challenger (the reviewer who looks for what is wrong with a plan) before implementation unless the run is unattended, and no architecture ceremony). [traces: §0]
A change the owner can judge in minutes still takes route 1 with its test; what it skips is ceremony (the extra steps and documents), not proof (the test you watched fail, then pass). [traces: §0]
The budget, the turn cap and the measurement for the full method are in [cost-and-measurement.md](cost-and-measurement.md). [new in the public edition]
