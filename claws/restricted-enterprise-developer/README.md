# Restricted enterprise developer

Delivers software work in an enterprise environment with restricted network, registry, plugin, and tool access.

**Best for:** Enterprise developers working in controlled environments where public registries and external services may be unavailable.

## Example

**Request:** Fix a build that tries to download a public package even though this environment requires the internal npm mirror.

**Expected outcome:** A repository-grounded diagnosis, an approved-source configuration change or precise access blocker, focused build evidence, and no attempt to circumvent network policy.

## Package contents

- `CLAW.md` defines the agent and provides its portable `SOUL.md` content.
- `workspace/AGENTS.md` defines the operating workflow, deliverables, and completion criteria.

Review the package before applying it. Claws can create agents and may declare
additional capabilities; this starter currently has no package, MCP, or cron dependencies.
