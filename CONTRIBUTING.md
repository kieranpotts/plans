# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Technical teams maintain delivery plans. Anyone with write access can draft
a plan. See the [planning guide](./docs/) for help breaking work into tasks
and identifying dependencies.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Lifecycle

Record the current state in the document's `Status` field. From the first
review onward, keep the pull request (PR) label in sync with that field.
Replace the previous state label at each transition.

- `DRAFT`: The plan is being written.

- `PLANNED`: The team has agreed on the task breakdown. Work has not yet
  started.

- `IN PROGRESS`: Implementation is underway. Tasks are being delivered through
  their linked trackers in the code repositories.

- `DONE`: Every task has shipped.

- `ABANDONED`: The plan is dropped before completion.

The diagram and table show all permitted transitions.

```mermaid
stateDiagram-v2
  direction LR
  IN_PROGRESS: IN PROGRESS
  [*] --> DRAFT
  DRAFT --> PLANNED
  PLANNED --> IN_PROGRESS
  IN_PROGRESS --> DONE
  PLANNED --> ABANDONED
  IN_PROGRESS --> ABANDONED
  DONE --> [*]
  ABANDONED --> [*]
```

| From          | To            | Condition                            |
| ------------- | ------------- | ------------------------------------ |
| _(new)_       | `DRAFT`       | Initial scaffolding.                 |
| `DRAFT`       | `PLANNED`     | Task breakdown agreed.               |
| `PLANNED`     | `IN PROGRESS` | Implementation started.              |
| `IN PROGRESS` | `DONE`        | Every task has shipped.              |
| `PLANNED`     | `ABANDONED`   | Dropped before implementation began. |
| `IN PROGRESS` | `ABANDONED`   | Dropped before work completed.       |

Transitions not listed are not permitted. A plan MUST NOT move backwards
and MUST NOT skip states.

## Milestones and roadmap

A milestone groups plans that share a goal. Each plan defines its scope,
tasks, and delivery status. The milestone records which plans belong
together and the roadmap shows their relative priority.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> DRAFT
  DRAFT --> ACTIVE
  ACTIVE --> DONE
  DRAFT --> ABANDONED
  ACTIVE --> ABANDONED
  DONE --> [*]
  ABANDONED --> [*]
```

| From      | To          | Condition                                       |
| --------- | ----------- | ----------------------------------------------- |
| _(new)_   | `DRAFT`     | Initial scaffolding, member plans may be TBD.   |
| `DRAFT`   | `ACTIVE`    | At least one member plan is `PLANNED` or later. |
| `ACTIVE`  | `DONE`      | Every member plan is `DONE`.                    |
| `DRAFT`   | `ABANDONED` | Dropped before any member plan started.         |
| `ACTIVE`  | `ABANDONED` | Dropped before every member plan completed.     |

The [roadmap](./roadmap/INDEX.md) lists all `DRAFT` and `ACTIVE` milestones
under `Now`, `Next`, or `Later`. Reorder them directly in the roadmap.

1.  Copy the [milestone template](./milestones/TEMPLATE.md) to
    `milestones/<slug>.md`. Fill in the metadata header and the `Goal`.
    Link any plans that already exist under `Plans`. Add more as they
    are drafted.

2.  Add the milestone to the appropriate section of `roadmap/INDEX.md`.

3.  Set the milestone to `ACTIVE` when the first plan reaches `PLANNED`.
    Keep its `Plans` list and roadmap position current through pull requests.

4.  When every member plan reaches `DONE`, mark the milestone `DONE`. If the
    milestone is dropped before that, mark it `ABANDONED`. Either way, remove
    its row from `roadmap/INDEX.md` and append it to `milestones/INDEX.md`.

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow. Using agents for state transitions is RECOMMENDED.

1.  Branch off `latest/main` as `latest/plan/<slug>`.

2.  Copy the [template](./plans/TEMPLATE.md) to `plans/<slug>/README.md`.
    The plan lives in its own directory, so you may add supporting artifacts –
    sequence diagrams, data, mock-ups – alongside the `README.md`. Fill in the
    metadata header and write the `Summary`, `Scope`, and `Approach`.

3.  Build the `Task breakdown`. Each row is one task: a stable ID, a short
    imperative title, the target repository, the link to its concrete tracker
    item, and its dependencies. Then draw the `Dependency graph` from the
    `Depends on` column.

4.  Commit and open the pull request as a draft, titled `create: <description>`,
    where `<description>` is a short prose title written in lowercase.

5.  Open a
    [discussion thread](https://github.com/kieranpotts/plans/discussions), filed
    under the `Plans` discussion category, and link it from the plan doc's
    `Discussion thread` field, and from the pull request description.

6.  Keep the pull request in draft while you refine the breakdown. When it is
    complete and agreed, set `Status` to `PLANNED`, mark the PR ready for
    review, and apply `#planned`.

7.  When work starts, set `Status` to `IN PROGRESS` and replace `#planned`
    with `#in-progress`. Update the breakdown and graph as tasks change.

8.  When every task has shipped, set `Status` to `DONE` and change the label
    to `#done`. If you drop a planned or ongoing plan, record why, set
    `Status` to `ABANDONED`, and change the label to `#abandoned`.

9.  Squash-merge the pull request, close the discussion, and append the plan
    to the [plan index](./plans/INDEX.md) on `latest/main`.

## Rules

- All artifacts MUST be written in American English.

- The `latest/main` trunk MUST be treated as the default branch.

- The plan document MUST NOT track the live status of individual tasks. Status
  lives in each task's linked code repository tracker.

- Each task MUST name exactly one target repository and link to its concrete
  issue or pull request there.

- Task IDs MUST be stable, assigned in creation order, not execution order.
  Re-sequencing changes the `Depends on` column and the dependency graph, never
  the IDs.

- The `Dependency graph` MUST stay in sync with the `Depends on` column.

- Plans SHOULD cite related requirements, RFCs, and designs in `References`
  without copying their content.

- A plan MUST NOT be merged into `latest/main` until it is decided – done or
  abandoned.

- Plan branches MUST be squash-merged to `latest/main`, with the squash commit
  message `update: <description> - DONE|ABANDONED`.

- The discussion thread MUST be closed when the PR is merged.

- The plan directory MUST NOT be renamed; the slug is its identity. No numeric
  ID is assigned.

- A plan document MUST NOT be deleted, including abandoned ones.

- A milestone document MUST NOT define scope directly. Scope lives on its
  member plans.

- A milestone's member `Plans` list MUST reference existing plans by relative
  link into `plans/<slug>/`.

- `roadmap/INDEX.md` MUST list only `DRAFT` or `ACTIVE` milestones. A milestone
  MUST be removed from `roadmap/INDEX.md` in the same change that marks it
  `DONE` or `ABANDONED`.

- `roadmap/INDEX.md` MUST NOT carry fixed dates. Sequencing is expressed only
  via the `Now` / `Next` / `Later` buckets and order within a bucket.

- A milestone document MUST NOT be deleted, including abandoned ones.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to the
  public domain.

- You certify that your contribution is either created in whole by you and you
  have the right to distribute it under the designated license, or is based on a
  previous work with a compatible license that permits distribution and
  modification under the designated license.

- You understand and agree that your contribution is public and that a record of
  it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
