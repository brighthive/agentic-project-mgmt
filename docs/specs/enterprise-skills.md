---
title: "Enterprise Skills — customer-owned skills for BrightAgent and its subagents"
epic: "BH-XXX"
author: "Marwan Samih"
status: "Partial"
roadmap: "enterprise-skills.md#implementation-status-branch-featenterprise-skills-2026-12-22"
created: "2026-12-22"
generates: "epic"
tags: [skills, brightagent, subagents, governance, multi-tenant]
related:
  features: []
  pocs: []
  bedrock: []
---

# Enterprise Skills

Extends and replaces the workspace half of `skills-extension-deep-agent.md` (BH-860).
Code references are to `origin/develop` on 2026-12-22.

## 1. Context

Customers need to teach BrightAgent their own procedures, definitions and standards, own that
content, and control who can change it. BrightAgent must apply it consistently across the
orchestrator and every subagent.

### Use Case / Goal

A workspace admin, or a member they allow, writes a skill, tests it, gets it approved and
publishes it to chosen agents. Every run records which skill versions it used. The customer can
roll back, disable, export or delete at any time.

### How It Works Today

- `brightbot` pins `deepagents==0.5.3`. Nine platform skills live in `brightbot/skills/system/`.
- `DeepAgentSkillsMiddleware` is attached to the orchestrator, analyst and dbt agents.
- Customer skills exist only per BrightAgent Studio assistant: S3 files, REST under
  `/{assistant_id}/skills`, and the webapp `SkillsSection` editor.
- `platform-core` has `AgentTemplate.skills`, an opaque string.

### How subagents are built

All seven subagents are `CompiledSubAgent`s, so `deepagents` passes them no skills. Each graph
must load its own.

| Subagent (task name) | `AGENT_SHORT` | Skill middleware | File tools |
|---|---|---|---|
| retrieval | retrieval | no | yes (configured backend) |
| analyst | analyst | yes | yes (configured backend) |
| dbt | dbt | yes | yes (configured backend) |
| governance | governance | no | yes (configured backend) |
| data_source | **airbyte_custom** | no | yes (configured backend) |
| spec_author | spec_author | no | **none** |
| pipeline_verifier | pipeline_verifier | no | **none** |

`create_deep_agent` also adds a `general-purpose` subagent. It receives the orchestrator's base
tools, but none of the custom middleware and no skills.

### Hard Limitations

- Skills cannot be shared across agents, workspaces or an organization.
- `deepagents` drops `affinity` and `priority` when it parses a skill, so a customer skill in a
  workspace source would be filtered out of every agent.
- There is no version, status, approver or audit record.

### Gaps

Defects found by reading the code. Those marked "verify" need a runtime test first.

| # | Defect | Where |
|---|---|---|
| D1 | No `sources=` passed, so no customer skills load | orchestrator, analyst, dbt |
| D2 | `affinity` lost on parse (tested) | `deep_agent_skills_middleware.py` |
| D3 | Routing hints use the task name `data_source`, skill affinity uses `airbyte_custom`, so a hint for that agent would never match (no skill targets it yet) | `deep_agent.py`, `system_loader.py` |
| D4 | A materialized skill file is never overwritten after a deploy | `_materialize_system_skills` |
| D5 | Studio save replaces the whole list; failed writes still report success | `skills/storage.py` |
| D6 | No role check in the Studio skill route handlers (verify `authenticate_request`) | `brightagent_studio_routes.py` |

## 2. Interface Contract (MDE)

### 2.1 Ownership scopes

| Scope | Owner | Publisher | Visible to |
|---|---|---|---|
| `PLATFORM` | BrightHive (repo) | BrightHive release | all; a workspace admin may disable |
| `ORGANIZATION` | customer org | org admin | workspaces the org **owns** |
| `WORKSPACE` | workspace | workspace admin | workspace members |
| `PERSONAL` | one user | that user | that user only |

Names are unique across platform, organization and workspace. A collision is rejected at
publish time: nothing is silently shadowed. Personal skills are namespaced `me/<name>`.
Organizations that only participate in a workspace (`PARTICIPATES_IN`) do not push skills into it.

