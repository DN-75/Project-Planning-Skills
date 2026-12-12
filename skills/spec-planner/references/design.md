# Template: DESIGN.md (project root)

Tokens and component rules in one file, so any agent builds a consistent interface.

Start from what the user has: brand colours, a logo, screenshots, sites they like. Otherwise offer two or three distinct directions that suit the audience and the job (a dense internal tool and a consumer app should not look alike), each in two sentences with its main colour and font, and let them choose. Don't default to the same purple gradient look for every project.

If a design skill is installed, you may offer to use it for the visual direction; the result still goes into this structure.

Check that text and background colour pairs meet WCAG AA contrast (4.5:1 for body text, 3:1 for large text and UI boundaries) by computing the ratio, not by eye.

## Skeleton

```markdown
# Design

> Status: Draft
> Last reviewed: YYYY-MM-DD
> Depends on: 05_api-and-pages.md
> Read this when: building or changing anything visible

## Direction
Two or three sentences.

## Tokens
### Colour
| Token | Hex | Use |
Include success, warning, danger and info.
### Type
Font families with fallbacks, then a size, weight and line-height scale.
### Spacing, radius, shadow, motion

## Layout
Grid, breakpoints, page shell.

## Components
Buttons, inputs and selects, tables, cards, dialogs, toasts, status badges, navigation. For each: variants, sizes, states.
Map every status value from 02 to a badge colour.

## Loading, empty, error and disabled states

## Accessibility

## Do and don't
```
