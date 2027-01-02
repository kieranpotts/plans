# 🗺️ Delivery Plans

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for planning the implementation of changes** across a software
system, via version control.

A delivery plan for [Project Name] breaks a change into tasks and shows
which tasks depend on work in other repositories. Each task links to an
issue or pull request in one repository. Follow that link for current status.

Use the roadmap to see which milestones come next. For work in progress,
see the [open pull requests](https://github.com/kieranpotts/plans/pulls).
Plans become permanent records once completed or abandoned.

## Contents

- [**Roadmap**](./roadmap/INDEX.md) — Draft and active milestones in priority
  order — what's being delivered now, what's next, and what's under
  consideration.

- [**Milestones**](./milestones/INDEX.md) — Completed and abandoned milestones,
  with links to their plans.

  - Use the [`TEMPLATE`](./milestones/TEMPLATE.md) to start a new milestone.

- [**Plans**](./plans/) — The delivery plans, one directory per plan.

  - The [`INDEX`](./plans/INDEX.md) lists completed and abandoned plans
    in the order they were merged.

  - Use the [`TEMPLATE`](./plans/TEMPLATE.md) to start a new plan.

- [**Contributing**](./CONTRIBUTING.md) — Step-by-step instructions for
  shepherding a plan through its lifecycle.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) — Guidance and
  reusable workflows for coding agents.

- [**Documentation**](./docs/) — General guidance on how to get the most out
  of the planning process.

## Ecosystem

Use these eight repositories to answer different questions about the same
system.

- [**💡 Product Ideas**](https://github.com/kieranpotts/ideas) — What should we
  build next, and why?

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs)
  — What does the system do today? What changes have been proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) —
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) (this
  repository) — Which tasks depend on each other, and what will ship next?

- [**🔬 Research Reports**](https://github.com/kieranpotts/research) —
  What does the outside evidence say, and how sure are we?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) —
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) —
  What structural problems did reviewers find in the code and data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) —
  Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