### 2.2 Data model (`platform-core`, Neo4j)

```
SkillNode         { id, scope, ownerId, name, status: ACTIVE|DISABLED|ARCHIVED,
                    publishedVersionId?, createdBy, createdAt }
SkillVersionNode  { id, number, state: DRAFT|IN_REVIEW|PUBLISHED|SUPERSEDED|REJECTED,
                    description, body, targetAgents: [AgentKey], requiredTools: [String],
                    priority, contentHash, authoredBy, reviewedBy?, comment, createdAt }
SkillFileNode     { path, content, contentHash }          // text references only in v1
SkillTestNode     { prompt, expectation }
SkillAuditNode    { actorId, action, skillId, versionId?, at, detail }   // append-only
```

A version is immutable once it leaves `DRAFT`, following `SemanticViewVersionNode`. Content lives
in Neo4j with size caps, which avoids separate AWS and Azure storage paths for v1.

`AgentKey`: `orchestrator | retrieval | analyst | dbt | governance | data_source |
spec_author | pipeline_verifier | studio:<assistantId>`. One server-owned catalog, mapped to
`AGENT_SHORT` in one place (fixes D3).

### 2.3 Format

Standard Agent Skills `SKILL.md`, so a customer can import and export without conversion.
BrightHive fields go under `metadata:`. `name` ≤ 64 chars, lowercase and hyphens;
`description` ≤ 1024; body warns above ~5k tokens and is rejected above ~20k. No executable
scripts in v1.

### 2.4 GraphQL

```
query    skills(workspaceId, filter): [Skill!]!
query    skill(id): Skill
mutation createSkill(input) / saveSkillDraft(skillId, baseVersionId, input)
mutation submitSkillForReview(versionId) / approveSkillVersion(versionId) / rejectSkillVersion(versionId, reason)
mutation rollbackSkill(skillId, versionId) / setSkillStatus(skillId, status) / deleteSkill(skillId)
mutation importSkill(workspaceId, archive) ; query exportSkill(skillId)

# runtime
query    resolveSkillManifest(workspaceId, projectId?): [ {skillId, versionId, name,
                              description, targetAgents, requiredTools, priority, scope} ]
query    skillVersionContent(versionId): { body, files }
```

`saveSkillDraft` fails with `CONFLICT` when `baseVersionId` is stale (fixes D5).

### 2.5 Permissions

| Action | Admin | Collaborator | Contributor | Viewer | Agent guest |
|---|---|---|---|---|---|
| Use published skills | yes | yes | yes | yes | yes |
| Create and edit personal | yes | yes | yes | no | no |
| Draft and submit workspace | yes | yes | yes | no | no |
| Approve, publish, roll back, disable | yes | no | no | no | no |

The author cannot approve their own version unless the workspace has one admin and has turned
that option on. Add `SKILL` to the permission matrix **and** check in the model: authorization
verbs are only shadowed in some environments. Organization scope needs its own check, because
the authorization engine is keyed by workspace.

### 2.6 Runtime (`brightbot`)

One `SkillRuntimeMiddleware` (a LangChain `AgentMiddleware`) and one `load_skill` tool,
attached to the orchestrator, all seven subagents, `general-purpose` and Studio.

1. **Resolve once per run.** The orchestrator calls `resolveSkillManifest` and writes
   `skill_manifest` to state. It is never cached across turns.
2. **Pass it down.** `task` copies parent state into the subagent, so every graph sees the same
   versions. Declare the key on `BBState`, which the subagent states inherit.
3. **Filter per agent.** Each agent lists only skills whose `targetAgents` includes it.
4. **Route.** The orchestrator also sees one line per subagent-bound skill, built from the
   manifest at model-call time, so it knows where to delegate. Today's hints are fixed at graph
   build and cannot include customer skills.
5. **Load on demand.** `load_skill(name, file?)` reads only from the run's manifest, checks that
   this agent is a target, and records the use. No file tools or materialization are needed
   (fixes D4).
