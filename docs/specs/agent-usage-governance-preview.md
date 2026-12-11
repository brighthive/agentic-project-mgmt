---
title: Agent usage governance preview and saved settings
status: In Progress
created: 2026-12-08
tags: [billing, governance, webapp]
related:
  features: []
---

# Agent usage governance preview and saved settings

## 1. Context

The new Workspace Settings → Usage screen needs interactive agent/model,
temperature, per-action approval/block thresholds, token budgets and tool controls
for demonstrations. The user requested saving these values in Core even before
runtime enforcement exists, plus Playwright coverage and a local staging preview.

## 2. Interface contract

- `workspaceAgentGovernance(workspaceId: ID!): JSON` returns saved configuration
  or null when none exists.
- `saveWorkspaceAgentGovernance(workspaceId: ID!, settings: JSON!): JSON!`
  replaces the workspace configuration and returns the stored value.
- Payload: `{agents: [{agent, model, temperature, approvalCents, stopCents,
  tokens, calls, tools}]}`. Stable agent keys, model tiers and tool keys match
  the demo choices. Prices are integer USD cents.
- Persist one JSON string on `WorkspaceNode.agentGovernanceJson`. No billing,
  agent execution, vendor pricing or credential storage is involved.
- Both operations require an authenticated, active admin of the requested
  workspace, verified using the caller's identity. A workspace ID is not authority.

## 3. Invariants

- Reject unauthenticated callers, non-admins and admins of another workspace.
- Validate structure, unique agent keys, finite numbers and ordered thresholds.
  X is nonnegative and strictly below Y; no runtime configuration is applied.
- Missing configuration starts from demo defaults. Loading failures never look
  like successfully loaded defaults. Failed saves retain edits and show failure.
- Saving replaces only this workspace's governance property. Repeat saves of the
  same payload are idempotent. Last completed save wins between browser sessions.
- Switching workspaces clears the editor; another workspace's settings never
  appear or save under the new workspace ID.

## 4. Acceptance criteria

1. An admin changes each agent independently and saves; reload restores all values.
2. The cost simulator runs at or below X, requests approval above X through Y,
   and blocks above Y. Moving thresholds preserves X < Y.
3. Zero tool calls disables tools. Reset resets only the selected agent's draft.
4. A failed read offers retry; a failed save preserves changes and offers retry.
5. Unauthorized reads/writes fail before configuration storage is accessed.
6. The UI remains usable at 320px and all new copy exists in en/es/pt.

## 5. Out of scope

Runtime policy enforcement, billing/Stripe changes, live model pricing, real
agent/tool discovery, deployment and changes to shared staging service code.

## 6. Dependencies and rollout

Core owns the additive contract and generated schemas first; webapp consumes it.
Run local Core against staging data and the local webapp against that Core to
verify the new contract before deployment. Existing callers ignore the property.
Removing the UI or resolver leaves stored JSON inert and does not change usage.

## 10. Test coverage update

- Core unit tests: auth/tenant boundary, valid roundtrip, missing configuration,
  malformed/oversized payloads, storage failures and idempotent replacement.
- Webapp Playwright: real route with GraphQL fixtures; save/reload, thresholds,
  per-agent independence, tools/reset, load/save failures, mobile and role access.
- Local staging smoke: page navigation and Core persistence using the documented
  test workspace; report separately from hermetic browser assertions.
