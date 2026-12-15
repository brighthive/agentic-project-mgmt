---
title: "Table contract check: one check, every caller"
epic: "BH-1255"
author: "drchinca"
status: "Review"
created: "2026-12-10"
generates: "tickets"
tags: [quality, contracts, nusa, r9, mcp, skills]
related:
  features: []
  pocs: []
  bedrock: []
---

# Table contract check: one check, every caller

Tickets: BH-1669 (Azure sync), BH-1670 (contract link), BH-1671 (shared check),
BH-1672 (MCP tools, agent tool, skill), BH-1673 (scheduled checks), BH-1674 (documentation stage). Builds on the upstream gate
spec, [`spec-pipeline-upstream-quality-contracts.md`](spec-pipeline-upstream-quality-contracts.md)
(#219). Decision record: [ADR-0004](../adr/0004-a-tables-contract-is-held-per-project-and-stage.md).

## 1. Context

Nestlé USA (NUSA) R9 asks for a data contract defined once and checked at every lifecycle stage.
The check already exists: input columns and types against an INPUT TargetSchema, plus saved
PRE_ELT quality rules, with a suggested fix on every finding. But only the spec-driven
pipeline's "Validate upstream sources" step calls it (`evaluate_upstream_gate`). A table that no
pipeline reads is never checked, and agents and people can't ask for the check.

This spec turns it into one call, "check this table against its contract at this stage", used by
four callers.

**MCP first.** The MCP tools (`check_table_contract`, `bind_table_contract`) are the primary surface:
corporate agents (Claude Code, Codex, NestléGPT) and people reach Brighthive through them. The BrightAgent
agent tool and the skill are thin layers that call the same function and teach agents to use the MCP tools;
the pipeline gate and scheduled checks reuse the same call underneath.

```mermaid
flowchart LR
  G[Pipeline gate step] --> C
  M[MCP: check_table_contract] --> C
  A[Agents: skill + tool] --> C
  S[Scheduled quality check] --> C
  C[check_table_contract] --> L[(HAS_CONTRACT link<br/>per project + stage)]
  C --> W[(Warehouse columns)]
  C --> R[Shared rule runner<br/>stage-filtered]
```

**Out of scope for this slice:**

- the dq-agent starting from the contract;
- checks triggered by ADF runs (ADF doesn't yet tell us which tables a run wrote);
- freshness, completeness and owner fields on the contract.

**Documentation stage (BH-1674).** R9's fourth stage is documentation, and R10 asks to flag docs
that drifted. With `include_docs=true` the same call also reads the asset's catalog fields
(`dataAssets.fields { name dataType description }`, only those fields) and compares them with every
linked contract and the real columns. Docs problems are warnings: reported, never failing the check. It is a mode of the one check, not a new
`QualityStage`: the contract linked at the requested stage is the reference, so no platform-core
change is needed.

## 2. Interface Contract

**Port first.** All reads go through one port, `UpstreamGatePort` (catalog, contract lookup, warehouse columns, stage-filtered rule run). The first adapter is `WarehouseUpstreamGate`: platform API plus the warehouse's `information_schema` through the existing warehouse connection registry, so Synapse, Snowflake, Databricks and the rest need no per-engine branch in the check. The test adapter is a fake with failure injection.

**brightbot, `brightbot/quality/contract_check.py`:**

```python
def check_table_contract(
    *, workspace_id: str, table: TableRef, stage: QualityStage,
    project_id: str | None, sources: UpstreamGatePort, caller: ContractCaller,
    include_docs: bool = False,
) -> ContractReport: ...

@dataclass(frozen=True, slots=True)
class TableRef:            # one of: asset id, or schema-qualified name the catalog resolves
    asset_id: str | None
    fqn: str | None

@dataclass(frozen=True, slots=True)
class ContractReport:
    asset_id: str | None
    fqn: str
    stage: QualityStage                       # PRE_ELT | ELT | POST_ELT
    contracts_checked: tuple[ContractRef, ...]  # schema_id, name, pinned_version, current_version
    rules_ran: int
    findings: tuple[GateFinding, ...]         # existing type, upstream_contracts.py:113
    @property
    def passed(self) -> bool: ...             # no findings
```

`GateFinding.kind` keeps its existing values (`upstream_contracts.py:16`): `missing_column`,
`type_mismatch`, `rule_failed`, `rule_error`, `asset_not_found`, `contract_not_found`,
`introspection_failed` and `wrong_warehouse`. The documentation stage adds `undocumented_column`
(a contract column with no catalog description), `stale_doc_column` (the catalog documents a column
the table no longer has) and `doc_type_mismatch` (the catalog `dataType` disagrees with the contract
type). Every finding carries `suggested_fix` and `fix_source`.

`UpstreamGatePort` (moved from `workflow_agent/upstream_quality_runtime.py:77` to
`brightbot/quality/`) gains:

```python
def table_contracts(self, *, workspace_id: str, asset_id: str,
                    project_id: str | None, stage: QualityStage) -> list[LinkedContract]: ...
def asset_field_docs(self, *, workspace_id: str, asset_id: str) -> list[FieldDoc] | None: ...
    # FieldDoc(name, data_type, description); None means the read failed
```

**platform-core GraphQL:**

```graphql
type TableContract {
  schemaId: ID!  schemaName: String!  jsonSchema: String!
  projectId: ID!  stage: QualityStage!
  pinnedVersion: Int!  currentVersion: Int!  boundBy: ID!  boundAt: DateTime!
}
tableContracts(workspaceId: ID!, assetId: ID!, projectId: ID, stage: QualityStage): [TableContract!]!
bindTableContract(workspaceId: ID!, projectId: ID!, assetId: ID!, schemaId: ID!, stage: QualityStage!): TableContract!
  # errors: NOT_FOUND (asset/schema/project not in workspace) | FORBIDDEN | INVALID_SCHEMA (no jsonSchema)
```

`applyPipelineFromSpec` additionally returns `unboundInputs: [String!]!`. The gate payload
stores `inputSchemaIds: [ID!]` in place of `inputSchemas: [String!]`.

**MCP tools (brightbot):**

| Tool | Permission | Input | Output |
|---|---|---|---|
| `check_table_contract` | `MCP_READ` | `table`, `stage`, `project_id?`, `include_docs=false` | `ContractReport` as JSON |
| `bind_table_contract` | governance write, preview then confirm | `table`, `schema`, `stage`, `project_id`, `confirm=false` | `status: preview\|applied`, the link |

The agent tool `check_table_contract` calls the same function. The skill
`brightbot/skills/system/table-contract-check/SKILL.md` has
`affinity: [supervisor, analyst, dbt]`.

## 3. Invariants

1. Every caller (gate, MCP, agent tool, scheduled check) goes through `check_table_contract`. No caller compares columns or runs PRE_ELT rules itself.
2. `stage` is always explicit. Rules run only for that stage.
3. `check_table_contract` never publishes an alert. Each caller publishes at most one alert per table per run through its existing path.
4. Contracts are found by asset id through `HAS_CONTRACT`, never by schema name.
5. IF a table has no linked contract for the stage, THEN THE System SHALL return a `contract_not_found` finding, never a pass.
6. IF a contract, catalog or warehouse read fails, THEN THE System SHALL return a finding (`introspection_failed` or `rule_error`), never a pass.
7. A `HAS_CONTRACT` link never crosses workspaces. `bindTableContract` requires project-update rights in that project.
8. Binding is idempotent per (asset, project, stage): re-binding updates the link and never creates a second one.
9. Scheduled-check alerts carry `stage`. The idempotency key covers asset, contract version, stage and run.
10. The gate's callback shape and `blockOnFailure` behavior are unchanged.
11. Documentation problems are **warnings**, never findings: they ride in `ContractReport.warnings` and the alert, and never change `passed` or the alert status. `docs_current` is `true`, `false`, or `null` when the docs were not asked for or could not be read. IF the catalog fields can't be read or the table isn't synced, THEN THE System SHALL return one `docs_unavailable` warning and `docs_current: null`, never `true`. A catalog outage never fails the check. With `include_docs` false the catalog is not read.
12. Doc findings never change the gate: the pipeline gate calls with `include_docs=false`. The scheduled check calls with `include_docs=true`.

## 4. Acceptance Criteria

```gherkin
Feature: Check a table against its contract

  Scenario: Table matches its contract
    Given table "raw.orders" has a PRE_ELT contract in project P with columns order_id:string, amount:number
    And the warehouse has order_id varchar, amount decimal, extra_col int
    When check_table_contract runs for "raw.orders" at PRE_ELT in project P
    Then the report passes with 0 findings and lists the contract checked

  Scenario: Missing column
    Given the contract requires "store_code" and the warehouse table lacks it
    When the check runs
    Then one finding has kind "missing_column", column "store_code" and a non-empty suggested_fix

  Scenario: Type mismatch
    Given the contract says amount:number and the warehouse column is nvarchar
    When the check runs
    Then one finding has kind "type_mismatch", expected "number", actual "nvarchar"

  Scenario: A PRE_ELT rule fails
    Given an active PRE_ELT not-null rule on order_id and 3 null rows
    When the check runs at PRE_ELT
    Then one finding has kind "rule_failed"
    And POST_ELT rules on the table did not run

  Scenario: No contract linked
    Given table "raw.stores" has no HAS_CONTRACT link for PRE_ELT
    When the check runs
    Then one finding has kind "contract_not_found" and the report does not pass

  Scenario: Warehouse unreachable
    Given column introspection times out
    When the check runs
    Then one finding has kind "introspection_failed" and the report does not pass

  Scenario: Bind over MCP, preview then confirm
    Given a project editor calls bind_table_contract with confirm=false
    Then the result is status "preview" and no link is written
    When they call it again with confirm=true
    Then one HAS_CONTRACT link exists for (asset, project, stage)

  Scenario: Read-only user cannot bind
    Given a user with MCP_READ only
    When they call bind_table_contract with confirm=true
    Then the call is refused and no link is written

  Scenario: Scheduled check reports a violation once
    Given a scheduled quality check on "raw.orders" and a type mismatch
    When the run completes
    Then exactly one quality_asset_result alert is sent, carrying stage PRE_ELT and the finding

  Scenario: Scheduled check on an unlinked table
    Given a scheduled quality check on a table with no contract
    When the run completes
    Then a contract_not_bound event is logged and counted, and no contract alert is sent

  Scenario: Documentation matches the contract
    Given the contract has order_id:string, amount:number
    And the catalog documents order_id (varchar) and amount (decimal), both with descriptions
    When the check runs with include_docs=true
    Then the report passes with 0 findings

  Scenario: Docs drifted from the table
    Given the contract has order_id and amount, and amount has no catalog description
    And the catalog still documents legacy_code, which the warehouse table no longer has
    When the check runs with include_docs=true
    Then the report passes with 0 findings and docs_current false
    And one warning is "undocumented_column" for amount
    And one warning is "stale_doc_column" for legacy_code

  Scenario: Catalog unreadable
    Given the catalog fields read fails
    When the check runs with include_docs=true
    Then one warning has kind "docs_unavailable", docs_current is null, and the contract verdict is unchanged

  Scenario: The pipeline gate behaves as before
    Given a spec-applied pipeline whose inputs are linked at PRE_ELT
    When its "Validate upstream sources" step runs
    Then the callback body equals the captured reference report for the same data
```

### 4b. Example payloads (synthetic example: real shapes, opaque values)

**MCP `check_table_contract` input → output (type mismatch).** Shapes: `GateFinding.as_dict`
(`brightbot/quality/upstream_contracts.py:124`).

```json
{"table": "raw.orders", "stage": "PRE_ELT", "project_id": "prj-7f3a"}
```

```json
{
  "asset_id": "da-91c2", "fqn": "raw.orders", "stage": "PRE_ELT", "passed": false,
  "contracts_checked": [{"schema_id": "sch-44b0", "name": "orders_input", "pinned_version": 2, "current_version": 2}],
  "rules_ran": 1,
  "findings": [{
    "kind": "type_mismatch", "fqn": "raw.orders", "column": "amount",
    "expected": "number", "actual": "nvarchar",
    "suggested_fix": "Cast at the source or in staging, or update the contract type if the change is intended.",
    "fix_source": "default"
  }]
}
```

**Documentation stage: `include_docs=true` (docs drifted).** Input adds `"include_docs": true`. The
check only reads; nothing is stored.

```json
{
  "asset_id": "da-91c2", "fqn": "raw.orders", "stage": "POST_ELT", "passed": true, "docs_current": false,
  "contracts_checked": [{"schema_id": "sch-44b0", "name": "orders_output", "pinned_version": 2, "current_version": 2}],
  "rules_ran": 0,
  "findings": [],
  "warnings": [
    {"kind": "undocumented_column", "fqn": "raw.orders", "column": "amount", "expected": "a description", "actual": "",
     "suggested_fix": "Write a description for this column, or ask the governance agent to draft one.", "fix_source": "default"},
    {"kind": "stale_doc_column", "fqn": "raw.orders", "column": "legacy_code", "expected": "a column in the table", "actual": "documented only",
     "suggested_fix": "Remove the column from the catalog docs, or restore it in the table if it was dropped by mistake.", "fix_source": "default"}
  ]
}
```

**`bindTableContract`: stored before → after.**

```text
before: (DataAsset da-91c2) — no HAS_CONTRACT
after:  (DataAsset da-91c2)-[:HAS_CONTRACT {projectId:"prj-7f3a", stage:"PRE_ELT", versionNumber:2,
         boundBy:"usr-0c1d", boundAt:"2026-12-10T18:00:00Z"}]->(Schema sch-44b0)
         (DataAsset da-91c2)<-[:VALIDATES]-(…) untouched
```

**Error: read-only bind.** Input `{"table":"raw.orders","schema":"orders_input","stage":"PRE_ELT",
"project_id":"prj-7f3a","confirm":true}` → refused with the permission error from
`enforce_tool_permission`. Stored state is unchanged (no `HAS_CONTRACT` link).

## 5. Out of Scope

- The dq-agent and the ADF trigger (next slice).
- Freshness, completeness, owner and PII on the contract.
- Writing or fixing descriptions (the governance description agent does that).
- Power BI.
- A webapp UI.

## 6. Dependencies

- BH-1669: the Azure branch sync (gate code on `feat/deployment-profile`).
- BH-1670 before BH-1671; BH-1671 before BH-1672 and BH-1673.
- BH-1671 needs a captured real gate report from staging as its reference fixture.

## 7. Correctness Properties

### Property 1: A check never passes without evidence

*For any* table and stage, `passed` is true only if at least one contract was checked and no
read failed.

**Validates: §3 Invariants 5, 6; §4 "No contract linked", "Warehouse unreachable"**

### Property 2: One alert per table per run

*For any* caller run over N tables, at most N alerts are sent, each keyed by asset, contract
version, stage and run.

**Validates: §3 Invariants 3, 9; §4 "Scheduled check reports a violation once"**

### Property 3: Contracts stay in their workspace and project

*For any* bind or lookup, the asset, schema and project belong to the caller's workspace, and
binding needs project-update rights.

**Validates: §3 Invariant 7; §4 "Read-only user cannot bind"**

## 9. Observability Contract

- **Span:** `quality.contract_check`, with attributes `workspace.id`, `quality.stage`, `quality.asset_id`, `quality.contracts_checked`, `quality.finding_count` and `quality.caller` (`gate` | `mcp` | `agent` | `schedule`).
- **Attribute (documentation stage):** `quality.include_docs`.
- **Log events:** `contract_check.passed`, `contract_check.failed`, `contract_check.not_bound`, `contract_check.read_failed` and `contract_check.docs_drift`.
- **Metric:** a `contract_not_bound` count per scheduled run.

## 10. Test Coverage

- **brightbot unit tests (fake `UpstreamGatePort` with failure injection):** every §4 scenario except the e2e ones, plus the existing upstream-gate tests unchanged.
- **brightbot/evals:**
  - L0: MCP tool input and output shapes (both tools);
  - L1: the supervisor routes "is raw.orders OK against its contract?" to the tool or skill;
  - L2: Invariants 3, 5, 6, 8, 9, 11, 12 and the §9 log events.
- **platform-core:** jest cases for `bindTableContract` (idempotent, forbidden, cross-workspace refused) and for `tableContracts` filters.
- **Real behavior on bh-demo (Synapse):**
  1. Bind a Cedar & Crest source table over MCP.
  2. Check it: expect a pass.
  3. Force a mismatch: expect a `type_mismatch` with its fix.
  4. Confirm one alert from a scheduled run.
- **brighthive-e2e:** one feature test (bind → check → violation) and one surface test for both MCP tools.
