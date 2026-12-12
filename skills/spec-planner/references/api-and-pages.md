# Template: docs/05_api-and-pages.md

Every endpoint and every page, and how they connect. For a mobile or desktop app, "Pages" becomes "Screens". For a CLI, replace both parts with one section per command (arguments, output, exit codes). For server actions or an SDK, list those in place of routes.

Decide with the user: the page list and navigation per role, what each page is for, and what needs an endpoint at all. Every feature in 01 should appear here.

## Skeleton

```markdown
# API and pages

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 02_domain-and-rules.md, 03_architecture.md, 04_database-schema.md
> Read this when: building or calling an endpoint, or building a page (search for its heading)

## Conventions
Auth, error shape (point to 03), pagination, dates, money.

# API

### METHOD /path
- **Roles:**
- **Request:** fields, types, required
- **Response:** status and shape
- **Errors:** status, code, when
- **Rules:** BR-IDs and side effects

# Navigation
| Role | Sees |

# Pages

## /route
- **Roles:**
- **Purpose:** one line, with F-IDs
- **Calls:**
- **Sections:** the parts of the page and components used
- **Flow:** numbered steps, including failure
- **States:** loading, empty, error, no permission
```

Wording shown to users goes in 06, not here.
