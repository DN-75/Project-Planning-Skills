<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Stop vibe coding. Plan first. spec-planner turns one idea into approved spec files for your coding agent." />
</p>

<h1 align="center">spec-planner</h1>

<p align="center">
  <b>Turn a plain-English idea into specs your coding agent can actually build from.</b><br />
  It asks, recommends and writes. You approve. No code gets written until the plan is right.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#attack-the-plan-before-you-build">Attack the plan</a> ·
  <a href="#why-not-just-ask-the-agent-to-build-it">Why</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Claude%20Code-Plugin-blue" alt="Claude Code plugin" />
  <img src="https://img.shields.io/badge/Agent%20Skill-Codex%20%7C%20Cursor%20%7C%20more-8A2BE2" alt="Agent skill for Codex, Cursor and more" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome" />
  <a href="https://github.com/DN-75/Project-Planning-Skills/stargazers"><img src="https://img.shields.io/github/stars/DN-75/Project-Planning-Skills?style=flat" alt="GitHub stars" /></a>
</p>

## Install

Two skills come in one repo: `spec-planner` writes the plan and `spec-attack` tries to break it.

**Any coding agent** (Claude Code, Codex, Cursor and others):

```bash
npx skills add DN-75/Project-Planning-Skills
```

**Claude Code plugin marketplace:**

```text
/plugin marketplace add DN-75/Project-Planning-Skills
/plugin install spec-planner@dn-75
```

Then, in an empty project folder, tell your agent:

> Use spec-planner. I want to build an app where small bakeries take cake orders online.

## Why not just ask the agent to build it?

Because it will. It picks a database you didn't want, invents your business rules, writes different button text on every page, and you find out three days in.

| Without a plan | With spec-planner |
|---|---|
| The agent guesses what you meant | It asks, one question at a time, and suggests an answer to each |
| The tech stack just appears | Each choice comes with what was rejected and why |
| Rules live in your head | Rules get IDs (`BR-07`) that tasks and endpoints point to |
| Every session starts from zero | Specs on disk carry the decisions forward |
| One giant doc fills the context window | Agents read only the part the task needs |
| Teammates step on each other | Every task and shared file has an owner |

## Specs your agent can afford to read

Big planning docs have a hidden cost: your agent pays for them in context on every task, including the diagrams and explanations that only people need.

spec-planner splits the two readers:

- **You** get `docs/00_overview.md`: the story, the diagrams and the reasoning behind each choice.
- **Your agent** gets short, searchable spec files with tables and IDs, plus a routing table in `AGENTS.md` that says what to read for which task. It is told to leave the overview alone.

## How it works

<p align="center">
  <img src="assets/how-it-works.svg" width="100%" alt="Your idea, then questions one at a time, then agree the file list. Each spec is drafted and approved by you, one by one. Then a cross-check, then AGENTS.md." />
</p>

First it asks about the whole project. Then it builds one file at a time, starting with the overview: it asks anything that file still needs, writes it, and stops for your review. Nothing moves to the next file until you approve this one.

A tech choice looks like this (an example):

| Option | Verdict | Why |
|---|---|---|
| PostgreSQL | **Recommended** | Order data is relational and needs transactions |
| MongoDB | Rejected | Joins and multi-row transactions would be done by hand in code |
| SQLite | Rejected | Several servers writing at once is a poor fit |

Before finishing, it checks that every must-have feature has a task, every page has its copy, and every API call a page makes exists.

Stopping halfway is fine. Run it again and it continues from the first file you haven't approved.

## What you get

```text
your-project/
├── AGENTS.md          how agents should use the specs
├── CLAUDE.md          points Claude Code at AGENTS.md
├── DESIGN.md          colours, type and component rules
└── docs/
    ├── 00_overview.md          for people, with diagrams
    ├── 01_requirements.md      scope, features, constraints
    ├── 02_domain-and-rules.md  glossary, roles, statuses, rules
    ├── 03_architecture.md      stack, structure, auth, deployment
    ├── 04_database-schema.md   tables, constraints, seed data
    ├── 05_api-and-pages.md     endpoints and pages
    ├── 06_content-copy.md      every word on screen
    └── 07_task-tracker.md      phases, tasks, owners
```

Files that don't apply are skipped. A command-line tool gets no `DESIGN.md`, and a static site gets no database schema.

## Attack the plan before you build

A plan can read well and still fail on day three. `spec-attack` goes looking for that failure first.

> Use spec-attack on my plan.

It works on **any plan**: a PRD, a README, a docs folder or `spec-planner` output.

1. **Attacks** it for contradictions, unhandled failures, permission holes, setup mistakes, failures nobody would notice, running costs, accessibility gaps, scope that won't fit the deadline, features nobody could test, steps only you can do, outdated tech claims and clashes with code you already have.
2. **Tries to disprove** every finding, and marks each one Confirmed, Unverified or Rejected.
3. **Ranks** what survives as Blocker, Major or Minor, in `docs/attack-report.md`.
4. **Fixes only what you approve**, and only in the plan. It never touches code.

Run it again after changes and it reviews what changed, without repeating what you already turned down.

## Who it's for

- **Solo builders** who want the agent to stop guessing.
- **Student and hackathon teams** who need to split the work without stepping on each other.
- **Anyone with an idea and no architecture** who wants a recommended stack and the reasons for it.

## FAQ

<details>
<summary><b>Do I need to know which tech stack I want?</b></summary>

No. It recommends one from your project, team and deadline, and explains the alternatives. If you already have a preference, say so.
</details>

<details>
<summary><b>Does it write code?</b></summary>

No. It stops after the specs and <code>AGENTS.md</code>. Building starts when you ask for it.
</details>

<details>
<summary><b>Can I use it on a project that already has code?</b></summary>

Yes. It reads your manifests, README and folder layout first, and merges into an existing <code>AGENTS.md</code>, <code>CLAUDE.md</code> or <code>DESIGN.md</code> after showing you the change.
</details>

<details>
<summary><b>How is this different from my agent's plan mode?</b></summary>

Plan mode plans the next change and lives in the chat. spec-planner plans the whole project and writes it to files you can read, edit, commit and share.
</details>

<details>
<summary><b>How long does it take?</b></summary>

It depends on how big the idea is and how quickly you decide. You approve file by file, so you can stop and come back.
</details>

<details>
<summary><b>How do I update or remove it?</b></summary>

With the skills CLI:

```bash
npx skills update
npx skills remove spec-planner spec-attack
```

With the Claude Code plugin:

```text
/plugin marketplace update dn-75
/plugin uninstall spec-planner@dn-75
```
</details>

<details>
<summary><b>Can I install it by hand?</b></summary>

Copy the <code>skills/spec-planner</code> and <code>skills/spec-attack</code> folders into your agent's skills folder, for example <code>~/.claude/skills/</code>.
</details>

## Contributing

Ideas and pull requests are welcome. Good places to help:

- Try it on a real idea and [open an issue](https://github.com/DN-75/Project-Planning-Skills/issues/new/choose) about where it asked too much, too little or the wrong thing.
- Improve a template in [`skills/spec-planner/references`](skills/spec-planner/references).
- Add guidance for a project type it handles badly (mobile, CLI, library, game).

The workflows are in [`spec-planner/SKILL.md`](skills/spec-planner/SKILL.md) and [`spec-attack/SKILL.md`](skills/spec-attack/SKILL.md).


## Star it

If spec-planner saves you one rewrite, [give it a star](https://github.com/DN-75/Project-Planning-Skills). It's how other people find it.

## License

[MIT](LICENSE) © 2026 [DN-75](https://github.com/DN-75)
