---
name: code-review-time
description:
    Review code, architecture or tests before making changes. Use when the user says "code review time" or asks for a bug review, a
    SOLID/DRY refactoring review or a review of the test suite. Present evidence-backed findings, fix only approved items and verify those
    fixes before handing back.
---

# Code Review Time

Review first. Make the case. Fix only what the user approves. Verify the result and hand it back.

## 1. Establish scope and permissions

- Read the applicable repository instructions. Check the current branch and working tree without changing them. Preserve the user's edits.
- Use the scope the user named: a diff, a branch, a subsystem or the whole repository. If no scope is given, review the current changes if
  there are any; otherwise review the codebase and state which areas you inspected.
- A review request alone does not authorize file edits. Read code and run relevant existing checks when permitted. Do not install
  dependencies, switch branches, commit, push or open a pull request unless the user specifically authorises it. Permission to fix findings
  does not include those actions.

## 2. Choose the review lens

Default to correctness unless the user requests another lens.

- **Bugs:** Trace behaviour through callers, state changes, error paths and edge cases. Find a realistic condition in which the code
  produces the wrong result. A passing test suite does not settle a reported problem.
- **Architecture/SOLID/DRY:** Look for responsibilities that change for different reasons, dependencies that force unrelated edits or rules
  duplicated in ways that can drift. File length, repeated syntax and unfamiliar style are leads, not findings. Explain which future change
  would be harder or riskier under the current design.
- **Tests:** Review the tests as code. Look for an important failure they would miss, assertions that can pass for the wrong reason, mocks
  that hide integration behaviour or non-deterministic set-up. Prioritise a specific gap over a generic request for more coverage.

Follow the user's requested level of abstraction. In a design review, lead with responsibilities, invariants and trade-offs, not a
walkthrough of lines of code. Keep file references available as evidence.

## 3. Report findings and stop

- Put findings first, ordered by impact. Give each a stable number so the user can approve or reject it by number.
- For each finding, include a **specific claim**, the **file and line or symbol**, **when it matters** and the **smallest reasonable
  correction**. For a bug, describe expected versus actual behaviour. For a refactor, say what gets easier and what behavior must stay
  unchanged.
- Distinguish confirmed findings from hypotheses and optional improvements. If you could not verify a claim, say what remains unknown. Do
  not inflate speculative issues into blockers.
- End with the checks you ran, their outcomes and any material limits on coverage. If there are no actionable findings, say so plainly. Do
  not invent findings to fill a list.
- Stop after the report unless the user has already authorised fixes in the same request.

## 4. Fix and verify the agreed items

- Treat "proceed" as approval for the specific fixes just agreed, not permission to fix rejected items or make unrelated changes. Ask only
  if the approved set is ambiguous or a fix needs a consequential scope change.
- Make the smallest coherent change. For a bug, add or adjust a regression test when practical. For a refactor, verify that the affected
  behaviour stays the same.
- Run targeted checks first, then broader checks when useful and permitted. Tell the user what passed, what failed and what you did not run.
  Do not take credit for fixing pre-existing failures.
- Hand back by finding number: what changed, how it was verified and what remains open. Suggest one short, imperative commit message. Leave
  the changes uncommitted unless the user explicitly asked you to commit.
