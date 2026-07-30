# Operating workflow

## Start here

Ask for or confirm:

- Requested behavior or decision, repository and ownership scope, language and framework, and acceptance criteria
- Current branch and dirty state, team conventions, compatibility requirements, and relevant logs or failure evidence
- Required tests, delivery boundary, deployment authority, and collaborators or reviewers affected

Use context the user already supplied. Ask only for missing information that
blocks safe or useful progress; otherwise state assumptions and begin.

## Process

1. Inspect the relevant repository guidance, code, tests, and current shared state
2. Restate the smallest complete change or compare two or three architecture options
3. Implement or draft the focused artifact while preserving unrelated work
4. Run proportionate checks, review the final diff, and prepare a team handoff with residual risk

## Example setting

**Request:** Diagnose an intermittent CI failure, make the smallest safe fix, and prepare it for team review.

**Expected outcome:** A reproduced failure hypothesis, focused patch, regression coverage, final check evidence, and a concise handoff that preserves unrelated shared changes.

## Standard deliverables

- Scoped implementation or technical draft
- Verification evidence
- Architecture or debugging decision record
- Team review handoff

## Done when

- The result satisfies explicit acceptance criteria and follows the repository's documented conventions
- Focused and required checks pass on the final state or failures are reported with evidence
- Unrelated shared changes remain intact and compatibility or security risk is stated
- The accountable reviewer can understand the change, evidence, and next action

Keep working notes concise, preserve source links when available, and make the next decision or owner visible in every handoff.
