# Datasets and Benchmark Lab History

Benchmark Lab compares model replies on saved prompts. A dataset groups cases, a run stores replies, and a judge scores them against a rubric.

Desktop app

<a name="section-terms"></a>

## Case, dataset, candidate, and judge

To test models under identical conditions, Benchmark Lab uses a shared set of prompts and consistent scoring rules:

| Term | Role |
| --- | --- |
| Case | A saved prompt with the exact request, source metadata, and an optional reference reply. |
| Dataset | A collection of cases with a configured order, enabled state, and weights. |
| Candidate | A model and connection profile included in the comparison. One model with different settings can appear as separate candidates. |
| Judge | A separate model that evaluates each reply against the rubric. |
| Judge preset | The judge instructions, input template, criteria, and scoring scale. |
| Run | A single execution of the selected cases across your candidate list, saving all replies and scores. |

For example, you can build a five-case dataset, set up two candidate profiles, and run both under the same judge preset to compare them under equal conditions.

Benchmark Lab requires the desktop app and working model profiles. Providers may bill candidate and judge requests separately.

<a name="section-dataset-selection"></a>

## Creating, searching, and selecting a dataset

Open Benchmark Lab from the Gallery tools. Click New to create an empty Untitled Benchmark Dataset. Selecting a row in the sidebar opens that dataset's overview and clears any previously opened run.

Gallery search also filters Benchmark Lab datasets. Give each dataset a clear name in Manage Dataset so you can find it quickly in the list.

<a name="section-overview-actions"></a>

## Overview actions

| Action | Result |
| --- | --- |
| Enable prompt capture | Opens Settings → Storage, where you turn prompt capture on manually. |
| Configure run / Edit run setup | Opens settings for a new run; execution starts only after you click Start Benchmark. |
| Edit judge settings | Opens the judge preset library and editor. |
| Manage Dataset | Opens dataset properties and the case list. |
| Delete → Confirm delete | Archives the dataset after confirmation; the underlying cases and history remain in storage. |

<a name="section-history"></a>

## Recent runs and Run history

Click a recent run to open its results, or choose View all / Run history to view the full history for that dataset. Opening a saved report shows stored replies without calling models again.

<a name="section-trend"></a>

## Score changes and the mini chart

The overview compares the two most recent scored runs, and when at least two scored runs exist, the mini chart displays up to the last four headline scores.

The mini chart shows only the overall summary without separate lines per model. If the case list, weights, candidates, or judge preset changed between runs, percentage shifts reflect those changed test conditions.

See [how to read scores and charts](benchmark-results.md#section-results).

<a name="section-close"></a>

## Back and Close

Back returns to the overview, while Close exits the setup, history, or report window. If you leave the dataset editor with unsaved edits, the app asks whether to keep or discard your draft. Closing the window does not stop a running benchmark or export—each has its own cancel button.

## See also

- [Preparing Cases](benchmark-preparation.md)
- [Running a Comparison](benchmark-run.md)
