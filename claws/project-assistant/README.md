# Project assistant

Produces evidence-linked status, triage, and coordination across a declared set of software repositories.

**Best for:** Software teams coordinating issues, pull requests, dependencies, and delivery status across related repositories.

## Example

**Request:** Review four related repositories for this release and identify stale pull requests, unassigned blockers, and documentation drift.

**Expected outcome:** A timestamped, link-backed status table; explicit blocker and dependency judgments; documentation differences; and owner-ready follow-ups without changing GitHub state.

## Package contents

- `CLAW.md` defines the agent and provides its portable `SOUL.md` content.
- `workspace/AGENTS.md` defines the operating workflow, deliverables, and completion criteria.

Review the package before applying it. Claws can create agents and may declare
additional capabilities; this starter currently has no package, MCP, or cron dependencies.