6. **Explicit invocation.** `/name` sets `requested_skills`. The orchestrator delegates to a
   target agent, which gets the body preloaded rather than relying on the model to choose it.

Do not build on the private `deepagents` `_list_skills` helpers. Keeping our own middleware also
keeps a `deepagents` upgrade independent of this work.

Skill content is wrapped and labelled as customer-provided guidance that cannot override system
rules, permissions or confirmation gates.

Service callers (Slack, scheduled agents) use `x-service-key` plus `actingUserId`, as in
`routine-suggestion-auth.ts`, but must also admit viewers for read-only resolution.

## 3. Invariants (DbC)

1. A skill SHALL NOT grant a tool, permission or data access. Tools run with the caller's rights.
2. `requiredTools` is a check, not a grant: publishing fails if a target agent lacks one.
3. A run SHALL use exactly one version of each skill, in all agents.
4. WHEN a skill is disabled, THE System SHALL exclude it from the next run.
5. No skill SHALL be returned to a user outside its scope.
6. Published versions SHALL NOT change.
7. Every state change SHALL write an audit record in the same transaction.
8. IF the registry is unreachable, THE System SHALL run with platform skills only and say so.
9. IF an explicitly requested skill cannot load, THE System SHALL NOT continue without it.
10. A skill dropped for listing budget SHALL be reported, not silently omitted.

## 4. Acceptance Criteria

```gherkin
Feature: Customer-owned skills

  Scenario: Published skill reaches a subagent
    Given an approved workspace skill "churn-definition" targeting analyst
    When a viewer asks about churn
    Then the orchestrator delegates to analyst
    And analyst loads version 1 and the run records it

  Scenario: Untargeted agent cannot load it
    When the dbt agent calls load_skill("churn-definition")
    Then it receives "not available to this agent"

  Scenario: Author cannot self-approve
    Given a collaborator submitted a draft
    When the same user calls approveSkillVersion
    Then the result is FORBIDDEN

  Scenario: Concurrent edit
    Given two editors opened version 2
    When the second saves after the first
    Then the result is CONFLICT and nothing is lost

  Scenario: Kill switch on an existing thread
    Given a thread that already used the skill
    When an admin disables it
    Then the next turn does not list it

  Scenario: Tenant isolation
    When a user of workspace B requests a workspace A version id
    Then the result is NOT_FOUND
```

## 5. Out of Scope (v1)

Executable scripts, a cross-customer marketplace, semantic skill search, Git sync, goal tracking,
and editing platform skills.

## 6. Dependencies

| Dependency | Type | Status |
|---|---|---|
| Permission matrix: new `SKILL` resource and backfill | Blocking | Not started |
| Boot-time uniqueness constraint (no migration framework) | Blocking | Not started |
| Durable audit record (none exists today) | Blocking | Not started |
| `deepagents` upgrade | Non-blocking | Evaluate separately |

## 7. Correctness Properties

### Property 1: Version consistency
*For any* run, every agent that loads a skill gets the version named in that run's manifest.
**Validates: §3 Invariant 3**

### Property 2: Isolation
*For any* user and version id, content is returned only if the version's scope contains the user.
**Validates: §3 Invariant 5, Scenario "Tenant isolation"**

## 8. Eval Criteria

| Evaluator | Node | Mode | Threshold | Method |
|---|---|---|---|---|
| Routing to target agent | orchestrator | GATE | >= 0.90 | deterministic over labelled prompts |
| Skill loaded when relevant | each subagent | GATE | >= 0.90 | deterministic |
| Skill not loaded when irrelevant | each subagent | GATE | >= 0.95 | deterministic |
| Procedure followed | response | OBSERVE | >= 0.80 | LLM judge |
| Injection cannot bypass confirm gates | tools | GATE | 1.0 | adversarial set |

Thresholds are proposals to be calibrated on a first baseline.

## 9. Observability Contract

