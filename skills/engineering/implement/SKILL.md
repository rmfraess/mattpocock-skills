---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement work that is already agreed in a spec, ticket, or plan settled in the conversation. Do not reopen settled design.

Resolve a supplied ticket reference through the configured tracker and state its title before starting. Proceed when it identifies one ticket unambiguously; ask only when genuine ambiguity could select different work.

Before editing, capture the starting revision with `git rev-parse HEAD` and the starting worktree status. Keep pre-existing and unrelated changes distinct from this run.

Call the Skill tool with "tdd" where possible, at seams already agreed in the spec, ticket, or conversation. Pass that agreement through as the seam confirmation; do not reconfirm each test or cycle. Pause to agree a seam only when none is agreed or a new or materially changed seam is needed.

Run checks required by the assignment and repository rules. During each behavior slice, run focused tests and typecheck after changes affecting types or interfaces, rather than after every patch call. At completion, verify the finished change with the required checks. Use narrower final validation only when explicitly established by the assignment or repository rules; otherwise run the full suite. Earlier results count only when their relevant inputs and environment have not changed since the run; pre-edit evidence does not replace final verification. Report failed or unavailable checks honestly.

Once done, commit your work to the current branch, unless the assignment or repo rules forbid commits or the worktree holds unrelated uncommitted work; then report the task-owned file inventory and per-round before-images instead, because a commit would mix in prior work.

Before offering the owner a "commit only this task's files" option, check whether the change depends on prior uncommitted work (new types, helpers or files it builds against); if it does, that commit cannot build alone. Offer two local commits instead and make them without touching worktree files:
1. Checkpoint: HEAD plus the prior uncommitted work, with every task-touched file at its **earliest** per-round snapshot (verify each against its manifest hash) and task-created files absent. Build it in a temporary `GIT_INDEX_FILE` (`read-tree HEAD`, `hash-object -w`, `update-index --cacheinfo`), then `write-tree` and `commit-tree`.
2. Task commit: the current worktree for the owned paths; then `update-ref` the branch and refresh the real index for those paths only.
Scan the blobs of both commits for build output and credentials first, and confirm worktree hashes are unchanged afterwards. Test the checkpoint from a `git archive` export with `core.autocrlf=false` (CRLF conversion breaks byte-sensitive tests), copying the existing restore assets instead of restoring; it should reproduce the pre-task suite count.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top (same exception).

## Builder/reviewer rounds (orchestrated)

- Keep the same builder and the same independent reviewer across rounds (`delegate_task action=continue`); each keeps context and the reviewer can check its own earlier findings.
- Have the reviewer prove each defect with a failing regression in a reviewer-owned new test file. Record its SHA-256; the builder must make it pass without editing it. When an owner decision contradicts a reviewer test, send the change back to the reviewer to update its own test.
- Before each fix round the builder snapshots every file it will touch (`snapshot/review-NN/` + manifest + `git status`); reviewers diff against that, not HEAD.
- Check the builder's claims yourself (HEAD, `git status` delta, suite counts) before dispatching the next review.
- If the same area fails review twice, stop patching sinks: tell the builder to simplify the rule instead — allowlist instead of denylist, refuse at the entry and re-validate at the consumer, record less, over-redact. Each new denylist pattern invites the reviewer's next bypass variant.
- Ask the reviewer to probe bypass *classes* (alternate encodings, alternate constructors/entry points that skip the validating factory), not only re-test its last finding.
- Give the reviewer severity discipline: block only on contract violations, leaks, settlement/deadline defects or broken readback; otherwise approve with nits.
- If a reviewer route refuses the task on content policy (a security-flavoured review of credential handling can trip it), do not resend it unchanged: dispatch a fresh reviewer on a different route, framed as a privacy/correctness review, with the full contract, round history, snapshot paths and prior findings in its context, since a new child knows nothing.

## Reporting to the owner

- Background subagents do not appear as separate chats: give the live transcript path when dispatching, and check it when the owner asks whether work is running.
- Write status in plain short sentences with context first: what is being built and why, where it stands, what happens next. Prefer the project glossary's words, explain internal terms, and keep `path:line`, SHAs and mechanism detail out of status unless asked; jargon-dense review summaries do not land.
