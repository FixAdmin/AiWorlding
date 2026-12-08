# Results and Final Score

Results show how each candidate replied to a case and what the judge concluded. This page also explains how percentages and weights work.

Desktop only

<a name="section-results"></a>

## Results, scores, and reruns

### Viewing results

Open an active or finished run to see Progress and the state of each pair: queued, generating, judging, done, or failed. While the judge evaluates a reply, the pair stays in Pending and is left out of scores; a failure at any step moves it to Failed.

#### Search, filters, and sorting

| Control | Result |
| --- | --- |
| Search cases and responses | Searches across case titles and reply text. |
| Candidate filter | Shows all candidates or only the selected one. |
| Status: All | Shows results in any state. |
| Status: Scored | Keeps only scored results. |
| Status: Failed | Keeps only failed results. |
| Status: Pending | Keeps results still in progress. |
| Sort results | Sorts by dataset order, highest score, or case title. |

Search and filters affect only the visible list. If an expected reply is missing, check and clear active filters.

#### Preview response and Exact prompt snapshot

Preview response opens the full candidate reply. Exact prompt snapshot shows the historical request for that specific result: edits made to cards or settings after the run do not change it.

The same viewer expands Tool schema material (passed tool definitions) and Attachment descriptors (attachment metadata at run time; these do not guarantee original files remain on disk for a rerun).

#### Explanations, criteria, and errors

Expand a result row to see per-criterion scores, judge rationale, and saved quotes from the reply; any recorded confidence or uncertainty metrics appear here too. Failed rows show the failing stage and diagnostic details.

For the scoring formula, failure handling, and report columns, see the [report guide](benchmark-report.md).

### Scores and charts

A weighted average is calculated from completed, scored pairs for each model. The headline score in the overview header shows the leading candidate's score, while each participant's score sits in its own row.

Criterion weight controls the score for a single reply, and case weight controls a candidate's final dataset percentage. If Pending or Failed pairs remain in a run, check their counts alongside the headline percentage.

#### Show chart, Show table, and drilling down

Show chart and Show table switch between chart and table views for the open run without creating new requests. Clicking a candidate, case point, or criterion filters the result list to that item right away; use run history to open a different run.

#### When two runs are comparable

- The same cases are enabled and checked.
- Case weights and the judge rubric stayed the same.
- Differences in candidates and generation parameters are accounted for.
- All pairs succeeded and all attachments loaded without errors.

Any edit to the rubric or dataset composition shifts the final percentage directly, even when model replies stay identical.

#### Usage, cost, and latency

Usage displays recorded token counts, latency shows response time, and cost shows estimated spend when token stats and pricing rates are present.

If Usage or cost is blank, data is missing (the provider omitted stats or rates are not set); check your provider's billing page for exact charges.

### Rerunning, cancelling, and restarting

Run again reuses the saved candidate and judge requests from the selected run's snapshot (older runs without a snapshot cannot be repeated). Case links, enabled state, and weights are still checked against the current dataset: removing or disabling a case can block a rerun, and changing a weight shifts the final score.

A new run calls the models again and may incur provider charges.

#### Retry failed items

Retries only retryable failed items while leaving completed results untouched; if no retryable errors exist, nothing starts.

Even when a failure occurred only at the judge step, retrying can call the candidate model again and get a different reply: there is currently no separate command to re-judge an old reply without generating a new one.

#### Cancel Run

Cancel Run stops an active or queued run; wait for the final status after clicking it. Closing the form or report window does not stop a run. Replies, scores, and provider charges already recorded before cancelling remain.

#### If the app restarts during a run

If the app closes or restarts while a run is active, unfinished items move to an interrupted error state. Paid requests do not resume automatically on next startup—open history, check completed results, and start a rerun manually if needed.

#### Check attachments before rerunning

Rerunning requires the original media files on disk: if a file is missing or damaged, preparing the request fails.

For more on how attachments are saved into cases, see [capturing exact prompts](benchmark-preparation.md#section-capture).

<a name="section-extra-benchmark-score-explained-score-scale"></a>

## Percentage and judge scale

The judge gives each criterion a score on the Rubric scale, and the app maps it to a 0–100% range: minimum becomes 0% and maximum becomes 100%. The percentage shows where the reply lands on that scoring scale.

| Scale 1–5 | Position on scale |
| --- | --- |
| 1 | 0% |
| 2 | 25% |
| 3 | 50% |
| 4 | 75% |
| 5 | 100% |

Each score's meaning comes from its Scale anchors. For example, a 4 on a 1–5 scale equals 75%, while a 4 on a 0–10 scale equals 40%, so read scores alongside the scale and its descriptions.

<a name="section-extra-benchmark-score-explained-score-criterion-weight"></a>

## How criterion Weight works

Weight sets each criterion's share in a single reply's score. Doubling every weight leaves the result unchanged—only their ratio matters: accuracy with weight 3 counts three times as much as style with weight 1.

| Criterion on 1–5 scale | Score | Weight | Score × weight |
| --- | --- | --- | --- |
| Accuracy | 4 | 3 | 12 |
| Style | 2 | 1 | 2 |

Average reply score: (12 + 2) / (3 + 1) = 3.5. On a 1–5 scale, that equals (3.5 − 1) / (5 − 1) × 100 = 62.5%. Weak style lowered the total, while accuracy kept most of the weight.

<a name="section-extra-benchmark-score-explained-score-case-weight"></a>

## How case Weight works

After individual replies are scored, a candidate's total combines successful case scores using their case weights. This is a second calculation layer: case weight does not change the judge's score on an individual reply.

| Case | Reply score | Case weight | Contribution |
| --- | --- | --- | --- |
| Known fact check | 80% | 3 | 240 |
| Scene description | 40% | 1 | 40 |

Candidate total: (240 + 40) / (3 + 1) = 70% (with equal weights it would be 60%). Before comparing repeat runs, verify that case weights stayed the same.

<a name="section-extra-benchmark-score-explained-score-missing"></a>

## What happens to Failed and Pending items

Results with Failed or Pending status are not averaged in as zeros. If only one easy case out of ten is scored, a high percentage reflects that single case alone.

1. Compare the scored count with the expected number of "case × candidate" pairs.
2. Check the Failed and Pending lists for each candidate.
3. Inspect generation errors and judge errors separately.
4. After retrying, check the updated percentage and completed coverage.

If there are no successful scores at all, the report displays n/a or a dash because no data is available to calculate.

<a name="section-extra-benchmark-score-explained-score-headline"></a>

## Headline score and candidate comparison

When multiple candidates run, the run's headline score shows the top candidate's result. To compare participants against each other, open each candidate's row and review key cases.

The overview mini chart tracks the overall trend of recent runs. Increases or drops between them can come from changes in the case list, rubric, or generation settings.

## See also

- [Benchmark Lab](benchmarks.md)
- [Preparing Cases](benchmark-preparation.md)
- [Running a Comparison](benchmark-run.md)
- [Judge and Scoring Presets](benchmark-judge.md)
- [Reading Reports and Exporting](benchmark-report.md)
