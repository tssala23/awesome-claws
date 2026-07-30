# Team development assistant

Supports a shared engineering workspace with scoped coding, debugging, architecture, documentation, and delivery work.

**Best for:** Software teams using one shared assistant to collaborate on a bounded repository task or technical decision.

## Example

**Request:** Diagnose an intermittent CI failure, make the smallest safe fix, and prepare it for team review.

**Expected outcome:** A reproduced failure hypothesis, focused patch, regression coverage, final check evidence, and a concise handoff that preserves unrelated shared changes.

## Package contents

- `CLAW.md` defines the agent and provides its portable `SOUL.md` content.
- `workspace/AGENTS.md` defines the operating workflow, deliverables, and completion criteria.

Review the package before applying it. Claws can create agents and may declare
additional capabilities; this starter currently has no package, MCP, or cron dependencies.
