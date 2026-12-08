# Running a Comparison

A run tests the selected cases with your chosen models and judge, saving all replies and scores as a separate result.

Desktop only

<a name="section-run"></a>

## Configure the run

### Candidates and launch

Click Configure run or Edit run setup on the overview screen. Run name names this check; leave it blank to save the run without a custom name. Renaming a run does not change any models or profile settings.

#### Select cases for this run

Check the tasks you want from the dataset's enabled cases; Select all checks every case, and Clear unchecks them. Starting requires at least one checked case with an exact prompt snapshot.

Snapshot availability is checked specifically for the cases you select. To exclude a case from all future runs, clear its Enabled flag in dataset settings.

#### Add candidate, Candidate label, and Candidate preset

1. Click Add candidate to add a model slot for comparison.
2. Enter a clear label in Candidate label.
3. Under Candidate preset, select a configured API profile with its provider and model.
4. Repeat for every variant you want to compare.

Selected profiles are remembered in Lab settings for future runs, though Run name and Candidate label do not create new API presets. If a previous profile was deleted, assign another one and check its connection.

Remove candidate removes a row from the form; you cannot delete the last remaining candidate.

#### Choose a judge independently of candidates

| Field | Purpose |
| --- | --- |
| Judge preset | Saved rubric, instructions, and judge template. Your selection is remembered for future runs. |
| Judge model preset | Separate API profile for the judge model. The chosen model locks in at launch. |
| Judge temperature | Generation temperature for the judge; candidate settings are configured separately. |

Candidate generation settings are configured in the Parameters block below; [judge presets](benchmark-judge.md#section-judge) are chosen separately.

#### Start Benchmark and why it may be blocked

- At least one enabled case with an exact prompt snapshot is checked.
- A candidate is added and all required API profiles are ready.
- The judge rubric passes validation with no errors.
- No other run for this dataset is currently running or queued.

Start Benchmark launches reply generation and scoring. If the button is disabled, read the tooltip reason and fix that condition.

When a run is already active for the dataset, Open running run jumps straight to its progress and results.

#### Every run calls the models

Candidates generate replies first, and then the judge model checks them—both steps may incur provider charges. Editing the form or reading saved reports uses no model calls, unlike starting a new run, Run again, and Retry failed items.

### Generation parameters

| Field | Purpose | Default and range |
| --- | --- | --- |
| Temperature | Controls token selection randomness: lower values produce more restrained phrasing on models that support it. | 0.7; 0 to 2, step 0.01. |
| Top-p | Limits next-token choices by cumulative probability. | 0.95; 0.01 to 1, step 0.01. |
| Presence penalty | Lowers the chance of repeating tokens that already appeared, if supported by the provider. | 0; −2 to 2, step 0.1. |
| Frequency penalty | Penalizes tokens based on how often they repeat. | 0; −2 to 2, step 0.1. |
| Judge temperature | Temperature for the judge model; does not affect candidate replies. | 0; 0 to 2, step 0.01. |

Even at the same Temperature, different models can vary in tone and phrasing.

#### Slider and numeric input

The slider and input box change the same value. Press Enter or move focus away to confirm, or press Escape to restore the previous number; out-of-range numbers clamp automatically to the bounds and step.

Check the final number in the box after confirming, especially if you entered a value outside the range.

#### Support depends on the model

Some models or providers reject unsupported parameters. If a run fails with an API error, start from default values and adjust one setting at a time.

Even at minimum temperature, candidate replies and judge scores can still vary slightly between calls.

#### What cannot be edited in this form

Seed and stop sequences are not set in the Benchmark Lab form. Maximum reply length comes from your shared chat settings.

## See also

- [Benchmark Lab](benchmarks.md)
- [Preparing Cases](benchmark-preparation.md)
- [Judge and Scoring Presets](benchmark-judge.md)
- [Results and Final Score](benchmark-results.md)
- [Reading Reports and Exporting](benchmark-report.md)
