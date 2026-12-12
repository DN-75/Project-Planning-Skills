# Template: AGENTS.md and CLAUDE.md (project root)

`AGENTS.md` is loaded into every session of every agent, so each line has to earn its place. Written last, when there is something true to say.

Include only what an agent could not work out by looking at the code. Leave out generic advice ("write clean code", "add error handling"), long file listings, and anything you would have to make up. Keep it under about 150 lines and point to specs instead of repeating them.

The project has no code yet, so mark commands as planned. Never present a command as working before it exists.

## Skeleton

```markdown
# <Project name>

<One line: what it is and for whom.>

## Reading the specs
Read only what the task needs. Search for the heading; don't load whole files.
Do not read `docs/00_overview.md` (it is for people) or `docs/attack-report.md` (review history).

| Task | Read |
|---|---|
| Build or change a page | that page in 05 and 06, DESIGN.md, the BR-IDs it cites |
| Build or change an endpoint | that route in 05, the rules in 02, its tables in 04 |
| Change the database | 04, related rules in 02 |
| Add a dependency, config or deployment | 03 |
| Change behaviour or scope | 01, 02 |
| Pick up or finish work | 07 |

If two files disagree, the file that owns the fact wins: DESIGN.md on appearance, 06 on wording, 03 on technology, 04 on data, 02 on rules and statuses, 01 on scope. If you can't tell which owns it, stop and ask. Either way, tell the user about the conflict and fix the losing file.

## Stack
One line per layer. **Do not use:** ...

## Commands (planned)
| Purpose | Command |

## Conventions
Only the ones specific to this project.

## Never break
The rules whose violation would corrupt data or expose it, by BR-ID with a few words each.

## Changing a decision
Update the spec that owns it, set its Status, and say in your summary that the overview diagrams need refreshing.

## Finishing a task
Update the task's status in 07, then report: what changed, how it was verified, what is left. Progress marks don't change a file's Status; only changing a decision does.
```

Remove rows for files the project doesn't have.

## CLAUDE.md

One line, so Claude Code loads the same instructions:

```markdown
@AGENTS.md
```

If `CLAUDE.md` already exists, add that line and keep its content.
