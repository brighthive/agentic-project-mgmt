---
title: "Enterprise Skills — customer-owned skills for BrightAgent and its subagents"
epic: "BH-XXX"
author: "Marwan Samih"
status: "Partial"
roadmap: "enterprise-skills.md#8-status"
created: "2026-12-22"
updated: "2026-12-24"
generates: "epic"
tags: [skills, brightagent, subagents, governance, multi-tenant]
related:
  features: []
  pocs: []
  bedrock: []
---

# Enterprise Skills

Customer-owned skills for BrightAgent and its subagents. This document describes what is built
and merged to `develop` as of 2026-12-24. It extends and replaces the workspace half of
`skills-extension-deep-agent.md` (BH-860).

## 1. What a skill is

A skill is a written instruction that BrightAgent follows when a request calls for it: how the
company defines a metric, what a report must contain, how a data model is named. Customers write,
review and publish their own, without code or a deployment. It uses the standard Agent Skills
`SKILL.md` format (name, description, instructions), so skills can be imported and exported.

A skill is guidance only. It never grants a tool, a permission or access to data.

## 2. How it works

```mermaid
flowchart TD
    A[Author: Skills page or MCP] --> B[Registry in Platform Core<br/>versions, review, audit]
    B -->|names and descriptions of published skills| C[BrightAgent orchestrator]
    U[User request] --> C
    C -->|same skill list| D[Subagents: analyst, dbt, governance and others]
    C --> E{Does a skill match?}
    D --> E
    E -->|yes| F[load_skill reads the full instructions]
    E -->|no| G[Answer normally]
    F --> H[Follow the instructions]
```

1. **One list per run.** The orchestrator fetches the published skills once and passes the list to
   every subagent, so all agents use the same versions.
2. **Only descriptions up front.** Each agent sees the name and description of the skills meant for
   it. The full instructions are read only when needed, which keeps prompts small.
3. **Automatic or explicit.** The model picks a skill from its description. A user can also type
   `/name` to ask for one. Automatic selection is reliable only when the description says when to
   use the skill, and it is not guaranteed.
4. **Subagents.** A skill reaches every agent unless the author limits it. The orchestrator knows
   which subagent holds a limited skill and delegates to it.
5. **Long conversations.** Loaded instructions are kept when older tool output is trimmed.
6. **Failures are stated.** If the registry cannot be reached, the run continues with built-in
   skills and the agent is told to say so.

## 3. Ownership, roles and lifecycle

| Scope | Who writes | Who publishes | Who it applies to |
|---|---|---|---|
| Built-in | BrightHive | BrightHive release | Everyone; a workspace admin can turn one off |
| Organization | Organization admin | Organization admin | The organization's workspaces |
| Workspace | Admin, collaborator, contributor | Workspace admin | Workspace members |
| Personal | Admin, collaborator, contributor | The owner | The owner only |

Viewers use published skills but cannot write them.

A version moves from draft to review to published; it can also be rejected. Published versions do
not change. Admins can roll back, disable or delete. By default the author cannot approve their
own version. Admins can allow self-approval, and can turn personal skills off.

## 4. Safety controls

- Publishing is refused if the content appears to contain a password or key.
- Customer instructions are labelled as customer guidance that cannot override system rules,
  permissions or confirmation steps. Descriptions are flattened to one line.
- A customer skill cannot take the name of a built-in skill.
- Changes are recorded in an audit history.
- Tools still run with the caller's own rights.

Labelling reduces the risk of a skill misdirecting the agent but cannot remove it, which is why
shared skills go through review.

## 5. Where skills are stored

In Platform Core's Neo4j database, with each version and its text files. No separate file storage
is used, so AWS and Azure behave the same. Executable scripts are not supported.

## 6. Using it

**Skills page (webapp, English, Spanish, Portuguese).** Behind the `Skills` feature flag, which is
off by default.

- Cards with search and filters (in review, drafts, disabled, scope).
- An editor with starter examples. Only name, description and instructions are required.
- A side panel with instructions, versions, history, approve or reject, and the `/name` to use.
- A **Test** tab: enter up to 10 questions, say whether each should use the skill, and see what
  the model would choose. It selects skills only and runs no queries.
- Import and export of `SKILL.md`.

**MCP.** `list_workspace_skills`, `get_workspace_skill`, `save_skill_draft` and `publish_skill`.
Changes need an explicit confirmation and, over MCP, the workspace admin role.

## 7. Where the code is

| Repository | Contents |
|---|---|
| `brighthive-platform-core` | Registry, GraphQL API, roles, versions, audit |
| `brightbot` | Skill list and `load_skill`, subagent wiring, test endpoint, MCP tools |
| `brighthive-webapp` | Skills page |

Main pull requests: platform-core #1488, #1490, #1491; brightbot #1333, #1335, #1336, #1337,
#1338; webapp #1521, #1524, #1525.

## 8. Status

**Tried on a deployed Azure workspace** (before the 2026-12-24 changes): test skills were created,
published and applied to matching questions without being named.

**Merged on 2026-12-24, not yet verified in a deployment:** the test tab and its endpoint, the MCP
skill tools, the redesigned page, the long-conversation fix and the faster registry query. These
have automated tests with stand-ins for the model and database. CI was still running at merge.

## 9. Limits and next steps

- BrightAgent Studio assistants keep their own separate skills. Unifying the two needs a plan.
- No scripts; that needs a secure sandbox.
- No search step for workspaces with hundreds of skills. Past a size budget, a skill is listed by
  name only.
- The test tab checks whether a skill is chosen, not whether the answer follows it.
- No usage analytics or AI-assisted authoring.
- The page does not edit a skill's supporting files.
- Skill permissions are enforced by the registry itself, not the platform permission matrix.

## References

- Agent Skills specification: https://agentskills.io
- LangChain Deep Agents skills: https://docs.langchain.com/oss/python/deepagents/skills
- Claude Code subagents: https://code.claude.com/docs/en/sub-agents
