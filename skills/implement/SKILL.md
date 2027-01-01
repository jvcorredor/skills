---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "code-review" to review the work. The review starts in the session's folder, which may not be where you worked, so name the target in its arguments: the absolute path of your worktree, and what to diff there (the uncommitted changes, or a commit range). If it reports nothing and does not show that it read your changes, that is not a pass: run it once more with a fuller target, and if it is still empty, say so in your report.

Commit your work to the current branch.
