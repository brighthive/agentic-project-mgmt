# Architecture Decisions

Standard: `~/.claude/rules/adr-culture.md`. One decision per file, numbered, never reused.

| # | Title | Status | Date |
|---|-------|--------|------|
| [0001](0001-dbt-core-runs-cloud-side-against-on-prem-sql-server.md) | Run dbt Core cloud-side against Frank's on-prem SQL Server | Superseded by 0002 | 2026-08-13 |
| [0002](0002-engineering-runs-on-the-customers-filesystem.md) | Engineering runs on the customer's filesystem; monitoring runs from our cloud | Accepted | 2026-08-13 |
| [0003](0003-sql-server-is-identity-only-tds-dispatch-is-shared.md) | SQL_SERVER is an identity-only warehouse type; TDS dispatch is shared | Accepted | 2026-08-19 |
| [0004](0004-a-tables-contract-is-held-per-project-and-stage.md) | A table's contract is a link to a schema, held per project and per stage | Proposed | 2026-12-10 |
