---
title: "Spec-Driven Pipelines — Upstream Quality Rules, Schema Contracts & Engineering Sync"
epic: "BH-1255"
ticket: "BH-1664"
author: "platform-team"
status: "Approved"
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
2. At runtime, the gate deterministically evaluates `PRE_ELT` Great Expectations rules (`QualityRuleExecution` + `PipelineHealthSignal`) and `INPUT` `TargetSchema` column/type conformance in **audit-first mode** (`blockOnFailure: false` by default; configurable per step via `blockOnFailure: true`).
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
5. `dbt_agent_react` lacks `sync_upstream_quality_to_dbt_tool` to preview and open confirm-gated PRs syncing upstream contracts into dbt.

## Proposals / Solutions

### Recommended Approach

1. **Platform Core (`brighthive-platform-core`)**:
   - Add `upstream_quality_gate` (`category: "TEST"`, `mappedRuntime: AGENT`, `defaultAgentGraphId: "upstream-quality-gate"`, `minInputBindings: 1`) to `PIPELINE_NODE_CATALOG` and align `allowedConnections` across source, gate, and transform nodes so `source → upstream_quality_gate → transform/dbt_stage` compiles with zero warnings.
   - Extend `parseProjectSpec` (`upstreamQualityChecks`, `inputSchemas`), `buildPipelineFromParsedSpec` (insert `upstream_quality_gate` between sources and transforms when upstream checks, `inputSchemas`, or `keyColumns` are declared), and `applyPipelineFromSpec` (enrich `upstream_quality_gate` `runtimeConfig.agentPayload` with `{ stage: "PRE_ELT", blockOnFailure: false, inputSchemas, keyColumns }` and idempotently ensure `PRE_ELT` GX `QualityRuleNode`s for declared source `keyColumns`).
2. **Upstream Contract Engine (`brightbot/quality/upstream_contracts.py`)**:
   - Port + pure domain models (`UpstreamQualityPort`, `FakeUpstreamQualityAdapter`, `UpstreamSchemaContract`, `SchemaConformanceVerdict`, `DbtUpstreamContractArtifact`).
   - Deterministic dialect-aware column/type validator (`validate_columns_against_contract`), GX expectation synthesizer (`derive_gx_expectations_from_contract`), and dbt `_sources.yml` + `contract: { enforced: true }` compiler (`compile_dbt_upstream_contract_yaml`).
3. **Workflow Runtime Gate (`brightbot/agents/workflow_agent/`)**:
   - Register `"upstream-quality-gate"` in `AGENT_REGISTRY` and expose `evaluate_upstream_quality_contracts` in `create_workflow_tools()` (also available to `"dq-agent"`).
   - Evaluates `PRE_ELT` GX rules via `run_library_quality_check_direct(..., stage="PRE_ELT", publish_signal=True)` + `INPUT` `TargetSchema` conformance. Defaults to **audit-first** (`blockOnFailure: false` → records execution + emits health signal + completes `SUCCESS` with structured diagnostics; `blockOnFailure: true` → completes `FAILED` on violation).
4. **Spec Authoring & Engineering Subagent (`spec_author_agent`, `pipeline_author.py`, `dbt_agent_react`)**:
   - Add `read_upstream_quality_contracts_tool` to `spec_author_agent` and teach `pipeline_author.py` when to emit `upstream_quality_gate`.
   - Add confirm-gated `sync_upstream_quality_to_dbt_tool` + `register_spec_quality_rule` / `set_quality_rule_status` to `dbt_agent_react` (`confirm=False` previews generated dbt `_sources.yml` + `_contracts.yml`; `confirm=True` commits to a feature branch and opens a PR without `github_merge_pull_request`).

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

The form is `- <check> — fix: <guidance>` (a plain ` - fix:` works too). Platform-core stores every check on the gate step as `agentPayload.checks: [{ check, fix }]`, with `fix: null` when the author gave none.

**2. The gate reports typed findings.** Each finding in the step result (`aiExplanation`) and the `PipelineHealthSignal` has this shape:

```json
{ "kind": "rule_failed", "fqn": "sis.raw_students", "column": "student_id",
  "expected": "not null", "actual": "2 rule(s) failed",
  "suggested_fix": "backfill missing ids from the SIS export before load",
  "fix_source": "spec" }
```

When the spec gives no guidance for a finding, the gate uses the default for its kind (`fix_source: "default"`):

| `kind` | Default suggested fix |
|---|---|
| `missing_column` | Add the column at the source, or remove it from the INPUT contract if it is no longer delivered |
| `type_mismatch` | Cast at the source or in staging, or update the contract type if the change is intended |
| `rule_failed` | Fix the offending rows at the source; if the rule is wrong, edit or pause it (`set_quality_rule_status`) |
| `rule_error` | The rule could not run; check warehouse access and the rule's column name |
| `asset_not_found` | Bind the step input to a cataloged table, or scan the warehouse so the table is cataloged |
| `contract_not_found` | Create the INPUT schema in the workspace, or remove its name from the spec |
| `introspection_failed` | The table's columns could not be read; check the warehouse connection and table name |

