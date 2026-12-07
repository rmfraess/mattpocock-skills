---
name: gd-implement-spec
description: Implement a game spec across tickets, code, and assets.
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the parent spec and tickets; confirm `gd-code-review` is available before dispatch. Use ticket ownership and acceptance criteria to identify human work. Hand human-only tickets to the user with the required action or judgment. For mixed tickets, dispatch the agent work and keep the required human decision open.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch and record its starting commit for final review. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5, marked as closing the spec and tickets on merge. The references do not mean the tickets have passed.

4. Dispatch a fresh **implementer subagent** for each ticket with agent work, each in its own worktree on its own branch. For conflicting writes to a shared editor or non-mergeable asset, give one worker the write until its change is integrated. Dispatch unrelated work in parallel. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting; if not, use a fresh worktree at that tip without discarding existing work;
   - before an editor write, verifies the open project path is its assigned checkout. If it differs or cannot be verified, leave the editor untouched and tell the coordinator which checkout is needed;
   - calls the Skill tool with `tdd` for assertable behavior. For criteria that tests cannot settle, use the agreed play or asset check and record the result or outstanding human decision;
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** finishes its agent work, merge its work to the integration branch with a **merger subagent**.

6. Recompute the **frontier** after a merge or a human decision. Dispatch newly unblocked work; only tickets that depend on an outstanding decision wait.

7. Once available work is integrated, call the Skill tool with `gd-code-review` on the integration branch. Supply its starting commit, the **parent spec**, and relevant play or asset evidence. Have one fresh **implementer subagent** address findings from both reports: fix violations or explain why a suggested change is unwarranted. Repeat the integrated review after fixes. An **unverified** requirement stays open until its named check supplies the missing evidence.

8. Report outstanding human work or unverified criteria on their tickets. Keep the parent spec open and the PR in draft until the integrated review verifies the spec and both reports are addressed. Then update the draft body, keep its closing references, post the reports and mark it ready for review. Without a PR, resolve verified tickets through the tracker and report the integration branch.

9. Clean up merged implementer worktrees; preserve any unmerged work needed for handoff.
