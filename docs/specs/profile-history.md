---
title: "Compare a table's profiles over time"
epic: "BH-1639"
author: "drchinca"
status: "Review"
created: "2026-12-13"
generates: "tickets"
tags: [quality, profiling, nusa, r1, mcp, skills]
related:
  features: []
  pocs: []
  bedrock: []
---

# Compare a table's profiles over time

Ticket: BH-1675. Requirement: Nestlé USA (NUSA) R1, "profile any table and compare profiles over
time" (`clients/trials/nestle/nusa/REQUIREMENTS_STATUS.md`).

## 1. Context

Every profiler run already stores its profile: one `AgentCapabilityExecutionNode` per run with
`capabilityType: "profiling"` and `result` = `profileSummary` + `dataAssetProfileV2`
(`brightbot/agents/governance_agent/sub_agents/profiler_task.py:145`). Reads only ever fetch the
newest one (`get_profiling_capabilities_for_asset`, `limit: 1`). So the history exists, but no one
can ask "what changed in this table since the last profile?".

This spec adds that question, MCP first: one read-only MCP tool, `compare_profiles`, with a chat
tool and a skill that call the same function. It stores nothing new.

```mermaid
flowchart LR
  M[MCP: compare_profiles] --> C
  A[Agents: skill + chat tool] --> C
  C[compare_stored_profiles] --> H[(ProfileHistoryPort:<br/>catalog lookup + stored profiles)]
  C --> P[compare_profiles<br/>pure]
```

Anomaly detection over a trailing window (`longitudinal_detect`, R2) is a different question
("is this run abnormal?") and stays as it is.

## 2. Interface Contract

**Port first.** `ProfileHistoryPort` (brightbot, `brightbot/quality/profile_history.py`):

```python
class ProfileHistoryPort(Protocol):
    def find_table(self, *, workspace_id: str, table: str) -> CatalogAsset | None: ...
    def recent_profiles(self, *, workspace_id: str, asset_id: str, limit: int) -> list[StoredProfile] | None:
        """Newest first. None = the read failed. The asset must belong to workspace_id."""
```

First adapter: `OGMProfileHistory` — catalog via `get_data_assets_by_workspace_ogm`, profiles via
`agentCapabilityExecutionNodes(where: {capabilityType: "profiling", dataAsset: {id, workspaces_SOME: {id: workspace}}}, options: {sort: [{executedAt: DESC}], limit})`.
The workspace filter is required: OGM has no membership check. Test adapter: a fake with failure
injection.

```python
@dataclass(frozen=True, slots=True)
class StoredProfile:
    execution_id: str
    executed_at: str              # ISO-8601
    overview: ProfileOverview      # brightbot/models/data_profile_contracts.py:71
    columns: tuple[ColumnProfileV2, ...]   # data_profile_contracts.py:178

def compare_profiles(*, newer: StoredProfile, older: StoredProfile) -> ProfileComparison: ...
def compare_stored_profiles(*, workspace_id: str, table: str, runs_back: int,
                            history: ProfileHistoryPort) -> ProfileComparisonResult: ...
```

`ProfileComparison` holds: `newer_at`, `older_at`; table deltas for `row_count`, `column_count`,
`overall_missing_pct`, `duplicate_row_pct` (each `before`, `after`, `change`); `columns_added`,
`columns_removed`; and one `ColumnChange` per column in both profiles whose values differ:
`physical_type`, `null_pct`, `distinct_pct` and, when numeric, `observed_min`, `observed_max`,
`mean` (each `before`/`after`), plus `notable: bool`.

**Notable** (advisory, never a failure): a column added or removed, a physical type change, a
`null_pct` move of 5 points or more, a `distinct_pct` move of 10 points or more, or a row-count
change of 20% or more from a non-zero count. The thresholds are named constants. Table-level
missing % and duplicate % moves are reported but not flagged. The profiler stores 0 when it
could not measure a value, so a move away from a stored 0 row count is shown, never flagged.

**Reading the history:** up to `runs_back + 1 + 5` runs are read, re-ordered by run time
(newest first; a run with no run time is never taken as the newest), and runs that can't be
parsed are skipped; `skipped_runs` lists the ones passed over inside the compared window, and `profiles_found` counts readable runs. Column names are compared exactly as stored.
Each OGM read has a 30 s timeout, and a catalog read that returns any GraphQL error is
unreadable, never a partial list.

**MCP tool** `compare_profiles` (permission `MCP_READ`):

| Input | Output |
|---|---|
| `table` (SCHEMA.TABLE), `runs_back: int = 1` (1–20: compare the newest profile with the one `runs_back` runs earlier) | `CompareProfilesReply` |

```text
status: ok | not_found | error | pending
error:  table_not_found | not_enough_profiles | history_unreadable | profile_unreadable | bad_request | no_workspace
detail: plain English, always says what to do next
comparison: ProfileComparison | null
```

The chat tool `compare_profiles` calls the same `compare_stored_profiles`. The skill
`brightbot/skills/system/profile-history/SKILL.md` has `affinity: [supervisor]` (the supervisor holds the chat tool).

## 3. Invariants

1. Every caller goes through `compare_stored_profiles`; no caller compares profiles itself.
2. Read-only: the tool never runs the profiler and never writes.
3. A profile is read only if its asset belongs to the caller's workspace.
4. IF fewer than `runs_back + 1` profiles exist, THEN THE System SHALL return `not_found` / `not_enough_profiles`, with how many exist and the action to run the profiler, never an empty comparison.
5. IF the history read fails, THEN THE System SHALL return `error` / `history_unreadable` with an action, never `ok`.
6. IF a stored run can't be parsed, THEN THE System SHALL skip it and list it in `skipped_runs`; IF that leaves fewer than `runs_back + 1` readable runs, THEN THE System SHALL return `error` / `profile_unreadable` naming the run and the action (re-profile), never crash.
7. A stored profile missing optional fields (no numeric profile, no duplicate stats) still compares: those deltas are left out, the rest is reported.
8. `notable` is advisory. It never changes `status`.

