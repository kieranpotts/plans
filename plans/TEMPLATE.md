# Plan title, eg. "Checkout hardening"

- Authors: Your Name [@your-github-handle], ...
- Created: YYYY-MM-DD
- Last updated: YYYY-MM-DD
- Plan PR: #...
- Discussion thread:
- Target repositories: owner/repo, owner/repo, ...

## Status

DRAFT | PLANNED | IN PROGRESS | DONE | ABANDONED

## References

_Link to the requirements, decisions, and designs that informed the plan._

- Implements: SRS proposal NNNN
- Informed by: RFC NNNN
- Targets design: Link to the relevant architectural view
- Related plans: Link to each open pull request or merged plan directory

## Summary

_What will this plan deliver, why now, and how will you know it is done?_

## Scope

_What work does the plan include? What falls outside its scope?_

## Approach

_Explain why the tasks follow this order. Describe any rollout phases,
risks, and unresolved decisions that affect the sequence._

## Task breakdown

_Give each task a stable ID in creation order. Name one repository and
link to its issue or pull request for live status. List the tasks that
must finish before this one can start under `Depends on`._

| ID  | Task | Repo | Tracker | Depends on |
| --- | ---- | ---- | ------- | ---------- |
| T01 | Short imperative title | owner/repo | owner/repo#NN | —        |
| T02 | Short imperative title | owner/repo | owner/repo#NN | T01      |
| T03 | Short imperative title | owner/repo | owner/repo#NN | T01      |
| T04 | Short imperative title | owner/repo | owner/repo#NN | T02, T03 |

## Dependency graph

_Draw an arrow from each prerequisite to the task that depends on it.
Here, T02 and T03 can run in parallel after T01. T04 needs both._

```mermaid
graph LR
  T01 --> T02
  T01 --> T03
  T02 --> T04
  T03 --> T04
```

## Open questions

_Which questions remain open? Which decisions or tasks need a separate plan?_
