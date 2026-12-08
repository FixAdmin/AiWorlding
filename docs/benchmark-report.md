# Reading Reports and Exporting

A report displays reply text, scores, explanations, run status, and usage. Exporting saves a file for analysis outside Benchmark Lab.

Desktop only

<a name="section-extra-benchmark-report-guide-report-read-order"></a>

## Order for reading a result

1. Check the run status and the count of completed scores.
2. Compare final scores across individual candidates.
3. Open an important or weak case and read the reply text.
4. Compare per-criterion scores, judge rationale, and quoted excerpts.
5. Open Exact prompt snapshot if a reply looks strange or misses the task.
6. Weigh reply quality against latency, token usage, and estimated cost.

Execution status confirms whether replies arrived, while the reply text and criterion breakdown reveal what worked and what fell short.

<a name="section-extra-benchmark-report-guide-report-chart-controls"></a>

## Chart, table, and Criterion breakdown

| Action | Result |
| --- | --- |
| Quality vs generation time | Compares the judge’s overall score with mean generation time across cases. |
| Quality ranking | The gray bar shows the overall score. Blue dots show the scores for individual cases. |
| Show table | Opens the candidate table with the leader’s margin and each model’s wins, ties, and losses. |
| Select a model | Select a model point or row to see its scores by criterion. View results opens the detailed report. |
| Cases | Shows candidate scores by case. Select a scored cell to open that result. |
| Criterion breakdown | Shows the average percentage and score count per criterion; clicking filters the results to that criterion. |
| Run history | Loads a previously saved run in place of the current one. |

The scored-case count beside a result shows how complete the test was. A high overall average can hide a failure on one important criterion, so check Criterion breakdown on its own.

<a name="section-extra-benchmark-report-guide-report-tools"></a>

## Recorded tool calls — not judged

If a candidate returned tool call requests, the report lists them separately as Recorded tool calls (not judged). This is only text returned by the model: the tools themselves did not execute during the run, and the judge did not score those calls.

The text score applies only to the written reply. Evaluating tool use properly requires matching cases, actual execution results, and dedicated criteria; Tool schema material in the case viewer shows the tool schemas sent to the model.

<a name="section-extra-benchmark-report-guide-report-snapshots"></a>

## Exact prompt snapshot and Raw config JSON

Exact prompt snapshot opens the saved request for a specific result, while Raw config JSON shows the recorded configuration of that run. These historical snapshots preserve the real test conditions regardless of current app settings.

Attachment descriptors lists the attachment metadata included in the prompt snapshot; those descriptors do not guarantee that original files exist on disk for a new run.

<a name="section-extra-benchmark-report-guide-report-metrics"></a>

## Scores, latency, and usage

- Scores reflect how closely the reply matched the rubric.
- Latency shows the recorded response delay.
- Usage shows token usage data.
- Cost shows estimated spend when token counts and pricing rates are available.

If Usage or Cost is empty, token or pricing data is unavailable; verify actual charges in your provider dashboard. A fast, cheap model may struggle on hard scenes, while an expensive model may offer little gain on your rubric.

<a name="section-extra-benchmark-report-guide-report-export-repeat"></a>

## What to do after reviewing

For analysis in external tools, use [exporting results](benchmark-report.md#section-export). To repeat a check, choose [Run again or Retry failed items](benchmark-results.md#section-results)—the two commands cover different scopes.

Repeating sends new paid requests and may return different reply text. The earlier report stays in history as a record of the prior attempt.

<a name="section-export"></a>

## Export and cleanup

### Exporting results

| Action | Best suited for |
| --- | --- |
| Export JSON | Structured result data for scripts or programmatic analysis. |
| Export CSV | Tabular comparisons for spreadsheet programs. |
| Export Markdown | Readable text reports for reviewing and sharing. |

These buttons export only the currently open run without touching the rest of your workspace or chat history.

#### Progress and Cancel export

Export runs as a background job, so closing the viewer does not interrupt it. Stop an active export with Cancel export and wait for the final status; if an error occurs, keep its details.

#### What to check before sharing

- Text of saved prompts and model replies.
- Character descriptions, personas, and personal details from context.
- Diagnostic details not meant for public release.

If you test private scenes, inspect the exported file before sending it to others.

### Prompt storage and cleanup

Settings → Storage shows total record count, storage size, and the number of unused snapshots. That figure tracks Benchmark Lab records rather than the entire database file, so clearing snapshots may not shrink the database file immediately.

#### Save benchmark data

This toggle is off by default and records snapshots only for future sends (see [capturing exact prompts](benchmark-preparation.md#section-capture)). Turning capture off keeps existing cases and full access to Benchmark Lab.

#### Clear unused data and Clear data

1. Check the count of unused records.
2. Click Clear unused data or Clear data.
3. Confirm in the dialog that only unused benchmark prompts are being deleted.
4. Confirm and wait for background cleanup to complete.

This cleanup removes only unclaimed Benchmark Lab prompt snapshots and never touches saved cases or regular chat history.

#### Cancel cleanup

Cancel cleanup stops the remaining deletion work (status displays Cancelling while stopping); records already deleted cannot be restored. If cleanup fails, read the error message and check the remaining counters.

## See also

- [Benchmark Lab](benchmarks.md)
- [Preparing Cases](benchmark-preparation.md)
- [Running a Comparison](benchmark-run.md)
- [Judge and Scoring Presets](benchmark-judge.md)
- [Results and Final Score](benchmark-results.md)
