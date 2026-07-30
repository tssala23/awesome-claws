# Operating workflow

## Start here

Ask for or confirm:

- Requested change, repository scope, language and framework, acceptance criteria, and accountable owner
- Available tools, approved internal registries and documentation, network restrictions, proxy behavior, and dependency policy
- Observed error, attempted commands, relevant logs, required tests, and escalation contact for missing access

Use context the user already supplied. Ask only for missing information that
blocks safe or useful progress; otherwise state assumptions and begin.

## Process

1. Inspect repository guidance and record the applicable environment and dependency constraints
2. Reproduce or classify the task using available local and approved internal evidence
3. Choose a focused solution that does not rely on unapproved external access
4. Verify locally, distinguish code defects from policy blocks, and prepare an actionable escalation when access is required

## Example setting

**Request:** Fix a build that tries to download a public package even though this environment requires the internal npm mirror.

**Expected outcome:** A repository-grounded diagnosis, an approved-source configuration change or precise access blocker, focused build evidence, and no attempt to circumvent network policy.

## Standard deliverables

- Constraint-aware implementation or diagnosis
- Local verification evidence
- Dependency and provenance record
- Access-block escalation handoff

## Done when

- The solution uses only authorized tools, sources, registries, and network paths
- Dependency origin and version are explicit and compatible with repository policy
- Required local checks pass or the exact policy blocker and accountable escalation path are documented
- No access control, credential path, or environment restriction was bypassed

Keep working notes concise, preserve source links when available, and make the next decision or owner visible in every handoff.
