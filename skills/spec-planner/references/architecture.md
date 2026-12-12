# Template: docs/03_architecture.md

How it is built. The source of truth for technical questions. Records choices; the comparison of alternatives lives in the overview.

Decide with the user, one concern at a time, using the options table from SKILL.md. Only raise concerns this project has. Typical ones: language and framework, database, data access, auth, styling and components, file storage, email or notifications, background jobs, caching, testing, hosting and CI, monitoring.

Add up the monthly running cost at the expected number of users, and say at what point a free tier runs out. For students and small teams this often decides the stack.

Pick the simplest design that meets the requirements. Add a cache, queue or separate service only when a named NFR or rule needs it, and say which.

## Skeleton

```markdown
# Architecture

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 01_requirements.md, 02_domain-and-rules.md
> Read this when: creating files, adding a dependency, touching auth, config or deployment

## Stack
| Layer | Choice | Version | Notes |

## Do not use
| Item | Reason (one line) |

## Folder structure
Tree with a short comment per folder.

## Module boundaries
| Code of this kind | Lives in | Must not |

## Auth and sessions

## Data access

## Errors
Response shape, then:
| Code | HTTP status | When |

## Validation
Where input is validated and with what.

## Caching, jobs and concurrency
Only if needed. Name the BR or NFR that needs it.

## Environment variables
| Name | Purpose | Required | Example (never a real secret) |

## Testing
What is tested, with what, and what is deliberately not.

## Environments and deployment

## Monitoring
How you will know it is broken in production: error tracking, logs (no personal data or secrets in them), and who gets alerted.

## Running cost
| Service | Plan | Monthly cost now | Limit that forces an upgrade |
Mark prices unverified if you couldn't check them.

## Security checklist

## Open questions
```
