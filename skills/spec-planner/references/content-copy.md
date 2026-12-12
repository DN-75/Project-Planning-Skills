# Template: docs/06_content-copy.md

Every word the user sees, so agents don't invent text page by page.

Decide with the user first: voice (show two or three sample lines in different tones and let them pick), language and spelling, and capitalisation. Then draft all pages yourself; reviewing is easier than dictating.

Writing guide:
- Buttons say what happens: "Save customer", not "Submit" or "OK".
- Errors say what went wrong and what to do next.
- Empty states say why it is empty and offer the first action.
- Destructive dialogs name the thing affected and say whether it can be undone.
- One word per concept, taken from the glossary.

## Skeleton

```markdown
# Content copy

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 02_domain-and-rules.md, 05_api-and-pages.md
> Read this when: putting any visible text on screen (search for the page route)

## Voice
Three to five rules.

## Shared
Navigation labels, common buttons, generic errors, confirmation dialogs.

## Error messages
| Error code | Message |

## /route
**Heading:** ...
**Subheading:** ...
| Element | Text |
Labels, placeholders, helper text, buttons.
**States:** loading, empty, error, success
**Validation:** field: message
```

Page routes match 05 exactly.
