---
name: implement
description: "build subskill. Writes the change against the approved plan with focused, well-scoped commits that match the target repo's conventions. No scope creep, no unrelated refactors."
---

# /implement — write the change

Execute the approved plan. Stay inside its scope; the plan is the contract.

Work inside the `workspace_ref` that `build` prepared through the
[`workspace capability`](../../docs/host-capabilities.md#workspace-required-for-build). Reuse that
workspace on route-backs. Do not create or switch to a different branch, sandbox, clone, or worktree,
and do not touch another checkout; the host owns isolation and workspace lifecycle.

## How to work

- **Match the surrounding code.** Follow the repo's naming, structure, idioms, and comment
  density. Read neighboring files before adding new ones; reuse existing helpers over inventing.
- **Follow the plan, not your preferences.** If the plan and reality disagree, stop and return a
  rewind — don't quietly redesign mid-implementation.
- **Keep the diff focused.** Only touch what the change requires. No drive-by reformatting,
  speculative abstraction, or unrelated fixes. If you spot something worth doing later, note it;
  don't do it now.
- **Write the least new code that fully delivers the plan.** Read the code the change touches and
  every caller, test, and fixture it must reach before choosing how to build it. Then, for each
  piece of the plan, stop at the first answer that holds:
  1. The plan does not need it. Leave it out and say so in the handoff.
  2. The repository already has it: a helper, component, service, or pattern. Use it the way
     neighboring code does.
  3. The language, framework, or platform provides it. Prefer that unless the repo has its own.
  4. A dependency already installed provides it. Do not add a dependency to save a few lines.
  5. Otherwise write the minimum that works, in the repo's existing structure.

  Small is the result, never the goal. Finish every caller, test, and fixture the change breaks, and
  never drop validation at a trust boundary, error handling that protects data, security,
  accessibility, or anything the plan asks for. No options, wrappers, or configuration for later.
- **Test first, where there is logic.** For each new behavior with a branch, loop, parser, money,
  or security decision, write a failing test at the boundary the plan names, watch it fail, then
  write the code that passes it. Work one behavior at a time. Expected values come from the plan
  or a worked example, never from re-running the code under test. Trivial changes need no new
  test. Use the repo's existing test conventions.
- **Mark a deliberate shortcut.** When you knowingly take a simpler path with a known limit, leave
  one comment at the site stating the limit and the condition that should trigger an upgrade.
- **Honor security & isolation rules** from investigation/redteam exactly — especially any
  per-user/per-tenant data scoping. These are correctness requirements.
- **Commit in focused units** with the repo's required commit-message format/trailers.
- **Return safe evidence.** Name changed components and check references, but do not place raw model
  output, credentials, environment values, or secret-bearing tool arguments/results in a v2 mission
  event or `MISSION.md` projection.

## Output

Return a summary of what changed (by component) and which checks you expect to pass. Close it with
three short lines: what you left out, what you did not check, and any risk the reviewer and operator
should know. Write "none" for a line only when it is true. Return `advance` to `self-review`. If
implementation reveals the plan is wrong or incomplete, return
`rewind` with the specific gap instead of forcing the change through.
