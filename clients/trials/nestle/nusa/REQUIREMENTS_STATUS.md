---
name: "Nestlé USA (NUSA) requirements and status"
slug: "nestle"
stage: "trial"
champion: ""
champion_email: ""
trial_start: ""
trial_end: ""
decision_date: ""
jira_epic: "BH-1639"
notion_page: ""
workspace_id: ""
aws_account: ""
status: "active"
tags: [nestle, nusa, azure, requirements, ai-review]
---

# Nestlé USA (NUSA) requirements and status

> What Nestlé USA (NUSA) needs from Brighthive, written as 12 requirements, and where
> each one stands on 10 Dec 2026. Source of the requirements: NUSA's AI-review ticket
> ("BrightHive AI"). This replaces the status columns of the 3 Dec requirements audit.

**Bottom line:** 7 of 12 requirements are met as capabilities today and 5 are partly met.
None is a blank. What's left falls into three groups:

- running the agents inside Nestlé's tenant;
- integrations with the rest of NUSA's stack (Databricks, Unity Catalog, Spark, Power BI);
- one data-contract object that every stage checks.

## Contents

1. [How to read this](#how-to-read-this)
2. [What NUSA asked for](#what-nusa-asked-for)
3. [Summary](#summary)
4. [Requirements in detail](#requirements-in-detail)
5. [Changes since the 3 Dec audit](#changes-since-the-3-dec-audit)
6. [P0 and next steps](#p0-and-next-steps)
7. [Questions for NUSA](#questions-for-nusa)

## How to read this

| Status | Meaning |
|---|---|
| ✅ Have it | The capability exists and works; small follow-ups may remain |
| 🟡 Partly | A real part of the requirement is missing |
| ❌ Not yet | Not built |

A separate **Proven on Azure** column says whether it has run on the Azure install (bh-demo):

- **Yes**: it has run on bh-demo.
- **Not yet**: it's built and merged, but hasn't been run there.
- **Partly** (or a named scope, such as "Synapse only"): some of it has run there; the detail section says which parts.

Cedar & Crest is our end-to-end test on Azure, on TransUnion OneTrue data. Its run numbers are
copied from the 3 Dec audit; they were not re-run for this update.

| Term | Meaning |
|---|---|
| ADF | Azure Data Factory, NUSA's ingestion orchestrator |
| ADLS Gen2 | Azure Data Lake Storage Gen2, Azure's file store for analytics |
| ADR | Architecture decision record |
| AKS | Azure Kubernetes Service |
| CDM | Common data model |
| LLM | Large language model |
| MCP | Model Context Protocol, how corporate AI agents call Brighthive |
| OM | OpenMetadata, the catalog in the cluster |
| P0 / P1 / P2 | Priority: P0 first, P2 later |
| PII | Personally identifiable information |
| POS | Point of sale |
| PRE_ELT rule | A quality rule that runs on source tables before transforms |
| Review gate | A pipeline step that waits until a person approves or rejects |
| UC | Databricks Unity Catalog |

## What NUSA asked for

**Their stack.** Ingestion with Spark Streaming and ADF; raw → transformation → consumption →
semantic layers on Synapse and Databricks; Unity Catalog for governance; Power BI on top.

**Their problems.** Quality issues are found late and fixed slowly. Contracts and policies are
enforced unevenly. Documentation lags the data, so people and AI agents trust it less.

**The ask.** A governed team of AI agents that plugs into their lifecycle without moving their
data or replacing their tools.

| # | Requirement: NUSA can… |
|---|---|
| R1 | **Profiling:** profile any table and compare profiles over time |
| R2 | **Issue detection:** have quality problems found on their tables, including drift from a normal baseline |
| R3 | **Continuous monitoring:** have checks run on a schedule and on their own jobs, with access controlled per asset |
| R4 | **Data engineering:** turn a written spec into a working, tested pipeline on their warehouse |
| R5 | **Quality rules:** get rules generated from profiles, contracts and agent findings, saved for reuse |
| R6 | **Remediation:** get broken code and bad records fixed or quarantined, with a person approving data changes |
| R7 | **Metadata curation:** keep descriptions, PII tags and a business glossary current in the catalog |
| R8 | **Data modelling:** build marts and map data to a common model, including semantic models for Power BI |
| R9 | **Contracts:** define a data contract once and have it checked at ingestion, transformation, consumption and documentation |
| R10 | **Context:** let people and corporate AI agents ask about the data and get answers that keep up with it |
| R11 | **Works in place:** run on Synapse, Databricks, Unity Catalog, ADLS, ADF, Spark and Power BI without moving data |
| R12 | **Governed AI:** pass Nestlé's AI review: where agents and models run, who can do what, what was done, human approval |

## Summary

| # | Requirement | Status | Proven on Azure | One line |
|---|---|---|---|---|
| R1 | Profiling | ✅ | Yes | Agents profile every column and score it; profile history is a follow-up |
| R2 | Issue detection | ✅ | Yes | Real issues found on Cedar & Crest; baseline anomaly detection built, not switched on |
| R3 | Continuous monitoring | ✅ | Yes (ADF on a test factory) | Scheduled checks, ADF watching and per-asset access all proven on bh-demo; Spark Streaming and Databricks out of scope for the demo |
| R4 | Data engineering | ✅ | Yes | Spec → 42-step pipeline, 41/42 green on Synapse |
| R5 | Quality rules | ✅ | Yes | From profiles, contracts and findings, plus a bound contract checked at a stage, all run on bh-demo |
| R6 | Remediation | ✅ | Partly | SQL repair proven; review gates that wait, approved fixes and quarantine deployed |
| R7 | Metadata curation | 🟡 | Yes | Descriptions and PII review work; no business glossary yet |
| R8 | Data modelling | 🟡 | Yes (marts) | Marts built; CDM mapping and Power BI semantic models not built |
| R9 | Contracts | 🟡 | Partly | Checked at transformation and consumption, ingestion added; no single contract object, no docs check |
| R10 | Context | ✅ | Yes | MCP with Microsoft sign-in; a pipeline can re-document its tables every run |
| R11 | Works in place | 🟡 | Synapse only | Synapse proven; Databricks, UC and ADF built; Spark, ADLS, Power BI not yet |
| R12 | Governed AI | 🟡 | Yes | Strong access control and masking; orchestration runs outside Nestlé's tenant |

A ✅ with Proven on Azure "Partly" means the core of the capability has run on Azure and the newest parts are built but not yet run there.

## Requirements in detail

### R1. Profiling: ✅

- **Have:** the quality agent profiles every column of a pipeline table and scores it. On Cedar & Crest run aac77649 it profiled 60 columns × 473,791 rows and 28 columns × 341,848 rows. Masked PII columns were reported as "not verifiable", not guessed.
- **Follow-up:** profiles come back with the run and aren't stored as history, so this week can't be compared with last week. That needs an output table on the step.

### R2. Issue detection: ✅

- **Have:** real issues found on Azure:
  - 52,223 duplicate inventory rows;
  - 150 planted duplicate POS transactions;
  - negative point balances;
  - 41% unresolved identities;
  - receipt dates after the snapshot date.

  Alerts reach the Inbox and Teams.
- **Follow-up:** anomaly detection against a trailing baseline (`longitudinal_detect`) is built, but its flag `LONGITUDINAL_MONITORING_ENABLED` is off by default and it hasn't run on Azure.

### R3. Continuous monitoring: ✅

- **Have:**
  - recurring checks and profilers set up over MCP with preview and confirm, running unattended and alerting to the Inbox, Slack or Teams;
  - **new:** the watchdog polls ADF pipeline runs and raises an `adf_pipeline_failure` alert (brightbot #1285, platform-core #1473);
  - **new:** per-asset access grants for read, update and run, admin-only, time-limited and audited (platform-core #1474);
  - the watchdog also covers dbt, SQL Server and Databricks jobs.
- **Proven on bh-demo (14 Dec):**
  - **ADF:** the deployed watchdog detected a deliberately failing pipeline on a real Data Factory and published the alert (2 signals, 2 published). The factory was a test one, not NUSA's. It needs a `services.adf` secret in the workspace (tenant, client id and secret, subscription, resource group, factory name); a workspace without it is skipped.
  - **Per-asset grants:** with the deployed code against the real Neo4j, a viewer was blocked, allowed on the one granted asset (`decidedBy: grant`), still blocked on another asset, and blocked again after revoke; a second viewer stayed blocked. A grant only counts after the tenant and resource-in-workspace checks, only for members, lasts at most 365 days, and an admin can't grant access they don't hold. Limits: read, update and run only (no delete or create), five resource kinds, and no UI or MCP tool yet (GraphQL only). The check ran the decision engine in the pod, not an end-to-end user request.
  - **Synapse watchdog:** the query timeout is now applied after connecting, so a healthy Synapse is no longer reported as Down (brightbot #1295).
- **Out of scope for the demo:** Spark Streaming and the Databricks source (Spark Streaming is covered only when it runs as Databricks jobs; the Databricks source is untested on Azure).

### R4. Data engineering: ✅

- **Have:** a spec becomes a validated 42-step pipeline: 7 sources, identity resolution, joins, transforms, assertions, 4 marts and agent steps. It ran 41/42 green in 9.5 minutes on Synapse with no hand fixes; the export step is skipped by design.
- **Note:** a re-apply re-writes the SQL, so expect one automatic repair pass.

### R5. Quality rules: ✅

- **Have:**
  - rules from a profile (`generate_quality_expectations`), proven;
  - **new:** rules from a contract (`save_contract_quality_rules`, brightbot #1286);
  - **new:** rules from agent findings (brightbot #1287);
  - **new:** key-column rules registered from a spec, running before transforms (platform-core #1456);
  - staged rules attached to assets, groups, tags or transformations (ADR-0001).
- **Proven on bh-demo (14 Dec):**
  - **Findings to rules:** three findings on `cc_pos.transactions` (duplicate `txn_id`, missing `txn_id`, row count under 100,000) became a contract and three CRITICAL rules. Saving created the one new draft rule, and a replay with the same idempotency key returned the same rule id with no duplicate. This also confirms the Azure table-name fix.
  - **Stored contract, bind and check:** a test input schema built from the table's 11 columns was bound to `cc_pos.transactions` at PRE_ELT in the Cedar & Crest project (`bind_table_contract`, #1303), and `check_table_contract` found it and passed the column check. With the uniqueness rule activated, the same check ran it (`rules_ran: 1`) and failed it on the real duplicate `txn_id` values. Before the bind it correctly said "contract not found".
  - Getting there took three brightbot fixes (#1313, #1314, #1315): read the contract through OGM when the service identity is refused, use the right OGM edge shape, and read with the caller's own token on the MCP check, because the schema text is held in the schema registry.
- **Follow-up:**
  - **Service identity and gate (fixed and proven 14 Dec):** the pipeline gate reads contracts as the background service identity (`950a5235…`), which had no user record, so Platform Core refused it. It now has a user node in the bh-demo admin group (admin is the only role that passes the data-asset check; to undo, delete that node). Proven end to end: with the gate flag on, a gate step bound to `cc_pos.transactions` read the contract and the active rule as that identity, found the real duplicate `txn_id` values and blocked the step. The test step was removed and the flag reverted afterwards. The scheduled quality run uses the same read but was not triggered separately.
  - The save preview doesn't compare with rules that already exist (it listed all three rules as new although two did), so confirming would add duplicate drafts. Idempotency is per call key, not per rule.
  - The rule generator takes the contract in the call; it does not yet read the stored contract.
  - Agents don't call the findings tool on their own.
  - Nothing yet blocks a step on a failing ELT or POST_ELT rule.
  - Generating dbt tests from these rules is in review (brightbot #1281).

### R6. Remediation: ✅

- **Have:**
  - failed pipeline SQL is repaired automatically (`repair_project_pipeline_sql`), proven: it fixed every slip in testing;
  - **new, deployed to bh-demo:** review gates now wait for a person. Steps after the gate are held until someone approves or rejects (platform-core #1458, #1460, #1464, #1467);
  - **new, deployed to bh-demo:** record fixes (fill missing values, keep one row per key) are proposed from the data and apply only after approval; removed rows go to quarantine with a reason, and a review view shows what changed (platform-core #1453, #1468, #1470, #1472);
  - the same flow is available over MCP (brightbot #1275, #1277, #1283);
  - a dbt remediation agent opens a fix PR with evidence.
- **Follow-up:** two small fixes are in review (platform-core #1475: a rerun's gate; #1476: keeping every duplicate in quarantine). Then re-run Cedar & Crest Act 3 on Azure to show the full approve-then-fix loop. The dbt fix-PR flow hasn't been run on Azure.

### R7. Metadata curation: 🟡

- **Have:**
  - **descriptions, proven on Azure:** OM runs in the cluster and syncs with the workspace, and new pipeline tables reach the catalog after each run (platform-core #1435–#1437). The doc agent writes column descriptions as a pipeline step: run 3c5c7a46 wrote 22, and all were read back from OM (platform-core #1431–#1433; brightbot #1267, #1268).
  - **PII, proven on Azure:** classifiers and name rules suggest PII tags, a person confirms them over MCP, and only confirmed tags drive masking (platform-core #1443, #1445; brightbot #1272, #1273). Confirming `ssn` on bh-demo made masking treat it as Sensitive.
- **Missing:**
  - **a business glossary;** the hook exists, since a governance gate can already reference a glossary term;
  - consent tied to fields;
  - column-level lineage on Synapse, Databricks or UC.
- **Follow-ups:**
  - OM's own classifier is weak on bh-demo data, so our name rules carry the suggestions;
  - an alert for personal columns nobody has reviewed;
  - a stored history of PII decisions.

### R8. Data modelling: 🟡

- **Have:**
  - marts generated from a spec: customer 360, store performance, web engagement and inventory health;
  - identity resolution with exact-key matching;
  - a dbt Cloud agent wired on Azure, not yet exercised.
- **Missing:**
  - mapping to an ontology or CDM, with crosswalks (store codes, SKUs), an orphan list and an approve-and-map step;
  - semantic views for Synapse or Databricks (the generator writes Snowflake-style views);
  - Power BI semantic models.

### R9. Contracts at four stages: 🟡

| Stage | Status | What's there |
|---|---|---|
| Ingestion | 🟡 | **New:** pipelines built from a spec get a "Validate upstream sources" step before transforms. It checks source tables against an input contract (columns, types) and pre-transform rules, and every finding says how to fix it (platform-core #1456, #1457; brightbot #1279, #1280, #1290). It's behind a rollout flag, off by default, and records findings without blocking unless the spec asks it to. It runs when a Brighthive pipeline reads the data, not when ADF lands it. **The gate code is on brightbot `develop` only; the Azure agent deployment (`feat/deployment-profile`) gets it with the BH-1669 sync** |
| Transformation | ✅ | Compile blocks broken pipelines; assertion steps run green (no PII leak, consent respected) |
| Consumption | ✅ | PII masking on every agent read; MCP and analyst scoped to a project and fail closed (brightbot #1255); permission grid on every tool; **new** per-asset grants (platform-core #1474). Power BI isn't covered (see R11) |
| Documentation | ❌ | Nothing yet checks docs against the data or the contract |

**Next:** one shared table contract check, used by the pipeline gate, MCP, agents and scheduled checks ([spec](../../../../docs/specs/table-contract-check.md), BH-1669 to BH-1673).

**Main gap:** one contract object: schema, completeness, freshness, PII and owner, defined once
and checked by every stage. Today the pieces exist separately: input contracts, rules, assertions
and PII tags.

### R10. Context for people and agents: ✅

- **Have:**
  - corporate AI agents (Claude Code, Codex, NestléGPT) use Brighthive over MCP with Microsoft sign-in; write access comes only from the Entra ReadWrite role;
  - project context notes and catalog search are available to them;
  - Cedar & Crest Acts 1, 4 and 6 were answered over MCP;
  - pipeline outputs reach the catalog and can be re-documented every run.
- **Follow-up:** flag docs that have drifted from the schema or contract.

### R11. Works in place: 🟡

| Component | Status | Proven on Azure | Notes |
|---|---|---|---|
| Azure Synapse | ✅ | Yes | All Cedar & Crest work. Outputs land in `dbo.bh_<project>_*`; NUSA must agree a schema |
| Azure Databricks | ✅ | Not yet | SQL connection (Delta, UC), catalog connector, job watcher |
| Unity Catalog | 🟡 | Not yet | Lineage reader built; UC metadata not synced into the catalog |
| ADF | 🟡 | Test factory | Run and failure watching proven on a test factory (R3), not NUSA's; no lineage |
| ADLS Gen2 | ❌ | — | Reachable privately; no tool reads files directly |
| Spark Streaming | ❌ | — | — |
| Power BI | ❌ | — | — |
| Private-only install | 🟡 | — | bh-demo is a public lab; the private platform is being built in `brighthive-deploy` |

### R12. Governed AI: 🟡

- **Have:**
  - **access:**
    - Microsoft sign-in, with MCP rights from Entra app roles;
    - one permission grid on every MCP tool, failing closed, with admin-only grid and role changes;
    - **new:** per-asset grants with an audit log;
  - **writes:** every write needs preview and confirmation, and 20 risky tools are locked on Azure;
  - **PII:** masking on every agent read;
  - **human approval:** **new** review gates that wait for a person (R6);
  - **records:**
    - each agent step records status, explanation and the SQL it ran;
    - **new:** every LLM call is metered (brightbot #1274, #1282, #1284);
  - **models:** Azure installs use Azure AI Foundry and never Bedrock or Anthropic's API (AZ-114);
  - **runtime:** analyst code and governance SQL run as Jobs inside AKS (brightbot #1209, platform-core #1375).
- **Will draw questions:**
  - agent orchestration runs on LangGraph Cloud, outside Nestlé's subscription, and traces go to LangSmith. We need a written answer on where prompts, data samples and traces go, and a plan to run orchestration inside Nestlé's tenant;
  - the architecture doc says Azure OpenAI and the code uses AI Foundry. Pick one and write it down.
- **Missing:**
  - a per-action log of what agents read and wrote, for review;
  - turning on policy enforcement: today it's in shadow mode, so decisions are computed and recorded but not enforced (ADR-0003).

## Changes since the 3 Dec audit

| Req | 3 Dec | 10 Dec | What landed |
|---|---|---|---|
| R3 | ✅ / 🟡 | ✅ | ADF run watching, per-asset access |
| R5 | 🟡 | ✅ | Rules from contracts and from agent findings |
| R6 | 🟡 | ✅ | Review gates that wait, approved record fixes, quarantine (deployed) |
| R9 ingestion | ❌ | 🟡 | Upstream contract and rule checks before transforms |
| R9 consumption | 🟡 | ✅ | Per-asset access |
| R12 | 🟡 | 🟡 | Waiting approvals, per-call LLM metering, grant audit log |

A two-part status in the 3 Dec column (such as ✅ / 🟡) is the audit's own rating: part met, part partly met.

**Since 10 Dec (updated 14 Dec):** R3 and R5 were re-run on bh-demo and now carry live evidence (see their sections). The Azure agent line moved: brightbot, platform-core and the webapp now deploy to Azure from `develop`, and the Azure branches are archives. One open issue came out of it: the pipeline gate and the scheduled quality run need the background service identity given a workspace role before they can read contracts (R5 follow-up).

**Corrections to the 3 Dec audit:**

- **PR numbers:** five PRs it cites were closed and re-opened under new numbers.

  | Repo | Audit cited | Merged as |
  |---|---|---|
  | brightbot | #1256 | #1255 |
  | brightbot | #1266 | #1267 |
  | brightbot | #1271 | #1272 |
  | platform-core | #1430 | #1431 |
  | platform-core | #1444 | #1445 |

- **Deploy branch:** platform-core deploys to Azure from `develop` since 4 Dec (platform-core #1477).
- **Airbyte:** "Airbyte is locked on Azure" is out of date. An Azure install can opt in to Airbyte, and loading into Synapse is live work.

## P0 and next steps

| P0 item | Where it is | Next step |
|---|---|---|
| Data residency answer (R12) | Not started | Write where orchestration, models, prompts and traces run; decide on running in Nestlé's tenant and on LangSmith (off or self-hosted) |
| Databricks and UC on Azure (R11) | Built, not run | Connect a Databricks SQL warehouse to bh-demo; run profile, quality agent and a pipeline on Delta tables; sync UC metadata |
| Contracts v1 (R9) | Stored contract built and proven over MCP on bh-demo | Give the service identity a workspace role so the gate and the schedule can read contracts; have the rule generator read the stored contract |
| Quarantine and approval (R6) | Deployed | Merge platform-core #1475 and #1476; re-run Cedar & Crest Act 3 on Azure |

Re-running Cedar & Crest Act 3 on Azure with the upstream gate switched on proves R5, R6 and
R9 ingestion in one run. The switch lives in the Azure runtime secret, so it needs a named
approval before anyone changes it.

**P1:**

- ADF-triggered checks when data lands;
- business glossary and the PII coverage alert;
- docs-drift detection;
- profile history and baseline anomalies;
- the dbt fix-PR flow on NUSA's git.

**P2:**

- Power BI;
- CDM mapping and crosswalks;
- column-level lineage across Synapse, Databricks and UC.

## Questions for NUSA

1. **Agent runtime:** must agents run inside Nestlé's subscription, or is LangGraph Cloud
   acceptable with a data-processing agreement? Which model endpoint is approved: Azure OpenAI or AI Foundry?
2. **Pilot targets:** which first data products or domains, on Synapse or Databricks?
3. **Contracts:** do contracts already exist (UC tags, ADF metadata, a wiki)? Which format should we adopt?
4. **Write access:** may Brighthive write quarantine tables and pipeline outputs, and in which schema?
5. **Remediation:** how far may agents go alone: propose only, open PRs, or fix data after approval?
6. **Power BI:** in the pilot, or later?