## 4. Acceptance Criteria

```gherkin
Feature: Compare a table's profiles over time

  Scenario: Two profiles, one column drifted
    Given raw.orders has two stored profiles
    And amount's null_pct went from 0.5 to 12.0
    When compare_profiles runs for "raw.orders"
    Then status is "ok"
    And the amount column change is notable with null_pct before 0.5 and after 12.0

  Scenario: Columns added and removed
    Given the newer profile has "channel" and lacks "legacy_code"
    When compare_profiles runs
    Then columns_added is ["channel"] and columns_removed is ["legacy_code"]

  Scenario: Only one profile on record
    Given raw.orders has one stored profile
    When compare_profiles runs
    Then status is "not_found", error "not_enough_profiles", and detail says to run the profiler again

  Scenario: Unknown table
    When compare_profiles runs for "raw.nope"
    Then status is "not_found", error "table_not_found"

  Scenario: Another workspace's asset
    Given raw.orders belongs to a different workspace
    When compare_profiles runs
    Then status is "not_found", error "table_not_found", and no profile is read

  Scenario: History unreadable
    Given the profile history read fails
    When compare_profiles runs
    Then status is "error", error "history_unreadable", with an action in detail

  Scenario: Too few readable profiles
    Given raw.orders has one readable profile and one with no dataAssetProfileV2
    When compare_profiles runs
    Then status is "error", error "profile_unreadable", naming that run

  Scenario: An unreadable run between two readable ones
    Given three stored runs and the middle one is not JSON
    When compare_profiles runs
    Then status is "ok", the newest and oldest are compared, and skipped_runs lists the middle run

  Scenario: Compare further back
    Given four stored profiles
    When compare_profiles runs with runs_back 3
    Then the comparison is between the newest and the oldest
```

### 4b. Example payloads (synthetic example: real shapes, opaque values)

Stored node (`profiler_task.py:145`, `data_profile_contracts.py`), trimmed:

```json
{"id": "ace-7d10", "capabilityType": "profiling", "executedAt": "2026-12-12T06:00:00Z",
 "result": "{\"status\":\"completed\",\"dataAssetProfileV2\":{\"overview\":{\"row_count\":120000,\"column_count\":3,\"overall_missing_pct\":4.1,\"duplicate_row_count\":0,\"duplicate_row_pct\":0.0},\"columns\":[{\"name\":\"amount\",\"physical_type\":\"DECIMAL\",\"semantic_type\":\"currency\",\"null_count\":14400,\"null_pct\":12.0,\"distinct_count\":9000,\"distinct_pct\":7.5,\"cardinality_class\":\"high\",\"numeric_profile\":{\"observed_min\":0.0,\"observed_max\":980.0,\"mean\":41.2}}]}}"}
```

MCP input `{"table": "raw.orders"}` → output (nothing is stored):

```json
{"status": "ok", "comparison": {
  "fqn": "raw.orders", "newer_at": "2026-12-12T06:00:00Z", "older_at": "2026-12-05T06:00:00Z",
  "table": {"row_count": {"before": 118500, "after": 120000, "change": 1500}},
  "columns_added": ["channel"], "columns_removed": ["legacy_code"],
  "column_changes": [{"column": "amount", "notable": true,
    "null_pct": {"before": 0.5, "after": 12.0}, "mean": {"before": 40.9, "after": 41.2}}],
  "notable_count": 3, "skipped_runs": []
}}
```

Error, one profile: `{"status": "not_found", "error": "not_enough_profiles", "detail": "raw.orders has 1 stored profile; run the profiler on it again, then compare.", "comparison": null}`.
Nothing is written in any scenario.

## 5. Out of Scope

- Scheduling profiles (existing schedules already run the profiler).
- Alerting on profile changes (R2's anomaly detection does that).
- A webapp view.

## 6. Dependencies

None new. Uses stored `AgentCapabilityExecutionNode` profiles and the OGM catalog read.

## 7. Correctness Properties

### Property 1: No answer without two real profiles

*For any* table, `status` is `ok` only if two stored profiles were read and parsed.

**Validates: §3 Invariants 4, 5, 6; §4 "Only one profile", "History unreadable", "Malformed"**

### Property 2: Workspace isolation

*For any* call, every profile read belongs to an asset in the caller's workspace.

**Validates: §3 Invariant 3; §4 "Another workspace's asset"**

## 9. Observability Contract

- **Span:** `quality.profile_compare`, attributes `workspace.id`, `quality.asset_id`, `quality.runs_back`, `quality.notable_count`, `quality.caller` (`mcp` | `agent`).
- **Log events:** `profile_compare.ok`, `profile_compare.table_not_found`, `profile_compare.not_enough_profiles`, `profile_compare.read_failed`, `profile_compare.profile_unreadable`.

## 10. Test Coverage

- **brightbot unit tests (fake port with failure injection):** every §4 scenario, plus Invariant 7 (a profile without numeric stats).
- **brightbot/evals:** L0 surface cases for "what changed in raw.orders since the last profile".
- **MCP:** the tool over the wire (status, error codes, no workspace argument).
- **Real behavior:** run against staging OneTen, where profiles are already stored, once the OGM credentials are approved.
- **brighthive-e2e:** one surface test for `compare_profiles` (skips when the tool is absent).
