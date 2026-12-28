# Propose plan

Handles the `DRAFT` → `PLANNED` transition.

Checks the task breakdown and dependency graph are complete, then takes the
pull request out of draft and labels it `#planned`, ready for review.

The completeness check is a gate, not a repair job: where the breakdown is
incomplete, the skill reports what is missing and stops rather than filling
the gaps itself.

## Interactivity

Interactive. When run from `latest/main` rather than a plan branch, the agent
lists the open draft pull requests and asks which plan to propose. Run it on the
plan's own branch to avoid the prompt.

## How to invoke

> Propose plan

> This plan is ready

> Mark the plan ready

> The breakdown is done

> Take the plan out of draft

Run it on a `latest/plan/<slug>` branch, or from `latest/main` to pick from
the open draft pull requests.

## Outcomes

If the plan passes the check, its status is `PLANNED`, and its pull request is
out of draft and labeled `#planned`. If it doesn't, the agent lists what's
missing and changes nothing.

## Recommended models

A mid-tier model is sufficient for this skill. It applies a readiness gate to
a concrete case — bounded judgment, not deep reasoning.

## Suggested workflows

Run this once the task breakdown is written and agreed. Do not run it on
every push to a plan branch: a plan is meant to sit in draft while the
decomposition is refined.

```mermaid
flowchart LR
  %% Node labels and classes.
  before["🤖<br/>draft-plan"]:::agentic
  write["🧑<br/>write the task<br/>breakdown"]:::anthropic
  this["🤖<br/>propose-plan"]:::agentic
  after["🤖<br/>implement-plan"]:::agentic

  %% Main workflow sequence.
  before ==> write
  write ==> this
  this ==> after

  %% Class definitions.
  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

## Related skills

- [**draft-plan**](../draft-plan/) — Opens the draft pull request that this
  skill takes out of draft.

- [**implement-plan**](../implement-plan/) — Picks the plan up from `PLANNED`
  once work actually starts.

- [**abandon-plan**](../abandon-plan/) — The other exit from `PLANNED`, for a
  plan agreed but never started.

## References

- [CONTRIBUTING.md](../../../CONTRIBUTING.md) — The workflow and lifecycle
  rules this skill automates.
