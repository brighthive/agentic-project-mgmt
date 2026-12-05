---
title: "Spec-Driven Pipelines — Upstream Quality Rules, Schema Contracts & Engineering Sync"
epic: "BH-1255"
ticket: "BH-1664"
author: "platform-team"
status: Partial
roadmap: "gate, rules, signal and callback proven locally on Snowflake (2026-12-04); not on deployed staging until brightbot#1290 ships; non-default warehouses open (brightbot#1291)"
last_reviewed: "2026-12-04"
created: "2026-12-03"
generates: "tickets"
tags:
  - projects
  - workflow-spec
  - data-quality
  - great-expectations
  - schema-contracts
  - dbt
  - brightbot
  - platform-core
related:
  specs:
    - THEME-spec-driven-pipelines.md
    - data-quality-rules.md
    - user-schema-contract-gates.md
---

# Spec-Driven Pipelines — Upstream Quality Rules, Schema Contracts & Engineering Sync

## Problem

Spec-Driven Pipelines (Project 2.0) author and execute `WorkflowSpec` graphs from markdown specs, while Great Expectations (`QualityRule` with `QualityRuleStage.PRE_ELT`), workspace `TargetSchema` (`INPUT`/`OUTPUT`) contracts, and `dbt_agent_react` exist as isolated subsystems. Today, upstream (`PRE_ELT`) quality rules and schema contracts cannot sit upstream of transforms without compiler connection warnings, `dq-agent` runs freeform LLM profiling instead of Great Expectations or schema conformance, `applyPipelineFromSpec` never registers `PRE_ELT` rules from source declarations, and `dbt_agent_react` has no tool to keep dbt `sources.yml` and model contracts synchronized with upstream GX rules via PR.

## Use Case / Goal

A data team declares source tables, key columns, upstream quality expectations, and `INPUT` schema contracts in a Project Spec (or via upstream quality agents on raw assets). When proposing and applying the pipeline:

1. An **Upstream Quality & Contract Gate** (`upstream_quality_gate`) sits directly downstream of `warehouse_source` / `ingest_source` and upstream of transforms (`identity_resolution`, `enrich`, `sql_transform`, `dbt_stage`, `dbt_build`).
2. At runtime, the gate deterministically evaluates `PRE_ELT` Great Expectations rules (`QualityRuleExecution` + `PipelineHealthSignal`) and `INPUT` `TargetSchema` column/type conformance in **audit-first mode** (`blockOnFailure: false` by default; a spec line `Block on failure: true` makes it a hard gate).
3. **Dual enforcement**: `PRE_ELT` Great Expectations rules guard raw/ingested source assets in the platform, while `dbt_agent_react` translates those exact `PRE_ELT` GX rules and `INPUT` schema contracts into dbt `_sources.yml` tests and staging `contract: { enforced: true }` YAML via a confirm-gated, non-self-merging GitHub PR.

## Current Situation

### How It Works Today

- **Staged Great Expectations rules**: `brightbot/agents/governance_agent/tools/quality_tools.py` (`run_library_quality_check_direct(..., stage="PRE_ELT")`) evaluates GX rules via batch SQL + ephemeral GX fallback, writes `QualityRuleExecution` nodes, and calls `publish_quality_signal`.
- **Lineage gates & conformance**: `brightbot/agents/dbt_agent/tools/workflow_spec_tools.py` (`register_spec_quality_rule`) creates `QualityRule`s and binds `GOVERNED_BY` edges; `brighthive-platform-core/src/graphql/models/spec-section.ts` checks `PRE_ELT` rule counts for `Source systems` and `Key columns` conformance.
- **Schema contracts**: `Query.schemas` exposes workspace `TargetSchema` (`INPUT` / `OUTPUT` JSON Schema strings), and `read_project_schema_file` reads uploaded `.xsd`/`.xml` contracts.
- **Workflow runtime**: `PIPELINE_NODE_CATALOG` (`pipeline-node-catalog.ts`) defines `quality_test` (`defaultAgentGraphId: "dq-agent"`), which invokes `POST /workflow/run` in `brightbot/agents/workflow_agent/`.

### Hard Limitations

- `validatePipelineNodeConnections` (`pipeline-node-validation.ts`) treats each node's `allowedConnections` as expected *upstream* node types, yet `identity_resolution`, `enrich`, `sql_transform`, `dbt_stage`, and `dbt_build` omit `warehouse_source`, `ingest_source`, and quality-gate node types from `allowedConnections`.
- `dq-agent` (`brightbot/agents/workflow_agent/prompts.py`) only runs LLM-generated profiling SQL and never executes `PRE_ELT` `QualityRule`s or `TargetSchema` validation.
- `applyPipelineFromSpec` (`apply-pipeline-from-spec.ts`) persists `WorkflowStepNode`s only and never registers `PRE_ELT` quality rules for declared source key columns or upstream checks.
- `dbt_agent_react` (`dbt_agent_react.py`) has no confirm-gated tool to compile `PRE_ELT` GX rules + `INPUT` `TargetSchema` contracts into dbt `sources.yml` and enforced staging model contracts.

