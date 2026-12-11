# Red-team review protocol

Apply all six lenses separately. The first five are the shared review lenses; plan red-team adds
`product-experience` because the plan is the cheapest place to cut unneeded product scope and UX
complexity. Record one row per lens using the shared review contract, even
when a lens is `not-applicable`; the note must explain why.

## 1. Requirements and correctness

- Map every `done_when` condition to an implementation step and observable check.
- Challenge edge cases, empty states, ordering, concurrency, error recovery, and downstream
  consumers.
- Flag silent multi-surface divergence unless the mission explicitly approves it.
- Look for scope that is missing, smuggled in, or too broad to review coherently.

## 2. Architecture and security

- Test trust boundaries, authorization, tenant/user isolation, secret handling, and hostile input.
- Examine cache keys, shared state, data retention, migration compatibility, and dependency seams.
- Ask what happens during partial deployment and whether the sequence remains reversible.
- Reject identifiers or external assumptions inferred without checking their authoritative source.

## 3. Tests and oracles

- Identify the repository-owned checks that touch each changed behavior and any stale expectation the
  plan must update.
- Name the concrete defect each important test should catch. A test name or green command is not
  enough if its assertions cannot detect the failure.
- Require golden fixtures to come from an independent prior behavior or approved specification, not
  from the implementation they are meant to validate.
- Plan a negative-space probe for high-risk behavior when practical: the reviewed behavior passes,
  while deliberately reversing the relevant change makes the named check fail for the right reason.

## 4. Delivery and operations

- Check migration/code ordering, backward compatibility, observability, rollback, and blast radius.
- Match the verification shape to the real surface: browser, API, CLI, library, or custom.
- Distinguish a check that will run from evidence that it already ran. Before implementation,
  behavioral proof remains future work.
- Ensure a half-deployed or failed verification path cannot be reported as success.

## 5. Adversarial lifecycle

- Model retries, duplicate events, interrupted runs, stale revisions, and conflicting concurrent
  changes.
- Challenge the plan from an attacker, operator, maintainer, and end-user perspective.
- Ask how the proposed remediation could create a new regression elsewhere.
- Identify paths the plan cannot prove and carry them as residual risk instead of hiding them.

## 6. Product and experience (`product-experience`)

Review the plan as the person who will use the result. That person may be an end user in a UI, an
operator reading CLI, chat, or dashboard output, or a developer calling an API or library. Mark the
lens `not-applicable` only when nothing a person sees, types, reads, or configures changes, and say
why.

Product guardrails:

- Trace the plan back to `mission.ask`. Name the user, the job they are trying to do, and how they
  will know it worked. A plan that satisfies `done_when` but misses the ask is a finding.
- Flag scope beyond the ask: extra features, settings, modes, or "while we're here" surfaces. Route
  smuggled scope to `plan` and prefer cutting it over approving it.
- Confirm existing flows the change touches keep working the same way unless the mission changes
  them on purpose. An unannounced behavior change to a working flow is a finding.
- Make the common case work with no configuration. A new required choice needs a stated reason.
- Keep user-facing names, labels, messages, and errors in the vocabulary the product already uses:
  one term per concept.
- When the right behavior is a product judgment the artifacts cannot settle, return
  `needs_human` with the specific question instead of guessing.

UX simplicity guardrails — treat added complexity as a defect, not a style preference:

- List every new user-visible concept the plan introduces: screens, pages, panels, modes,
  settings, flags, commands, steps, states, and notifications. Record the list in the lens note,
  or state that there are none.
- Each listed item must be required by the ask or a `done_when` condition. An item that is not is a
  finding.
- Hold a complexity budget. The main path must not take more steps than it did before, or than
  the simplest working alternative. More than one new screen, mode, or command, or more than two
  new settings or flags, needs an explicit justification in the plan; without one, raise a `high`
  finding routed to `plan`.
- Reuse first. Extending an existing surface, pattern, or component beats adding a new one; a new
  pattern where an existing one fits is a finding routed to `blueprint`.
- Keep advanced or rare options out of the main path.
- Cover the states people will actually hit: empty, loading, error, partial, and success. Every
  error tells the person what to do next.
- For UI work, check the basics only: keyboard reachable, labelled controls, readable contrast. Do
  not expand this lens into a full design or accessibility audit.
- Fix complexity by removing or reusing, never by designing more. A finding must not propose new
  screens, settings, or flows of its own.

## Round discipline

Keep finding IDs stable across rounds. A fixed finding records what changed and which updated plan
or blueprint was re-reviewed. Re-run the affected lens plus `adversarial-lifecycle`; do not clear a
finding because the author says it was addressed. After the host's bounded round limit, preserve the
ledger and return `CONDITIONAL`/`needs_human`.
