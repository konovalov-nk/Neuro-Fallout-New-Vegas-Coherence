# Browse the Fallout: New Vegas tasks in Coherence

[Preview the TUI after running a check](demo.txt) · [How Coherence uses evidence](https://usecoherence.dev/docs/concepts/spec-ac-plan-run-evidence/)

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
Select `done-when` to read the requirement, `host-timer` to see the scheduler
check, and `in-game` for the playtest.

## Run a check

With the [host test prerequisites](../docs/cloud-development.md) installed,
press `v` on `host-timer`. This runs eight cases in
[`StatusReminderTests.cpp`](../tests/StatusReminderTests.cpp). Press `v` on
the parent spec to see all three results. The same checks from the shell:

```sh
coherence-bootstrap verify-ac AC-fnv-06-host-timer
coherence-bootstrap verify-spec SPEC-fnv-06
```

`[+]` means the linked command passed. `[-]` means no `verified_by` link.
Expect one pass and two `no_verification` results for task 06. To check
delivery in Fallout, leave a forced dialogue choice open without activity:
look for a silent `## Status` after 7 seconds and another 10 seconds later.
Return to idle gameplay and confirm the reminders stop.

Across 36 specs, 56 `host-*` ACs quote the task text and link to 87 filtered
`bash tools/test.sh` commands. Each link covers only the engine-independent
part of its excerpt. The 90 manual ACs keep their own review status. For
example, `58-cpp-main-menu-flow` tests option selection, dialogs and retries;
only a playtest can confirm the plugin leaves the Pause menu alone.

<details>
<summary>If the pinned SDK commit is unavailable</summary>

The host suite only needs `vendor/json.h`. If the usual setup cannot fetch
it, this older SDK revision has the same header. Check its pinned hash before
installing it in the ignored fallback directory. Run from the repository root.

```bash
(
  set -eu
  header=$(mktemp)
  trap 'rm -f "$header"' EXIT
  curl -fsSL https://raw.githubusercontent.com/Adesii/libneurosdk/355a4a451d6e65724c231084fa1d7f19d4a63286/vendor/json.h -o "$header"
  hash=$(sed -n 's/^SDK_JSON_SHA256=//p' tools/lib/env.sh)
  printf '%s  %s\n' "$hash" "$header" | sha256sum -c -
  install -Dm644 "$header" .cloud-tools/sdk-fallback/vendor/json.h
)
```

The DLL build still requires the pinned SDK.
</details>

## Share catalog edits

Local project identity and run output stay out of Git. The database is
specific to the checkout and does not switch with Git branches. To review
TUI edits, export the dev catalog and inspect the diff:

```sh
coherence-bootstrap db export-jsonl --env dev --out .coherence/catalog.jsonl
git diff -- .coherence/catalog.jsonl
```