**3. Improve over time.** Audit-first runs build a record (`QualityRuleExecution`) without blocking anyone. Once a check passes consistently, set `blockOnFailure: true` on the step to make it a hard gate. A check that keeps failing for a known reason gets its spec guidance updated, its rule edited or paused, or its contract changed. Then `sync_upstream_quality_to_dbt_tool` carries the result into dbt.

## Invariants (DbC)

1. **INV-UQC-1 (Audit-First Gate Default)**: WHEN `upstream_quality_gate` executes without `blockOnFailure: true`, THE System SHALL persist `QualityRuleExecution` records and emit `PipelineHealthSignal`s on failure while completing the step with `SUCCESS` so downstream steps are not blocked unless configured.
2. **INV-UQC-2 (Opt-In Strict Gate)**: WHEN `upstream_quality_gate` has `blockOnFailure: true` in `runtimeConfig.agentPayload` and any `PRE_ELT` rule or `INPUT` schema contract fails, THE System SHALL complete the step with `FAILED` and halt downstream steps.
3. **INV-UQC-3 (Deterministic Contract Validation)**: `INPUT` `TargetSchema` validation and GX→dbt YAML compilation SHALL be pure, deterministic, and free of LLM calls.
4. **INV-UQC-4 (Confirm-Gated, Non-Self-Merging dbt Sync)**: `sync_upstream_quality_to_dbt_tool` SHALL return `status="preview"` with zero mutations when `confirm=False`, and when `confirm=True` SHALL open a GitHub PR without ever invoking `github_merge_pull_request` (GC-17).
5. **INV-UQC-5 (Workspace Tenancy)**: Every lookup of assets, `QualityRule`s, and `TargetSchema`s SHALL scope strictly to the caller/trigger `workspaceId`.
6. **INV-UQC-6 (Flag-Gated Rollout)**: WHILE `FEATURE_UPSTREAM_QUALITY_GATE` is not `true` in platform-core, THE System SHALL mark `upstream_quality_gate` unsupported in the workspace catalog, SHALL NOT insert the gate on propose, SHALL NOT register `PRE_ELT` rules on apply, and SHALL keep upstream quality bullets in the downstream `qualityChecks` list (pre-change behavior).
7. **INV-UQC-7 (Gate Always Reports)**: WHEN the gate evaluation raises, THE System SHALL still send a `FAILED` step callback so the step never stays `RUNNING`.
8. **INV-UQC-8 (Exact Asset Resolution)**: Input FQNs SHALL resolve to a `DataAsset` by exact table-name match only (never substring), and warehouse introspection SHALL only run on FQN parts that are plain SQL identifiers.
9. **INV-UQC-9 (Asset-Scoped dbt Sync)**: `sync_upstream_quality_to_dbt_tool` SHALL compile only the `PRE_ELT` rules bound to the synced table's asset, and SHALL return an error (never an invented contract) when the named `INPUT` schema does not exist.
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

  Scenario: Engineering subagent previews and opens a PR syncing PRE_ELT GX + INPUT schema to dbt
    Given PRE_ELT Great Expectations rules and an INPUT TargetSchema on a project source asset
    When sync_upstream_quality_to_dbt_tool is called with confirm=False
    Then it returns status="preview" with deterministic _sources.yml and enforced contract YAML and writes nothing
    When sync_upstream_quality_to_dbt_tool is called with confirm=True
    Then it commits the YAML files on a new branch and opens a pull request without merging it

  Scenario: Gate is inert while the rollout flag is off
    Given FEATURE_UPSTREAM_QUALITY_GATE is unset
    And a project spec declaring Source systems with Key Columns
    When the pipeline is proposed and applied
    Then no upstream_quality_gate step exists and no PRE_ELT QualityRule is created
    And upstream quality bullets remain in the downstream quality checks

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
| Quality Contracts, Workflow Agent & dbt Agent | `brightbot` | `brightbot/quality/upstream_contracts.py`, `upstream-quality-gate` workflow agent tool, `spec_author_agent` contract reader, `dbt_agent_react` confirm-gated dbt contract PR sync |

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `SPEC-STAGED-QUALITY-LINEAGE` (`QualityRuleStage.PRE_ELT`) | Blocking | Shipped |
| BH-774 (`fetch_workspace_schemas` JSON Schema access) | Blocking | Shipped |
| GC-17 (no self-merge in agent PR flows) | Invariant | Enforced |