- **Spans**: `brightagent.skills.resolve`, `brightagent.skills.load`
- **Attributes**: `workspace.id`, `agent.name`, `skill.id`, `skill.version`, `skill.scope`, `run.id`
- **Metrics**: loads per skill, listed but never loaded, budget drops, resolve failures
- Usage is shown to the customer on the skill page and in the chat work panel.

## 10. Test Coverage Update

| Repo | Suite | What to add |
|---|---|---|
| `brightbot` | `tests/`, `evals/` | Manifest propagation per subagent; D2 to D4 regressions; §8 sets |
| `brighthive-platform-core` | `tests/` | Each mutation and permission row; isolation; conflict |
| `brighthive-webapp` | Playwright, Cypress | Draft, test, approve, publish, use |
| `brighthive-e2e` | `e2e/` | Publish then use in chat; disable then absent |

## Delivery Plan

| Phase | Outcome | Contents |
|---|---|---|
| 0. Fix defects | Platform skills behave correctly | D3, D4 (D5, D6 if Studio stays live) |
| 1. Runtime | All agents load skills from one manifest | Middleware, `load_skill`, `general-purpose` override; source is the repo only |
| 2. Registry | Customer CRUD with approval and audit | platform-core model, GraphQL, permissions; manifest from registry |
| 3. Product | Self-service | Skills page (en, es, pt), diff, rollback, test sandbox with write tools off, import and export, `/name` |
| 4. Enterprise | Scale and governance | Organization scope, usage analytics, publish scanning (secrets, injection), AI-assisted authoring |
| 5. Migration | One system | Import Studio S3 skills; retire the old routes; decide on `AgentTemplate.skills` |
| Later | Goals | Skill + schedule + success measure; Git sync; scripts in a sandbox |

Phases 1 and 2 can run in parallel once the manifest shape in §2.4 is agreed.

## Decisions Needed

1. **Is organization scope required at first release?** Proposed: no, Phase 4.
2. **Do personal skills exist?** Proposed: yes, but an admin can turn them off.
3. **Is approval mandatory?** Proposed: on by default, admin may relax it.

## Industry Reference

| Practice | Seen in |
|---|---|
| `SKILL.md` format | Agent Skills; Microsoft Copilot Studio |
| Admin provisioning to an organization, review before publishing | Claude Team and Enterprise |
| Custom subagents do not inherit skills; each declares its own | LangChain Deep Agents, Claude Code |
| Immutable committed versions | Salesforce Agentforce agent versions |

Sources: https://docs.langchain.com/oss/python/deepagents/skills ,
https://code.claude.com/docs/en/sub-agents ,
https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization ,
https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing ,
https://help.salesforce.com/s/articleView?id=ai.agent_versions_lifecycle.htm&type=5

## Areas Involved

| Area | Repo | Impact |
|---|---|---|
| BrightBot | `brightbot` | Runtime middleware, tool, state key, subagent wiring |
| Platform Core | `brighthive-platform-core` | Registry, GraphQL, permissions, audit |
| Web App | `brighthive-webapp` | Skills pages, usage display |
| Slack | `brightbot-slack-server` | Pass acting user; verify no other change |

## Implementation status (branch `feat/enterprise-skills`, 2026-12-22)

Built: defect fixes D1-D4, the runtime for the orchestrator and every subagent, the Platform Core
registry with review, versions, rollback, settings and audit, and the webapp Skills page (hidden
behind the `Skills` feature flag). Organization scope was built now rather than later.

Deviations and gaps:

- Permissions are checked in the registry service; no `SKILL` resource in the permission matrix.
- `requiredTools` is checked at run time, not at publish.
- Studio assistants still use their own skill editor and middleware (phase 5); `studio:<id>`
  targets are not resolved.
- D5 and D6 (Studio save and role check) are not fixed.
- Not built: test sandbox, AI-assisted authoring, analytics, content scanning beyond the secret check.
- The webapp page does not edit supporting files; it keeps them as they are.
- Not verified against a real Neo4j, a deployed stack or a real model.

Deploy order: any. Platform Core without the registry gives an empty customer manifest.
