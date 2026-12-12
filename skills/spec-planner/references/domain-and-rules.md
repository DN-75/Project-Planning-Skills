# Template: docs/02_domain-and-rules.md

The meaning and behaviour of the business. This is what coding agents most often get wrong, so be exact.

Decide with the user: roles and what each may do, every status an entity can have and what moves it, and the rules. Probe the edges, one at a time with your suggested answer: what happens on cancel, when capacity or stock runs out, when two people act at once, when something is edited after the next step has used it, which time zone and week boundaries apply.

## Skeleton

```markdown
# Domain and rules

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 01_requirements.md
> Read this when: writing any logic that checks permissions, changes a status or validates input

## Glossary
| Term | Meaning | Not to be confused with |

## Roles
| Role | Who | Scope (all data, own store, own records) |

## Permissions
| Action | <role> | <role> |

## Status life cycles
### <Entity>
| From | To | Trigger | Who | Side effects |
Any transition not listed is refused.

## Business rules
| ID | Rule | Enforced in (DB / API / UI) | Error code |
|---|---|---|---|
| BR-01 | | | |

## Shared validation
| Field kind | Format and limits |

## Key flows
### <Flow name>
Numbered steps, including what happens on failure.

## Open questions
```

A rule enforced only in the UI is not enforced; flag any such rule. Skip roles, permissions or life cycles if the project has none.