### Gaps

1. No `upstream_quality_gate` catalog node or valid upstream→gate→transform `allowedConnections` wiring in `brighthive-platform-core`.
2. No deterministic `TargetSchema` (`INPUT`) conformance validator + GX/dbt contract compiler in `brightbot`.
3. No runtime workflow tool in `brightbot/agents/workflow_agent/` executing `PRE_ELT` GX checks + `INPUT` schema validation with audit-first (`blockOnFailure: false` default) semantics.
4. `spec_author_agent` cannot inspect upstream `PRE_ELT` GX rules and workspace `INPUT`/`OUTPUT` `TargetSchema`s while co-authoring specs.
5. The gate connects to the workspace's default warehouse only. An input that lives on another warehouse of the same workspace is reported as `wrong_warehouse` and not checked, until the gate learns which warehouse each asset belongs to and passes it through to the rule run and the column read.
6. `dbt_agent_react` cannot draft dbt source tests and an enforced staging contract from upstream contracts (the agent then proposes the files through its existing GitHub tools).

## Proposals / Solutions

### Recommended Approach

1. **Platform Core (`brighthive-platform-core`)**:
   - Add `upstream_quality_gate` (`category: "TEST"`, `mappedRuntime: AGENT`, `defaultAgentGraphId: "upstream-quality-gate"`, `minInputBindings: 1`) to `PIPELINE_NODE_CATALOG` and align `allowedConnections` across source, gate, and transform nodes so `source → upstream_quality_gate → transform/dbt_stage` compiles with zero warnings.
   - Extend `parseProjectSpec` (`upstreamQualityChecks`, `inputSchemas`), `buildPipelineFromParsedSpec` (insert `upstream_quality_gate` between sources and transforms when upstream checks, `inputSchemas`, or `keyColumns` are declared), and `applyPipelineFromSpec` (enrich `upstream_quality_gate` `runtimeConfig.agentPayload` with `{ stage: "PRE_ELT", blockOnFailure, inputSchemas, checks: [{ check, fix }], sourceKeyColumns }` and, only when the pipeline has a gate step, idempotently ensure `PRE_ELT` GX `QualityRuleNode`s for declared source key columns). With the flag off the spec is parsed exactly as before the gate existed.
2. **Upstream Contract Engine (`brightbot/quality/upstream_contracts.py`)**:
   - Pure domain types (`FindingKind`, `GateFinding`, `UpstreamCheck`, `SchemaConformance`, `PreEltRule`) and a deterministic column/type checker (`check_columns_against_contract`) that turns each violation into a finding with a `suggested_fix`.
   - A dbt compiler (`compile_dbt_upstream_yaml`): source tests from the table's active `PRE_ELT` rules plus an enforced staging contract, one file pair per table. Platform Core reads (`upstream_platform.py`) are shared by the gate, the dbt tool and the spec author.
3. **Workflow Runtime Gate (`brightbot/agents/workflow_agent/`)**:
   - `run_workflow_agent` runs `"upstream-quality-gate"` deterministically (no LLM loop) through an injectable `UpstreamGatePort`; `WarehouseUpstreamGate` is the production adapter. Each input FQN is checked once even when Platform Core binds the source under two names.
   - Evaluates `PRE_ELT` GX rules via `run_library_quality_check_direct(..., stage="PRE_ELT", publish_signal=True)` + `INPUT` `TargetSchema` conformance. Defaults to **audit-first** (`blockOnFailure: false` → records execution + emits health signal + completes `SUCCESS` with structured diagnostics; `blockOnFailure: true` → completes `FAILED` on violation).
4. **Spec Authoring & Engineering Subagent (`spec_author_agent`, `pipeline_author.py`, `dbt_agent_react`)**:
   - Add `read_upstream_quality_tool` to `spec_author_agent` (with the `## Upstream quality` syntax in its prompt) and teach `pipeline_author.py` when to emit `upstream_quality_gate`.
   - Add `draft_upstream_dbt_checks` to `dbt_agent_react`: read-only, returns the dbt files (`status="draft"`). The agent opens the pull request through its existing GitHub tools and never merges.

### Alternatives Considered

