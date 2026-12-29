# [Project Name] – Delivery Plans

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for delivery plans — when, and in what order, work is done to
implement new requirements and designs.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`plans/`** — One directory per plan (`plans/<slug>/`). Use `TEMPLATE.md`
  for new plans. `INDEX.md` lists completed and abandoned plans in merge order.

- **`roadmap/INDEX.md`** — Draft and active milestones in priority order.

- **`milestones/`** — One file per milestone (`milestones/<slug>.md`). Use
  `TEMPLATE.md` for new milestones. `INDEX.md` lists completed and abandoned
  milestones.

- **`docs/`** — General guidelines for humans and agents to get the most out
  of the planning process.

## Lifecycle

Plans: `DRAFT` → `PLANNED` → `IN PROGRESS` → `DONE`. `PLANNED` and `IN PROGRESS`
may instead become `ABANDONED`. No other transitions: never skip or reverse.

State is recorded in the document's `Status` field and as a PR label
(`#planned`, `#in-progress`, etc.).

Milestones: `DRAFT` → `ACTIVE` (a member plan is `PLANNED` or later) → `DONE`
(all member plans `DONE`). `DRAFT` and `ACTIVE` may become `ABANDONED`.

## Workflow

### Plans

1.  Branch off `latest/main` as `latest/plan/<slug>`.

2.  Write `plans/<slug>/README.md` from the template: metadata, `Summary`,
    `Scope`, `Approach`, `Task breakdown` (ID, title, repository, tracker link,
    dependencies), and `Dependency graph`.

3.  Commit and open a draft PR titled `create: <description>`, description all
    lowercase.

4.  Open a discussion in the `Plans` category, linked from the PR and the
    `Discussion thread` field.

5.  When agreed, mark the PR ready and label it `#planned`.

6.  When work starts, move to `#in-progress`. Keep the breakdown current.

7.  When all tasks ship (`DONE`) or the plan is dropped (`ABANDONED`),
    squash-merge as `update: <description> - DONE|ABANDONED`. Close the
    discussion and append the plan to `plans/INDEX.md` on `latest/main`.

### Milestones

1.  Write `milestones/<slug>.md` from the template, with `Goal` and any `Plans`.

2.  Add it to `roadmap/INDEX.md` under `Now`, `Next`, or `Later`.

3.  Keep its `Plans` list and roadmap position current, via normal PRs.

4.  When `DONE` or `ABANDONED`, move it from the roadmap to
    `milestones/INDEX.md` in the same change.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Write in American English. `latest/main` is the default branch.

- Plans MUST NOT track live task status. That lives in the linked trackers.

- Each task MUST have one target repository and link to its issue or PR there.

- Task IDs are stable, numbered in creation order. Re-sequencing changes only
  `Depends on` and the dependency graph, which MUST stay in sync.

- Upstream references SHOULD be loose, in `References`.

- A plan MUST NOT be merged until `DONE` or `ABANDONED`.

- Plan directories MUST NOT be renamed. Plans have no numeric ID.

- Milestones MUST NOT define scope, and MUST link to existing `plans/<slug>/`.

- The roadmap lists only `DRAFT` and `ACTIVE` milestones, with no fixed dates.

- Plans and milestones MUST NOT be deleted, even if abandoned.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing the
lifecycle of delivery plans. See the `README` in that directory for descriptions
of the available skills and their triggers. It is RECOMMENDED to use these
skills to drive state transitions.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
