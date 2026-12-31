# Browse the Fallout: New Vegas tasks in Coherence

The [catalog](catalog.jsonl) is a snapshot of the 63 numbered [tasks](../todo/README.md).
The Markdown files still own the task lifecycle. Each spec keeps its task number,
title, source path and original body, including historical playtest notes.
For example, `SPEC-fnv-06` comes from [periodic status reminders](../todo/to_verify/06-periodic-status.md).

| Task folder | Spec status |
| --- | --- |
| `todo/` | `draft` |
| `todo/to_verify/` | `active` |
| `todo/archive/` | `archived` |

`Done when` and in-game checklists are separate manual acceptance criteria (ACs).
For tasks with neither section, `goal` contains the original `Goal`. Task 50
uses the replacement checklist. The original remains in the spec history.
Levels group gameplay features (`Product`), shared behavior (`System`) and
infrastructure (`Foundation`). Risk uses Coherence's default `medium`.

## Open the demo

Use [coherence-bootstrap](https://github.com/usecoherence/coherence-bootstrap)
with a running user-scoped Dolt server. Run these commands from the repository
root in a **fresh checkout with an empty dev catalog** and `DOLT_DB` unset.
The importer inserts records; run it once.

```sh
coherence-bootstrap project init --slug neuro-fnv
coherence-bootstrap migrate
coherence-bootstrap db import-jsonl --env dev --in .coherence/catalog.jsonl --confirm
```

For subsequent visits, just run `coherence-bootstrap tui`. Select the checkout
(`Neuro-Fallout-New-Vegas`) and `dev`. Use the arrows and Enter to expand
`System` → `06-periodic-status`.
Select `done-when` to read the requirement and `in-game` for the playtest.

Local project identity and run output stay out of Git. The database is
specific to the checkout and does not switch with Git branches. To review
TUI edits, export the dev catalog and inspect the diff:

```sh
coherence-bootstrap db export-jsonl --env dev --out .coherence/catalog.jsonl
git diff -- .coherence/catalog.jsonl
```
