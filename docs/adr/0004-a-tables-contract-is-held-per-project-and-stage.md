# ADR-0004: A table's contract is a link to a schema, held per project and per stage

**Date:** 2026-12-10
**Status:** Proposed
**Who:** @drchinca (Kuri)

## The Problem

To check a table against its contract from anywhere (pipelines, MCP, agents, scheduled checks),
the platform has to know which contract belongs to which table. Today it mostly doesn't.

- **The existing link is too narrow.** Platform Core has a `VALIDATES` link from a schema to a
  data asset, but a data asset holds only one `schema`, and the link carries only
  `versionNumber` (`src/graphql/ogm/typedefs.ts:200, 648`). It is written only when a flat file
  is uploaded, so warehouse tables almost never have one.
- **The real situation is many-to-many.** The same source table can be read by two projects
  with different expectations, and checked at different stages. A single link would make each
  spec apply overwrite the other project's contract.

## Our Decision

Add a dedicated `HAS_CONTRACT` link from `DataAssetNode` to `SchemaNode`. A table can have
several, each carrying:

- `projectId`
- `stage` (PRE_ELT, ELT or POST_ELT)
- `versionNumber`
- `boundBy`
- `boundAt`

Every caller looks up a table's contracts by **asset id** (optionally filtered by project and
stage), never by schema name. `VALIDATES` stays as it is: the flat-file upload link.

## Why This Choice

- It matches how contracts are actually used: per consumer and per lifecycle stage.
- Lookup by id removes the name ambiguity of today's gate payload (`inputSchemas: string[]`).
- Pinning the version lets every caller report drift between the pinned and the current version.

## The Cost

- One more relationship type to maintain, plus a backfill for existing spec-applied pipelines.
  The next apply binds them; nothing is migrated silently.
- Two links between schemas and tables (`VALIDATES`, `HAS_CONTRACT`) can confuse readers. The spec
  and the GraphQL descriptions must say which is which.

## Alternatives We Considered

- **Reuse `VALIDATES` and make it plural:** it changes a shape that file upload and the webapp
  already read, and still carries no project or stage.
- **Fall back to the input data-asset group's schema:** a group's schema applied to every table
  in it would raise false `type_mismatch` findings, which would erode trust in the check.
- **Keep contracts in spec markdown only:** this is today's state. Nothing outside that pipeline
  can see them.
