# Overview

A delivery plan answers three questions. What work will deliver the change?
Which repositories are involved? Which tasks can proceed in parallel?

- The [software requirements specification
  (SRS)](https://github.com/kieranpotts/specs) records _what_ the system does —
  its requirements, in business terms.

- The [requests for comments (RFC)](https://github.com/kieranpotts/rfc) archive
  records _how_ the significant technical decisions were made, and _why_.

- The [design docs](https://github.com/kieranpotts/design) describe _what the
  system looks like_ — its as-is architecture.

- This repository plans the implementation — _when, and in what order_, the work
  gets done.

## Following a plan

A plan can implement several requirements or decisions. Link them in
`References`. Completing the plan does not automatically change their status.

Find active plans in open pull requests. Update the task breakdown and
dependency graph as work changes. After a plan is completed or abandoned,
merge it into `latest/main` and add it to the [plan index](../plans/INDEX.md).

For a task's current status, follow its tracker link. For the order of work
across repositories, read the dependency graph. For example, if a web client
needs a new API endpoint, the graph shows which API task unblocks the client.
