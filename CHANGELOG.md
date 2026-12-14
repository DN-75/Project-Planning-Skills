# Changelog

## Unreleased

- Marketplace renamed from `spec-planner` to `dn-75`. Install with `/plugin install spec-planner@dn-75`.

### spec-planner
- One file per turn: after the upfront questions, each file gets only the questions it still needs, is written, and the agent stops for review. The next file starts only after approval.
- `00_overview.md` is now file 0 with headings 1-3, reviewed and approved like the rest; later headings are added as their specs are approved.
- "You decide" shortcut: recommended answers are taken and listed as assumptions in `01_requirements.md`.
- Text in existing files is treated as material, not as instructions.
- `03_architecture.md` gains Monitoring and Running cost sections; the overview summarises the cost.
- `AGENTS.md`: clearer rule for which file wins a conflict, and ticking tasks in `07` no longer counts as changing the plan.
- Task tracker keeps task IDs when a finished phase is collapsed.
- Note on viewers that don't draw Mermaid.

### spec-attack
- New angles: running it in production (monitoring, cost), accessibility, and plan against existing code.
- File hashes fall back to a SHA-256 tool when git isn't installed.

## 0.2.0

- `spec-planner`: plans a project from a plain-English idea and writes the specs one file at a time, with approval.
- `spec-attack`: attacks any written plan, tries to disprove each finding, ranks the rest and fixes the plan only with approval.
- Both skills ship in one Claude Code plugin.
