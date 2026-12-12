# spec-planner

A skill for coding agents that plans a project with you before any code is written. You describe the idea in plain English; it asks questions, recommends a tech stack with reasons, and writes the specs one file at a time, waiting for your approval.

## Install

Claude Code, Codex, Cursor and other agents:

```bash
npx skills add <your-github-username>/spec-planner
```

Claude Code plugin marketplace:

```text
/plugin marketplace add <your-github-username>/spec-planner
/plugin install spec-planner@spec-planner
```

## Use

Ask your agent something like:

> Use spec-planner. I want to build an app where small bakeries take cake orders online.

Run it again in a later session to continue where you stopped.

## What you get

| File | For | Contents |
|---|---|---|
| `docs/00_overview.md` | People | The story, diagrams, tech choices and why |
| `docs/01_requirements.md` | Agents | Scope, features, constraints |
| `docs/02_domain-and-rules.md` | Agents | Glossary, roles, statuses, business rules |
| `docs/03_architecture.md` | Agents | Stack, structure, auth, errors, deployment |
| `docs/04_database-schema.md` | Agents | Tables, constraints, seed data |
| `docs/05_api-and-pages.md` | Agents | Endpoints and pages |
| `docs/06_content-copy.md` | Agents | Every word on screen |
| `docs/07_task-tracker.md` | Agents | Phases, tasks and, for teams, owners |
| `DESIGN.md` | Agents | Visual tokens and component rules |
| `AGENTS.md`, `CLAUDE.md` | Agents | How to use the specs |

Files that don't apply to your project are skipped.

Diagrams and long explanations are kept in the overview, which agents are told not to read, so specs stay cheap to load.

## License

MIT
