---
name: self-review
description: "build subskill. Runs an evidence-backed fresh-context review of the exact diff, remediates in-scope defects, and rewinds plan or design gaps before reviewed delivery."
---

# /self-review — make the diff earn delivery

Review the exact working diff against the approved plan and `mission.done_when`. Prefer a
fresh-context reviewer when the host supports one; otherwise separate the review deliberately and
record `same-session`. Never imply independent review that did not occur.

Read and follow [`references/findings-record.md`](references/findings-record.md). Use the shared
[`review contract`](../../docs/review-contract.md) for proof states, lenses, decision rules, and the
machine-readable record.

## Standalone use

When invoked without a mission, review what the user names: uncommitted or staged changes, a
branch, a pull request, or files. With nothing named, review the uncommitted changes, or the last
commit when there are none. The stated intent of the change (PR description, linked issue, or the
user's words) stands in for the approved plan; say so when none exists. Change no code and write
no durable bundle unless asked. Report the findings in full, most severe first.

## Process

1. Pin the reviewed base/head revisions or equivalent immutable diff. A moving or unknown subject
   is `CONDITIONAL`, not clean.
2. Map every approved requirement to the changed implementation, affected consumers, and relevant
   checks. Inspect for omitted surfaces as well as erroneous changed lines.
3. Run the five review lenses. Include security/isolation, rollout/observability, diff hygiene,
   compatibility, error paths, and adversarial lifecycle behavior. Read the code the diff connects
   to, not only the changed lines: callers of every changed function and the functions it calls.
4. Ask whether every added line is needed. Weigh it in `design-quality` and record as findings:
   code the plan did not ask for, logic the repository, platform, or an installed dependency already
   provides, a new dependency added for a few lines, and abstraction or configuration with one
   caller. Check that the implementer's stated omissions and unchecked items are acceptable.
5. Complete the `validation_matrix`: run and record deterministic regression-safety and
   acceptance-behavior checks, then reason separately about acceptance criteria, design quality,
   and test validity. State the concrete defect each important test would catch and use a
   negative-space probe for high-risk behavior when practical.
6. Bind behavioral claims only to checks the host observed against the pinned subject. A cited
   command, path, or model-written report cannot promote a claim to `PROVEN`.
7. Give each finding a stable ID and disposition. Return in-scope defects to `implement` through
the bounded recovery policy; route an unsafe approved-plan assumption to the earliest frame
artifact that can resolve it.
8. Re-review every fix on the new subject and check that remediation did not create another gap.
   Preserve the full finding history.

When the mission uses a v2 bundle, store each pinned review attempt under `.aidlc/reviews/` and
append its decision as a separate review event. A remediation never replaces the earlier finding
or review subject. Refresh the human projection with safe findings and evidence references only.

## Routing

- `PASS` → return `advance` to verification and reviewed delivery.
- `REQUEST_CHANGES` → return `rewind` to `implement`, `blueprint`, or `plan` with the evidence-bound
  findings. YOLO may take the in-scope implementation route automatically while budget remains.
- `CONDITIONAL` → return `needs_human` when the review subject, output, required evidence, or
  accepted residual prevents an honest decision.

Unavailable checks are `UNPROVEN`. Missing, malformed, partial, or all-error reviewer output holds
the gate. After bounded remediation rounds, preserve the reviewable work and return `needs_human`;
never silently convert the last result to a pass.
