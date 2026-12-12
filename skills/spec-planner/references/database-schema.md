# Template: docs/04_database-schema.md

The data model in tables, not DDL. Migrations are written from this file and become the exact truth afterwards.

Decide with the user: ID type, soft or hard delete, what history must be kept, which values are copied at the time of an event (price on an order line) rather than looked up, and which rules the database itself must enforce.

For a document database, use one section per collection with the same columns and state what is embedded and what is referenced.

## Skeleton

```markdown
# Database schema

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 02_domain-and-rules.md, 03_architecture.md
> Read this when: writing queries, migrations or seed data

## Conventions
Naming, IDs, timestamps, time zone, money, soft delete.

## Enums
| Enum | Values |
Status values match 02_domain-and-rules.md exactly.

## Table: <name>
Purpose in one line.
| Column | Type | Null | Default | Notes |
Keys: primary, foreign (with on-delete behaviour), unique, checks.
Indexes: each with the query it serves.

## Logic in the database
| Name | Kind | What it does | Enforces |

## Views

## Migration order

## Seed data
| Table | Rows | Rules |
Include one test account per role for development. No real personal data or production secrets.

## Open questions
```
