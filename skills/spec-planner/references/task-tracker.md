# Template: docs/07_task-tracker.md

The build order, and for a group, who does what.

Decide with the user: phases and dates; for a group, each member's name or label and strengths.

Planning guide:
- Phase 0 is the foundation everything depends on (scaffold, database, auth, CI).
- Then slice vertically: a task delivers something that can be tried, not "all the backend".
- A task is about half a day to two days. Split larger ones.
- Order by dependency, Must features first, and put the riskiest work early.
- For a group, give each person whole slices, name one owner for every shared file, and schedule so nobody sits waiting. Say so if the load is uneven or the plan doesn't fit the deadline.

## Skeleton

```markdown
# Task tracker

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: all other specs
> Read this when: choosing the next task or recording progress

Legend: [ ] not started, [~] in progress, [x] done

## Team and ownership
Group projects only.
| Member | Area | Owns these shared files |

## Working rules
Branches, reviews, who may change shared files.

## Phase 1: <goal>
| ID | Task | Refs | Owner | Depends on | Done when | Status |
|---|---|---|---|---|---|---|
| T-01 | | F-01, BR-02 | | | | [ ] |

**Gate:** checklist that must pass before the next phase.

## Backlog
Deferred features and questions, with what each blocks.
```

Drop the Owner column and the team section for a solo project. When a phase's gate passes, replace its table with one line saying what was delivered and listing its task IDs (`T-01 to T-09`), so references to them still resolve. Ticking a task's status is progress, not a change of plan: it never changes this file's Status.
