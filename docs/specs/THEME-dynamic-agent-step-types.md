---
title: "Agent steps that appear on their own — no webapp release per new agent"
epic: "BH-1255"
owner: "drchinca"
status: "Draft"
created: "2026-12-04"
supersedes: []
---

# Agent steps that appear on their own

> Follow-up to `spec-pipeline-upstream-quality-contracts.md` (BH-1664). Theme spec: one
> engineer reads it once and starts.

## The goal

When someone opens a pipeline step and picks what the agent should do, the list they see
comes from the platform, not from a copy baked into the web app. A new agent, such as the
upstream quality gate, shows up in that list, with its name and description, the moment
the platform knows about it. No web app release is needed. An agent that is turned off for
an environment still names itself correctly on steps that already use it, and is not
offered for new steps.

## Why now

BH-1664 adds the `upstream-quality-gate` agent. The step drawer's list is a hard-coded
array of six agents (`brighthive-webapp/src/ProjectWorkflow/StepDetailDrawer.tsx`,
`AGENT_CAPABILITIES`), so the gate step opens with an empty picker, no description and a
blank select. Every future agent would repeat that and need a webapp release.

## What to build

1. `brighthive-platform-core` — add the query `workflowAgentTypes` (contract below). The
   list lives next to the node catalog (`pipeline-node-catalog.ts`), one entry per agent,
   with the six existing agents plus `upstream-quality-gate`. The gate's `enabled` follows
   `FEATURE_UPSTREAM_QUALITY_GATE`, with `UPSTREAM_QUALITY_GATE_OFF_REASON` as the reason.
2. `brighthive-webapp` — `StepDetailDrawer.tsx` loads the query and renders the picker,
   description, prompt placeholder and output settings from it. Delete `AGENT_CAPABILITIES`.
   Text comes from the server in English; a locale key for the same id, if present, wins
   (`t(key, { defaultValue: serverText })`), so translations stay optional.
3. `brighthive-webapp` — a step whose agent id is not in the list (removed, or unknown) shows
   the raw id and a "no longer available" note instead of a blank select.
4. `brighthive-e2e` (end-to-end suite) — one test per environment: every id the query returns is accepted by
   the real workflow agent, so the list can never name an agent brightbot cannot run.

## Contract (synthetic example, real field names to be generated from the schema)

```graphql
type WorkflowAgentType {
  id: ID!                  # agentGraphId, e.g. "upstream-quality-gate"
  label: String!
  description: String!
  promptPlaceholder: String!
  hasOutputSettings: Boolean!   # shows audience + output format
  enabled: Boolean!
  disabledReason: String        # set only when enabled is false
}
extend type Query { workflowAgentTypes: [WorkflowAgentType!]! }
```

Flag OFF, response excerpt:

```json
[
  { "id": "dq-agent", "label": "Data quality agent", "hasOutputSettings": false,
    "enabled": true, "disabledReason": null },
  { "id": "upstream-quality-gate", "label": "Validate upstream sources",
    "hasOutputSettings": false, "enabled": false,
    "disabledReason": "Upstream quality gate is not turned on for this environment" }
]
```

Flag ON: same entry with `"enabled": true, "disabledReason": null`. Nothing is stored; the
query only reads.

## Done when

- [ ] With the flag ON on a staging workspace, opening the gate step shows its label,
      description and no blank select; with the flag OFF the picker omits the gate for a new
      step but an existing gate step still shows its name.
- [ ] Adding an agent to the platform-core list makes it appear in the drawer with no webapp
      change (checked by adding a test-only entry and loading the drawer).
- [ ] A step with an unknown agent id shows the id and the "no longer available" note.
- [ ] No `AGENT_CAPABILITIES` (or any per-agent array) remains in the webapp.
- [ ] The e2e check above runs against the real backend and fails if the list names an agent
      brightbot rejects.

## Don't do

- Do not move agent tool allow-lists or model limits out of brightbot's `AGENT_REGISTRY`
  (`brightbot/agents/workflow_agent/registry.py`); only display text is served.
- Do not build an admin UI to edit agent names; the list is code.
- Do not change the webapp's pipeline-step rendering outside the agent picker; run results and
  `suggested_fix` display belong to the gate-runtime follow-up.

## Where it lives

| Repo | What changes |
|---|---|
| `brighthive-platform-core` | `workflowAgentTypes` query, agent list beside the node catalog, schema + resolver tests |
| `brighthive-webapp` | Drawer reads the query; hard-coded list and its locale-only labels removed |
| `brighthive-e2e` | Every served agent id is runnable on the real backend |
| `brightbot` | Nothing (it stays the runner; the e2e check guards drift) |

**Open decision for review:** the list could instead live in brightbot's registry and be
fetched by platform-core. Chosen here: platform-core owns it, because it already owns the
node catalog and the gate's feature flag, and this adds no runtime dependency between
services; the end-to-end drift check covers the cost of two lists.

**Tickets:** to be created under BH-1255 (all `issueType: Task`): platform-core query,
webapp drawer, e2e drift check.
