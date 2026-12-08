# Preparing Cases

Prompt capture saves the exact chat request so you can turn it into a case. A dataset groups cases for comparison, while their enabled state, order, and weights control how runs are scored.

Desktop only

<a name="section-capture"></a>

## Save a prompt first

### Capturing exact prompts

1. On desktop, open Settings → Storage.
2. Turn on Save benchmark data.
3. Return to chat and send a message you want to use as a model test.
4. Open the message menu and create a benchmark case from the captured prompt.

> **Capture is off by default**
>
> Benchmark Lab opens regardless of how this toggle is set. Turning on Save benchmark data records snapshots only for future sends and does not backfill older messages.

#### What the exact prompt snapshot stores

The snapshot saves message texts, system instructions, parameters, and tool definitions exactly as they were sent to the model. Later edits to the character card, memory, or chat instructions do not change it.

Attachments are stored in the snapshot as references to media files only.

#### Why a message might lack a usable snapshot

Snapshots are saved in the background and can be skipped if the queue is overloaded, a storage error occurs, or the size limit is exceeded. By default, a single snapshot is capped at 10,000,000 bytes unless settings specify a different limit.

If capture is enabled but a message has no snapshot, check the queue status and error messages.

#### Keep original attachments on disk

When re-running a case with images or other files, the app reads the original attachment files from disk. If an original file is deleted, moved, or damaged, the run fails instead of skipping the media.

See [attachments and visible media](attachments.md) and [clearing saved prompts](benchmark-report.md#section-export).

<a name="section-dataset"></a>

## Build a dataset

### Dataset properties

In the dataset overview, click Manage Dataset. Name, Description, Category, and Tags describe what the benchmark tests and help you find it in search; they stay on the form draft and are not sent to candidate models or the judge.

#### Save changes and leaving the editor

Save changes stores updated dataset properties. If you close the editor with unsaved edits, the app asks whether to keep or discard the draft. If saving fails, fix the cause and click Save changes again.

#### Contents, order, and weights

The case cards below set which cases are in the dataset, their order, their Enabled toggle, and their Weight. To compare two runs reliably, keep the case selection and weights unchanged.

#### Archive and Delete

Archive in properties and Delete → Confirm delete in the overview both archive the dataset itself. Cases stay in your library and past run history stays in storage; check the dataset name before confirming.

#### Export JSON, Export CSV, and cancelling

Export JSON and Export CSV export the case collection in the background as structured JSON or a spreadsheet table. Stop an active export with Cancel export (while stopping, status shows Cancelling). Dataset export saves only the prompt definitions; individual run reports are exported separately.

> **Check the file before sharing**
>
> Exports can contain prompt text from your cases. Inspect the output file before publishing or sending it to other people.

### Case library and ordering

1. Open Manage Dataset or click Add case in the dataset overview.
2. Pick a source—the character whose chat produced the case.
3. Find the case you want in the list.
4. Click Add selected case to link it to the dataset.

Click Back to sources to return to the character list. New cases are created only from chat messages; this view links existing saved cases that are not yet part of the dataset.

#### Preview: check the material before running

Preview opens notes, category, tags, the exact prompt snapshot, source model, token count, and reference reply. If a case lacks a prompt snapshot, notes alone are not enough to run it.

#### Weight: relative importance of a case

A positive Weight sets how much a case counts toward a candidate's final score without changing the prompt text. Increase Weight on critical cases; keep weights constant so follow-up runs stay comparable.

#### Enabled, Move up, and Move down

| Control | Action |
| --- | --- |
| Enabled | Includes or excludes the case from runs without unlinking it. |
| Move up | Moves the case higher in the dataset order. |
| Move down | Moves the case lower in the dataset order. |

A case runs when it is linked to the dataset, marked Enabled, and checked in the run setup form.

#### Remove and Remove from benchmark

Both commands unlink the case from the current dataset while keeping it in your library. Removing or disabling a case used in a previous run can block repeating that run with Run again.

## See also

- [Benchmark Lab](benchmarks.md)
- [Running a Comparison](benchmark-run.md)
- [Judge and Scoring Presets](benchmark-judge.md)
- [Results and Final Score](benchmark-results.md)
- [Reading Reports and Exporting](benchmark-report.md)
