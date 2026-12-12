# Template: docs/00_overview.md

The one file written for people. Plain English, short paragraphs, diagrams. Someone who has never seen the project should understand it from this file alone.

Sections 1-3 are written first, together with the requirements. Sections 4-10 are added as the matching spec is approved; don't leave empty headings for them in the meantime. Skip any that don't apply.

| Section | Add when this is approved |
|---|---|
| 4 System context | Requirements and domain |
| 5 Architecture and tech choices | 03_architecture |
| 6 Data model | 04_database-schema |
| 7 Status life cycles, 8 Key flows | 02_domain-and-rules |
| 9 Page map | 05_api-and-pages |
| 10 Timeline and team | 07_task-tracker |

## Skeleton

```markdown
# <Project name>

> Audience: people. Coding agents: do not read this file; the specs are in the other files in this folder.

## 1. What we are building and why
The problem, who has it, and what changes for them. Success in measurable terms.

## 2. Who uses it
One short paragraph per kind of user: what they want and what they can do.

## 3. Feature tour
Plain-English walk through the features, each tagged with its F-ID.

## 4. System context
Mermaid flowchart: users and external services around the system.

## 5. Architecture and technology choices
Mermaid flowchart of the parts and how they talk.
Then, per concern, the options table with the recommendation and why each alternative was rejected.
Then the expected monthly running cost in one or two sentences.

## 6. Data model
Mermaid erDiagram: entities and relationships, key fields only.

## 7. Status life cycles
One mermaid stateDiagram-v2 per entity that has statuses.

## 8. Key user flows
One mermaid flowchart per main flow.

## 9. Page map
Mermaid flowchart of pages and how users move between them.

## 10. Timeline and team
Mermaid gantt of the phases. For a group: who owns what.

## 11. Decision history
| Date | Decision | Why |
```

## Diagram notes

- GitHub, GitLab and most docs sites draw Mermaid; some editors and previewers show only the code. If the user's viewer doesn't draw it, ask whether to keep Mermaid or describe each diagram in a short list instead.
- Keep each diagram under about 15 nodes; split rather than shrink.
- Quote labels containing brackets or punctuation: `A["Orders (API)"]`.
- Every diagram gets a sentence above it saying what to notice.
