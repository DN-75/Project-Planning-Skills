# Template: docs/01_requirements.md

What the product must do. No technology choices here unless the user imposed them.

Decide with the user: what is in the first version, what is out, and priorities. Push back on a Must list that can't fit the deadline and team, and say what you would cut.

Each feature needs acceptance criteria someone could test: "A clerk can place an order dated at least 7 days ahead; an earlier date is refused with a message", not "Order placement works".

## Skeleton

```markdown
# Requirements

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: none
> Read this when: adding, changing or questioning a feature

## Summary
Three sentences at most.

## Scope
**In:** ...
**Out:** ...

## Features
| ID | Feature | Description | Priority | Acceptance criteria |
|---|---|---|---|---|
| F-01 | | | Must / Should / Could | |

## Non-functional requirements
| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Performance / Security / Accessibility / Browser support | Measurable |

## Constraints
Deadline, team, budget, required or banned technology, hosting.

## Assumptions

## Open questions
```

IDs are never reused or renumbered. A dropped feature moves to Out.
