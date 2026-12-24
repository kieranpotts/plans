Copy the "Summary" section from the plan document here.

- Discussion thread: [Link] (REQUIRED)

> [!IMPORTANT]
> Discuss the plan in the linked thread. Use PR comments for edits
> to the documents.

----

## Checklist

Plan authors MUST keep this checklist current. Keep the PR open through
implementation. See the [plan lifecycle](../CONTRIBUTING.md#lifecycle).

### Open a draft PR

- [ ] The branch is named `latest/plan/<slug>`.
- [ ] The plan is saved at `plans/<slug>/README.md`, with the metadata header
      filled in.
- [ ] Supporting artifacts live under `plans/<slug>/` and are referenced from
      the plan's `README.md`.
- [ ] An associated discussion thread is opened and linked (both above and in
      the plan document's `Discussion thread` field).
- [ ] The plan document's `Status` is `DRAFT`.

### Agree on the plan (`DRAFT` → `PLANNED`)

- [ ] The `Task breakdown` is complete: every row has a stable ID, a short
      imperative title, exactly one target repository, a link to its concrete
      tracker item, and its dependencies.
- [ ] The `Dependency graph` matches the `Depends on` column.
- [ ] No generic template text or unfilled placeholders remain.
- [ ] The plan is written in American English.
- [ ] The plan document's `Status` is updated to `PLANNED`.
- [ ] The PR is ready for review and labeled `#planned`.

### Start work (`PLANNED` → `IN PROGRESS`)

- [ ] Implementation has started.
- [ ] Set `Status` to `IN PROGRESS` and replace `#planned` with `#in-progress`.

### During implementation

- [ ] Update the task breakdown and graph together when dependencies change.
- [ ] Keep task IDs stable.
- [ ] Track each task's status in its linked issue or pull request.

### Merge the plan

- [ ] Every task has shipped, or the plan records why it was abandoned.
- [ ] Set `Status` and replace the current label with the matching pair
      (`DONE` and `#done`, or `ABANDONED` and `#abandoned`).
- [ ] Squash-merge with the message `update: <description> - DONE|ABANDONED`.
- [ ] Close the discussion thread.

### After merging

- [ ] Append the plan to `plans/INDEX.md` on `latest/main`.
- [ ] Delete the `latest/plan/<slug>` branch.

> [!IMPORTANT]
> A plan MUST NOT be merged into `latest/main` until it is decided. Abandoned
> plans are merged too — a plan document is never deleted, and the plan
> directory is never renamed, because the slug is its identity.
