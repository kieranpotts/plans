# 🗺️ Delivery Plans

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for planning the implementation of changes** across a software
system, via version control.

This repository is the home of the delivery plans for [Project Name]. This
repository answers _when, and in what order_, work gets done to implement a new
set of [requirements](https://github.com/kieranpotts/specs) and
[designs](https://github.com/kieranpotts/design). A plan answers "how do we
get from the current system to the intended one?"

A plan is a self-contained body of work with a goal, a scope, and a
decomposition into tasks. Each task lives in exactly one code repository and
links out to the concrete issue or pull request there. That linked tracker – not
this repository – owns the task's live status.

This repository's value is the cross-repository decomposition and sequencing
that no individual issue tracker can see across.

A plan is a mutable working document while it is open, and becomes immutable
once the work is done or abandoned. This history of an individual plan is
tracked in Git.

## Ecosystem

This repository is one of six that form a coherent, version-controlled
documentation ecosystem. Each answers a different question about a software
system.

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs) \
  Captures what the system does today, plus proposals being discussed to change
  the requirements.

- [**📐 Design Docs**](https://github.com/kieranpotts/design) \
  Architectural views representing the as-is production system, plus proposals
  to evolve the architecture to meet new requirements.

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) (this repository) \
  Roadmaps, milestones, and the decomposition of work into independently
  shippable increments.

- [**💬 Requests for Comments (RFC)**](https://github.com/kieranpotts/rfc) \
  An historical record of key design and technical decisions, plus active
  proposals and their discussion threads.

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) \
  Point-in-time evaluations of the structural integrity of the code and data,
  which drive refactoring work.

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) \
  Security and privacy risks inherent in the system, and the implementation
  status of mitigation strategies. Plus an archive of past threat modeling
  workshop reports.

In addition, the [**✨ Agent Skills**](https://github.com/kieranpotts/skills)
collection offers composable agentic workflows that operate across all six
repositories.

This separation into dedicated repositories is intended for application software
that spans multiple code repositories, and potentially multiple teams, where the
requirements, decisions, designs, plans, audits, and risks are shared concerns
that sit above any single codebase.

For a standalone code repository – a small utility library, say – it may be
better to fold all documentation into the same repository.

## Contents

- [**Roadmap**](./roadmap/INDEX.md) \
  The ordered, living view of active milestones — what's being delivered now,
  what's next, and what's under consideration.

- [**Milestones**](./milestones/INDEX.md) \
  Named groupings of one or more plans under a shared goal. A milestone
  does not define scope itself — that stays with its member plans — it only
  answers "which plans belong together, and in what order do they land."

  - The [`TEMPLATE`](./milestones/TEMPLATE.md) is the starting point for a new
    milestone.

- [**Plans**](./plans/) \
  The delivery plans, one directory per plan.

  - The [`INDEX`](./plans/INDEX.md) lists plans in the order they were
    implemented.

  - The [`TEMPLATE`](./plans/TEMPLATE.md) is the starting point for a new plan.

- [**Contributing**](./CONTRIBUTING.md) \
  Step-by-step instructions for shepherding a plan through its lifecycle.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) \
  Instructions for agents to manage the planning workflow with a high degree
  of autonomy.

- [**Documentation**](./docs/) \
  General guidance on how to get the most out of the planning process.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
