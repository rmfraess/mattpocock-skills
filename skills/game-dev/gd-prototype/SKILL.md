---
name: gd-prototype
description: Use when testing a game-design question with a prototype.
---

# GD Prototype

A prototype answers one design question with the cheapest experiment that preserves the behavior being judged.

## Choose the experiment

Start from the user's question and existing project context. Before building, state the question, minimum fidelity, how the result will be observed, and what finding will end the experiment. Reuse supplied decisions and ask only when a missing choice would change the experiment.

Choose the format that retains the load-bearing behavior:

- Use a small executable rules harness for isolated rules or state transitions.
- Use an Unreal test map or repeatable play scenario when gameplay, camera, physics, input, timing, or engine behavior matters.
- Use a blockout or playable route for scale, navigation, pacing, or composition.
- Use a focused Blender or Unreal asset experiment when an asset's shape, material, animation, or integration is the question.
- Use a representative performance scene and measurement when cost or frame time is the question.
- Keep an HTML or browser prototype when it is the simplest faithful way to judge the requested behavior or interface. Read [LOGIC.md](LOGIC.md) or [UI.md](UI.md) for those branches.

A quick substitute that omits the behavior under question is not a useful experiment. Do not add a separate spec, ticket, or approval ceremony for a small prototype. For an Unreal scale check, try the engine's native PIE pawn and input before creating a player class; distinguish a fixed eye-height, no-collision scale probe from real grounded traversal. Follow [references/unreal-scale-probes.md](references/unreal-scale-probes.md) when the user needs to move through a blockout.

### Compare exact execution and creative judgment

When both matter, run two passes rather than combining them into one score:

1. Freeze the dimensioned brief, tolerances and checks before either workflow sees the task. Record the engine build and fixture revision (`git rev-parse HEAD` for a Git lab); pin a separate content revision or hash if the maps are stored outside Git. Give each workflow a disposable copy. Keep setup time separate: time from brief handoff until verification or stop, including failed attempts and retries. Mark unavailable usage metrics as unknown. Measure the reopened geometry, then check collision and traversal in play; the author's requested transforms are not evidence of the result.
2. Reset every workflow to the **same technically valid checkpoint** before giving the creative revision. Hold the protected footprint, player settings and walkthrough route fixed; otherwise a better starting layout or different camera can masquerade as better design. Recheck the constraints, then have the owner walk each result and judge the intended change in feel. Report that verdict separately from speed and technical pass/fail.

## Bound the work

Mark prototypes clearly and place scratch maps, assets, code, and captures in authorized scratch targets separate from approved production targets. Read project instructions and version-appropriate engine guidance before using editor-specific operations. For live Unreal Editor or asset work, follow the relevant sections of [GAME-DEVELOPMENT.md](../GAME-DEVELOPMENT.md): use the one running Editor under its assigned owner, verify the live project, and preserve unrelated unsaved work. Do not open another Editor instance.

Build only enough to answer the question. Use checks and error handling when needed to prevent damage or make the observation trustworthy; do not add production polish, a full test suite, or abstractions without a present need.

Save a map, asset, or other output when persistence is needed to replay or compare the experiment and the existing scope permits the save. Record the prototype identity and relevant saved result. A saved prototype is not approval to promote it into production.

## Observe and hand off

Run or demonstrate the experiment under the stated conditions. Make the relevant state and result observable after each meaningful action. For visual experiments, inspect matched before/after views before expanding exports or capture batches. Record execution validity separately from the design outcome: met, partial or unmet. A functioning control and a technically valid artifact can expose an unresolved or worsened visual cue. End the named experiment at a decisive finding rather than polishing until it appears positive; a partial prototype does not complete a separately requested finished asset. Complete preservation, reopening and export checks required by the promised handoff. Record the question, setup, relevant configuration, evidence, observed result, and anything still uncertain. For performance, use an approved target when one exists; otherwise report a comparable baseline or an unresolved target, never an invented pass threshold.

For playable layout reviews, present one recommended layout by default; generate alternatives only on request. Treat passed technical checks as ready for the owner's walkthrough, not permission to promote. Keep the accepted project unchanged until the owner decides whether to keep the candidate. Record that verdict and the question it settles in the agreed artifact when authorized. Preserve a runnable prototype as primary evidence using the project's existing practice and authorization, and leave a context pointer from the implementation task when useful. Do not adopt prototype code or assets into production here. Production implementation is a separate task with its own scope.