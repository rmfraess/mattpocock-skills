---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**. Integration, PR readiness, and tracker closure are separate outcomes; perform only the publication and tracker actions already authorized for this run.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Record the intended starting revision and existing worktree status. Preserve unfinished user work; never reset, clean, or overwrite a worktree to make it fit. Create the integration branch from the intended revision and verify the repository path, branch, and starting revision. Use the user's request and tracker configuration to establish whether this run is branch-only or includes PR publication and/or tracker completion. Honor authorization already given and ask only when the target or scope is genuinely unresolved. If an authorized PR is part of the outcome, open a draft after the first integration merge, marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket, each in its own verified worktree on its own branch. Before parallel work starts, verify that each worker has a distinct actual worktree path and branch. If isolation cannot be verified, stop that dispatch rather than running the tickets sequentially. Each implementer subagent:
   - confirms the repository path, branch, and starting revision match the intended integration base before starting; if they do not, stop and report the mismatch so a fresh worktree can be created. Never reset, clean, or reuse a dirty or unrelated worktree, and preserve its unfinished work;
   - calls the Skill tool with `tdd` to build the ticket;
   - preserves checkpoint commits and merges the latest integration branch tip into its own branch before reporting done;
   - reports its branch, final revision, and ticket-owned changed files.

5. Verify the worker's exact revision before merging. For a workflow that can write files, launch a process or contact a service, trace every shipped entry point, including acceptance scripts, helper modes and cleanup, to its safety check. Drive a refusal through the outer caller with synthetic inputs and assert **zero prohibited effects**: a helper can report a failed check while its caller continues. Check what a manifest opens, not only what it prints; filtering after a read cannot protect an excluded file.

   Record offline tests and live acceptance separately, with their revisions. If the code that selects the target, authorizes the operation, performs cleanup or collects evidence changed, keep earlier live results as history. When the required live rerun is paused or unauthorized, report the missing proof and keep the ticket unmerged; a green offline suite does not lift that restriction.

   Integrate passing branches one at a time, rerun relevant checks on the integration branch and compute the next frontier from verified merges, not tracker status.

6. When verified merges change the **frontier**, start implementers for newly unblocked tickets in parallel, after confirming their worktrees are isolated. This allows for maximum concurrency.

7. After all tickets are integrated, run the relevant integration checks and disclose any skipped or unavailable checks. Then call the Skill tool with `code-review` once on the integration branch. Fix verified, actionable findings in a single fresh **implementer subagent**, run focused checks for those fixes, and finish with the integration checks. Do not repeat broad reviews indefinitely.

8. If an authorized draft PR exists, comment the code review's reports on it and mark it ready only after review fixes and final checks, then read it back to verify its state. The orchestrator owns final tracker transitions: apply only those authorized for this run, then read each item back to verify its state. Do not treat integration or PR readiness as ticket closure. Report the integration branch and distinguish implemented, PR-ready, and closed tickets.

9. Remove only worktrees created by this run, and only after their changes are safely integrated. Leave pre-existing worktrees and unfinished or unintegrated work untouched.
