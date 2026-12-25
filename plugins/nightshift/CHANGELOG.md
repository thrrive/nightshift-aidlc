# Changelog

All notable package changes are recorded here. Releases follow semantic versioning.

## 1.0.0-rc.16

- Implement writes the least new code that delivers the plan: an ordered reuse check before
  writing, a failing test first for new logic, a marker for deliberate shortcuts, and a handoff
  that closes with what was left out, not checked, and at risk.
- Self-review reads the code a diff connects to and asks whether every added line is needed.
  Findings state what the code does, what goes wrong, the fix, and the cost of leaving it.
- Plans slice work vertically, name test boundaries, and state an expected size.
- Clarifying questions go out as one numbered round, each with a recommended answer a "yes"
  accepts; a headless run records the recommended answers as assumptions. Investigate honours a
  target's glossary and decision records.
- New `/self-review` command reviews any diff, branch, or pull request without a mission.

## 1.0.0-rc.15

- Add a sixth plan red-team lens, `product-experience`, with product and UX guardrails: the plan
  must trace to the ask, scope beyond it is cut, existing flows stay unchanged, and new screens,
  modes, commands, and settings stay within a bounded complexity budget. Red-team review records
  must carry the lens; self-review and change-review records are unchanged.

## 1.0.0-rc.14

- Make the Intake approval presentation unambiguous: show a concise framing summary, the complete
  plan, and then the final approval question with no trailing lifecycle commentary.

## 1.0.0-rc.13

- Document named workflows as an optional layer, with invocation, durable mission inspection, and
  a clear explanation of when they help and which human gates they retain.

## 1.0.0-rc.12

- Show each major phase's bounded evidence/recovery loop directly in the public lifecycle visual.

## 1.0.0-rc.11

- Publish the current release candidate and exact upgrade instructions prominently in the public
  README and installation guide.

## 1.0.0-rc.10

- Make **Intake** the supported request-to-approved-plan phase; preserve Frame only as a
  compatibility alias for existing installations.
- Present the approval-ready plan as the final Intake output so an agent does not bury the human
  decision under lifecycle metadata or an implementation prompt.
- Ask before starting the optional local Mission Control browser; it is never a default side effect.
- Replace the exhaustive public README with a developer-first quickstart, path chooser, lifecycle
  visual, and Mission Control overview.

## 1.0.0-rc.9

- Add a five-dimension pre-production validation matrix to review records and schemas.
- Separate deterministic regression and acceptance checks from reasoning about acceptance criteria,
  design quality, and test validity.
- Strengthen planning, red-team, self-review, verification, and landing guidance for companion
  pull requests, review feedback, release observation, and issue-tracker follow-up.

## 1.0.0-rc.8

- Require concise live progress updates at workflow and phase boundaries.
- Surface `needs_human` as an immediate interactive question with a durable resume reference.
- Define shared Codex app-server and Claude streaming-NDJSON host bridge behavior.

## 1.0.0-rc.7

- Add a portable direct-run telemetry fallback for v1 mission bundles.
- Record lifecycle, subtask, retry, model, token, duration, and known-cost evidence for inspection.
- Show execution metrics in the durable missions skill while keeping unavailable values explicit.

## 1.0.0-rc.6

- Add the named `/nightshift:workflow` dispatcher and public workflow manifest.
- Keep `/nightshift:aidlc` and `/nightshift:missions` as compatible direct skill entrypoints.
- Document exact workflow, reinstall, and next-subtask invocation for Claude and Codex.
- Add portable `workflows/` definitions for the full AIDLC lifecycle and explicit next-subtask
  progression.
- Add Claude and Codex host mappings, with deterministic-runner guidance when native named
  workflows are unavailable.
- Add the public `mission_registry.next_subtask` host-capability contract.
- Replace public mission documentation's private CLI examples with skill-based invocation.

## 1.0.0-rc.5

- Add the `missions` skill and command wrapper for inspecting durable missions.
- Add the explicit `psdlc missions next <mission-id>` contract for starting one eligible subtask.
- Document gated progression, dependency checks, YOLO behavior, and installation of the candidate.

## 1.0.0-rc.4

- Add the host-neutral hierarchical mission workflow contract: ordered subtasks, gated versus YOLO
  continuation, per-step model planning, and estimate-versus-observed usage/cost publication.
- Add bounded recovery loops for red-team, self-review, verification, and code-review findings.
- Add meaningful-human escalation rules and parallel workstream/subagent join semantics.

## 1.0.0-rc.3

- Add the portable `cli/psdlc missions` command for parent missions and indented subtasks.
- Add multi-repository roots, status filtering, and JSON output to the mission view.
- Publish local Mission Control startup and terminal-view guidance in the package README.

## 1.0.0-rc.2

- Add the negotiated `aidlc-mission-bundle/v2` evidence format with one generated `MISSION.md`,
  hidden JSON/JSONL machine state, immutable mission identity, and explicit resume semantics.
- Record lifecycle attempts and rewinds plus distinct LLM/tool events with model, usage, cost source,
  duration, and explicit unavailable values; never translate missing attribution to zero.
- Add bundle/event schemas, collision/replay/redaction/uncertainty fixtures, negative-space checks,
  a reusable mission template, and a representative evaluation case.
- Keep v1 mission/outcome routing and the legacy peer-file Frame bundle compatible through explicit
  host format negotiation.

## 1.0.0-rc.1

- Freeze the stable v1 lifecycle candidate with unchanged canonical `mission`, `outcome`, and
  routing semantics.
- Add executable backward-compatibility checks for every valid handoff published in `0.1.0`.
- Document additive adoption of evidence-backed review and durable frame artifacts across hosts.

- Add one evidence-backed review contract shared by red-team, self-review, and change review.
- Require pinned review subjects, five independent adversarial lenses, explicit proof ceilings,
  stable finding IDs, remediation history, and residual-risk reporting.
- Fail closed on missing, malformed, partial, or all-error review evidence, while preserving work
  for human judgment after bounded remediation rounds.
- Add a versioned review schema and review-attestation capability without coupling skills to a
  model provider or execution host.
- Persist the complete frame bundle in a user-visible invocation workspace before plan approval;
  temporary files and conversation history can no longer be its only copies.
- Add a visible `nightshift/<mission-slug>/` fallback for projects without a feature-docs convention
  and fail honestly when no durable destination is authorized.

## 0.1.0

- Add deterministic conformance checks and representative router, frame, build, and land evals.
- Require schema-valid terminal handoffs and mutually exclusive routing fields.
- Prove local installation in Claude Code and Codex from the generated package.
- Complete a read-only frame mission and a browser-verified PR-ready mission from the package.

## 0.1.0-rc.1

- Freeze the v1 mission, outcome, and workstream schemas.
- Define host-neutral capabilities and explicit degradation behavior.
- Package the complete frame, build, verify, and land skill machine for Claude Code and Codex.