| Approach | Pros | Cons | Why Not |
|---|---|---|---|
| Hard-block every pipeline run on any `PRE_ELT` warning | Strictest gate | Breaks existing pipelines during onboarding before baselines stabilize | Audit-first (`blockOnFailure: false` default, opt-in `true`) preserves velocity while recording executions and firing signals |
| Enforce upstream contracts only in dbt (`dbt_test_gate`) | Single engine | Non-dbt SQL pipelines and raw pre-load ingestion checks get zero coverage | Dual enforcement covers raw sources (`PRE_ELT` GX) and dbt layers (`_sources.yml` + model contracts) from one spec |
| LLM-judged schema conformance in `dq-agent` | No parser code | Non-deterministic, token-heavy, cannot generate deterministic dbt contracts | Schema and GX conformance must be deterministic |

## Fix and Improve Once Live

A gate that only says "failed" leaves the data team guessing. Every violation the gate reports is a **finding** that says what broke and how to fix it.

**1. The author writes the fix next to the check.** In the Project Spec, an upstream quality bullet may carry its own guidance:

```markdown
## Upstream quality
- student_id is never null — fix: backfill missing ids from the SIS export before load
- email format checked pre-ELT
```

The form is `- <check> — fix: <guidance>` (a plain ` - fix:` works too). Two optional lines sit in the same section: `Input schema: <name>` names an INPUT TargetSchema (bullets under an `## Input schema` heading work too), and `Block on failure: true` makes the gate blocking. Anything else is audit-first. Platform-core stores every check on the gate step as `agentPayload.checks: [{ check, fix }]`, with `fix: null` when the author gave none.

**2. The gate reports typed findings.** Each finding in the step result (`aiExplanation`) has this shape. Rule failures also emit the existing `PipelineHealthSignal` from the rule run; INPUT-contract findings appear in `aiExplanation` only. When the findings do not fit, the list is cut and `truncated: true` is set; the JSON always parses.

```json
{ "kind": "rule_failed", "fqn": "sis.raw_students", "column": null,
  "expected": "all PRE_ELT rules pass", "actual": "2 rule(s) failed",
  "suggested_fix": "backfill missing ids from the SIS export before load",
  "fix_source": "spec" }
```

When the spec gives no guidance for a finding, the gate uses the default for its kind (`fix_source: "default"`):

| `kind` | Default suggested fix |
|---|---|
| `missing_column` | Add the column at the source, or remove it from the INPUT contract if it is no longer delivered |
| `type_mismatch` | Cast at the source or in staging, or update the contract type if the change is intended |
| `rule_failed` | Fix the offending rows at the source; if the rule is wrong, edit or pause it |
| `rule_error` | The rule could not run; check warehouse access and the rule's column |
| `asset_not_found` | Bind the step input to a cataloged table, or scan the warehouse so the table is cataloged |
| `contract_not_found` | Create the INPUT schema in the workspace, or remove its name from the spec |
| `introspection_failed` | The table's columns could not be read; check the warehouse connection and table name |
| `wrong_warehouse` | The gate checks the workspace's default warehouse only; this table lives on another one, so it was not checked |

**3. Improve over time.** Audit-first runs build a record (`QualityRuleExecution`) without blocking anyone. Once a check passes consistently, add `Block on failure: true` to the spec to make it a hard gate (the spec is the source of truth; re-applying it keeps the setting). A check that keeps failing for a known reason gets its spec guidance updated, its rule edited or paused, or its contract changed. Then `draft_upstream_dbt_checks` carries the result into dbt.

## Invariants (DbC)

1. **INV-UQC-1 (Audit-First Gate Default)**: WHEN `upstream_quality_gate` executes without `blockOnFailure: true`, THE System SHALL persist `QualityRuleExecution` records and emit `PipelineHealthSignal`s on failure while completing the step with `SUCCESS` so downstream steps are not blocked unless configured.
2. **INV-UQC-2 (Opt-In Strict Gate)**: WHEN the spec says `Block on failure: true` (stored as `blockOnFailure: true` in `runtimeConfig.agentPayload`) and any `PRE_ELT` rule or `INPUT` schema contract fails, THE System SHALL complete the step with `FAILED` and halt downstream steps.
3. **INV-UQC-3 (Deterministic Contract Validation)**: `INPUT` `TargetSchema` validation and GX→dbt YAML compilation SHALL be pure, deterministic, and free of LLM calls.
4. **INV-UQC-4 (Read-Only, Non-Self-Merging dbt Draft)**: `draft_upstream_dbt_checks` SHALL return `status="draft"` and write nothing; the pull request that proposes its files SHALL be opened through the agent's GitHub tools and SHALL never be merged by the agent (GC-17).
5. **INV-UQC-5 (Workspace Tenancy)**: Every lookup of assets, `QualityRule`s, and `TargetSchema`s SHALL scope strictly to the caller/trigger `workspaceId`.
6. **INV-UQC-6 (Flag-Gated Rollout)**: WHILE `FEATURE_UPSTREAM_QUALITY_GATE` is not `true` in platform-core, THE System SHALL mark `upstream_quality_gate` unsupported in the workspace catalog, SHALL NOT insert the gate on propose, SHALL NOT register `PRE_ELT` rules on apply, and SHALL parse the spec exactly as before the gate existed (one quality section, no upstream split, no input schemas).
7. **INV-UQC-7 (Gate Always Reports)**: WHEN the gate evaluation raises, THE System SHALL still send a `FAILED` step callback so the step never stays `RUNNING`.
8. **INV-UQC-8 (Exact Asset Resolution)**: Input FQNs SHALL resolve to a `DataAsset` by schema-qualified name at a dot boundary, or by a bare table name that no schema contradicts and only one asset carries (never substring), and warehouse introspection SHALL only run on FQN parts that are plain SQL identifiers.
9. **INV-UQC-9 (Asset-Scoped dbt Sync)**: `draft_upstream_dbt_checks` SHALL compile only the active `PRE_ELT` rules bound to the drafted table's asset (schema must agree), and SHALL return an error (never an invented contract) when the named `INPUT` schema does not exist.
10. **INV-UQC-10 (Every Finding Says How To Fix It)**: Every gate violation SHALL be reported as a typed finding with a non-empty `suggested_fix`; spec-authored guidance (`fix_source: "spec"`) SHALL take precedence over the per-kind default.

