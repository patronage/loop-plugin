---
name: patronage-loop
description: Use Patronage Loop for project-scoped marketing operations, reports, approvals, and activity.
---

# Patronage Loop

Use the Patronage Loop MCP tools installed with this skill. Patronage Loop is project-scoped: before reading or changing marketing data, confirm the active Project when the user's request does not make it clear.

## Workflow

1. Inspect the available Patronage Loop tools and their input schemas.
2. Confirm or select the active Project before project-scoped work.
3. Prefer read-only discovery before proposing a mutation.
4. Explain the intended effect and request confirmation when a tool reports that approval is required.
5. Return Patronage Loop's report, receipt, approval, or activity link when one is available.

Never ask the user to paste API keys or provider credentials into chat. Browser authentication and connection setup belong to Patronage Loop. Treat authorization, connection-required, pending-approval, and policy-denial results as product states; preserve their suggested next action instead of working around them.

Use public support at https://www.patronage.com/loop/support. Report suspected security vulnerabilities through the private channel documented in the generated plugin's `SECURITY.md`, not through a public issue.
