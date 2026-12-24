---
name: plan
description: "frame subskill. Synthesizes a human-approvable implementation plan and definition of done from investigation and blueprint outputs. The plan is what the human approves before any code is written."
---

# /plan — synthesize the implementation plan

Produce the document a human approves before implementation starts. Read and follow
[`references/plan-template.md`](references/plan-template.md). If invoked standalone without
investigation/blueprint context, run `investigate` and `blueprint` first, or ask for the smallest
missing input.

## Rules

- Describe **behavior and components**, not exact file edits or function signatures.
- Default to **one PR per goal**. Split only for a multi-step release, dependency ordering,
  atomic-rollout risk, or an explicit user request — and say why.
- Slice the work vertically. Each step or PR delivers one narrow behavior through every layer it
  needs, can be verified on its own, and is small enough for one agent session. Put enabling
  refactors first. Sequence a mechanical change with wide reach as add, migrate, remove, instead
  of forcing it into one slice.
- Name the boundaries where new behavior will be tested, and state the expected size of the change
  (files and rough lines). A plan that cannot be sized is not ready; a build that far exceeds its
  size is a signal to rewind, not to continue.
- Make **Verification** concrete: choose browser, API, CLI, library, or a justified custom shape and
  state the observable result that proves the change. This is the contract `verify` checks; prefer
  repo-owned checks and specs.
- Carry forward the mission's `done_state`, the rollout path, the approval gate, and any
  observability needs so `land` can later confirm the requested state was actually reached. If
  the user didn't ask for something narrower, plan for **stable production**.
- Don't pre-bless gratuitous docs, comments, or unrelated refactors.
- When the implementation genuinely decomposes into **independent, file-disjoint work items**
  (separate components, no shared files), the plan **may** declare them as `workstreams` in the
  handoff so the build fans out to parallel sub-agents — see the contract in
  [`docs/handoff-contract.md`](../../docs/handoff-contract.md): explicit path ownership
  (component-wise disjoint, validated), ordered merge, at most 8 items, one PR regardless.
  Decompose only when the boundaries are real; a plan that would make two streams touch the
  same file (shared types, lockfiles, a common index) belongs to a single agent. Default is
  no decomposition.

Include bounded recovery limits when review or verification can route back to implementation.
Default to 2 attempts per finding, 3 per subtask, and 8 per mission. Name the exact conditions
that require `needs_human`; YOLO must not turn an unresolved design, safety, or scope decision
into an automatic retry.

Persist the complete result as `plan.md` in the durable bundle supplied by `frame`. The bundle
resolver already selected a target feature-docs location or the visible invocation-root fallback;
do not replace it with a temporary path or conversation-only copy. Return `advance` to `redteam`
when the durable plan is complete.