## Acceptance Criteria (Gherkin)

```gherkin
Feature: Upstream quality contracts and dual GX + dbt enforcement on Spec-Driven Pipelines

  Scenario: Spec with upstream quality / key columns proposes an upstream quality gate before transforms
    Given a project spec declaring Source systems with Key Columns and Upstream quality checks
    When proposePipelineFromSpec builds the pipeline graph
    Then an upstream_quality_gate step is placed after warehouse_source and before transform steps
    And compileWorkflow reports zero connection warnings for source -> upstream_quality_gate -> transform

  Scenario: Audit-first runtime gate records GX execution and signal without blocking by default
    Given an applied upstream_quality_gate step with default blockOnFailure=false
    And a failing PRE_ELT Great Expectations rule or INPUT TargetSchema mismatch on the source asset
    When the workflow step runs
    Then QualityRuleExecution and PipelineHealthSignal are recorded with the violation details
    And the step completes with status SUCCESS unless blockOnFailure=true is set

  Scenario: Engineering subagent drafts dbt source tests and an enforced contract
    Given active PRE_ELT Great Expectations rules and an INPUT TargetSchema on a project source asset
    When draft_upstream_dbt_checks is called for that table
    Then it returns status="draft" with that table's _sources and _contracts YAML and writes nothing
    And the agent proposes the files through its GitHub tools as a pull request it never merges

  Scenario: Gate is inert while the rollout flag is off
    Given FEATURE_UPSTREAM_QUALITY_GATE is unset
    And a project spec declaring Source systems with Key Columns
    When the pipeline is proposed and applied
    Then no upstream_quality_gate step exists and no PRE_ELT QualityRule is created
    And upstream quality bullets remain in the downstream quality checks

  Scenario: Input on a non-default warehouse is reported, not checked against the wrong one
    Given a workspace whose default warehouse is Snowflake
    And an input table cataloged on its Redshift warehouse
    When the upstream_quality_gate step runs
    Then the step reports one wrong_warehouse finding for that input
    And no PRE_ELT rules or column reads run for it

  Scenario: Gate evaluation error still completes the step
    Given an applied upstream_quality_gate step
    When the warehouse or GraphQL lookup raises during evaluation
    Then the step callback is sent with status FAILED and the error message
```

## Areas Involved

| Area | Repo | Impact |
|---|---|---|
| Spec & Architecture | `agentic-project-mgmt` | Canonical spec (`docs/specs/spec-pipeline-upstream-quality-contracts.md`) |
| Workflow Catalog, Parser & Apply | `brighthive-platform-core` | `upstream_quality_gate` node, upstream `allowedConnections`, spec parser + builder + idempotent `PRE_ELT` rule registration on apply |
| Quality Contracts, Workflow Agent & dbt Agent | `brightbot` | `brightbot/quality/upstream_contracts.py`, `upstream-quality-gate` workflow agent tool, `spec_author_agent` contract reader, `dbt_agent_react` read-only dbt draft tool (`draft_upstream_dbt_checks`) |

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `SPEC-STAGED-QUALITY-LINEAGE` (`QualityRuleStage.PRE_ELT`) | Blocking | Shipped |
| BH-774 (`fetch_workspace_schemas` JSON Schema access) | Blocking | Shipped |
| GC-17 (no self-merge in agent PR flows) | Invariant | Enforced |
