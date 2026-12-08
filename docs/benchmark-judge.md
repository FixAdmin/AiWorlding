# Judge and Scoring Presets

A judge preset stores the instructions, input template, and rubric the judge uses to score a reply. Testing a draft is separate from the saved preset.

Desktop only

<a name="section-judge"></a>

## Judge presets

### Judge preset library

Edit judge settings opens the library. Selecting a row opens that preset to view or edit: Editing marks the preset currently open, while Active marks the default preset for new run setups. These badges can sit on different rows.

System presets are marked Built-in read-only: you can view their rules, and duplicate one to make your own changes.

#### Make active

Make active sets the selected saved preset as the default for future runs; unsaved edits in the open draft are not saved.

In the run setup form itself, you pick the preset for that specific run under Judge preset.

#### Duplicate Preset

1. Select the saved preset to use as a base.
2. Click Duplicate Preset.
3. Enter a name for the copy in the dialog and confirm.
4. Check that the new custom entry appears in the list.

Duplication copies the saved version of the source preset, so unsaved draft edits do not carry over. If creation returns an error, read it and check the list before trying again.

#### Name, Description, and draft state

Name and Description change the title and description on your local draft of a custom preset. System prompt, User payload template, and rubric fields are edited in their sections below.

> **Draft edits apply to Run test only**
>
> Changes stay in the local draft for Run test calls; there is currently no button to save those edits back into an existing preset. Regular runs use the saved version of the preset.

#### Delete preset and Confirm Delete

Deletion works only for custom presets. The first click asks for confirmation, and Confirm Delete archives the selected preset. Archiving does not cancel active runs or erase earlier reports; click Back to return.

### Templates and judge criteria

System prompt sets the judge's role and general evaluation rules; you can expand the field for longer text. User payload template defines the data layout sent to the judge model.

The template must contain two placeholders: `{{rubric_json}}` for the rubric and `{{candidate_response_text}}` for the reply text. The editor warns on unknown placeholders; fix any listed errors before running Run test.

#### Rubric id and reference response

Rubric id sets the internal rubric identifier in the draft. A case's reference response provides an example of a strong answer if your template passes it to the judge.

| Reference response mode option | Current behavior |
| --- | --- |
| Optional | Shown in the draft editor. |
| Disabled | Currently does not exclude the reference from test calls. |
| Required | Currently does not require a reference reply for tests. |

This selector appears in the draft editor, though its value is not currently passed to Run test or saved to the preset. Including a reference reply depends on the case data and template; use Sample response to judge for trial checks.

#### Scale min, Scale max, and Scale anchor

Scale min and Scale max set the integer scale bounds (max must be greater than min), and Scale anchor must describe what each score means. For example, on a 1–3 scale you can define a missing fact, an incomplete reply, and full adherence to conditions.

#### Adding and editing criteria

| Control | What it changes |
| --- | --- |
| Add criterion | Adds a criterion to the draft. |
| Expand criterion | Reveals its fields. |
| Criterion ID | Unique identifier for the criterion within the rubric. |
| Weight | Relative weight of the criterion. |
| Description | Instructions telling the judge what aspect of the reply to evaluate. |
| Remove criterion | Deletes the criterion from the draft. |

Each criterion needs a unique Criterion ID, a positive Weight, and a clear Description. Once you change criteria or weights, new scores are no longer directly comparable with older runs scored under a different rubric.

#### Drafts, testing, and regular runs

Test your edited fields with Run test below to see how the judge reacts right away, and pick the saved preset from the library at the top for regular runs.

### Testing the judge

1. Pick a case in the Test case list.
2. Paste a reply to check into Sample response to judge, or leave it empty to use the case's reference reply.
3. Make sure the rubric has no errors and a judge profile is connected.
4. Click Run test.

If Sample response to judge is empty and the case has no reference reply, the test finishes with an error.

#### Tests use the current draft

The test call sends the current System prompt, User payload template, and rubric from your draft to the separate judge model profile. Each Run test click makes a new provider request.

#### Scores, rationale, and raw judgment

Test results show per-criterion scores, the judge's rationale, and the full raw judgment text. Read them together with the reply text: a single score number does not show why the judge raised or lowered a mark.

Valid means the reply matched the expected schema, while Contract violation flags a format error in the judge output (a missing criterion, duplicate ID, or out-of-scale score). On Contract violation, inspect the error and adjust your instructions before testing again.

#### If Run test is unavailable or fails

- A case is selected in Test case.
- Reply text is in Sample response to judge, or the case has a reference reply.
- The rubric and template have no validation errors.
- The judge model profile is configured and reachable.
- No other test call is currently running.

Fix the specific cause—and save any error details if a call failed—before spending another paid call.

<a name="section-extra-benchmark-judge-material-judge-definition"></a>

## Judge and rubric

The judge receives the original prompt and the reply being scored, while the rubric defines the scale, score descriptions, and weighted criteria. Asking vaguely for a "good reply" never tells the model which quality matters most: for roleplay scenes, separate factual accuracy, character voice, and plot progression.

<a name="section-extra-benchmark-judge-material-judge-template-fields"></a>

## Instructions and placeholders

| Field or placeholder | Meaning |
| --- | --- |
| System prompt | Rules for reading the material and scoring the reply. |
| User payload template | Order and formatting of the data sent for scoring. |
| {{rubric_json}} | The current rubric. Required placeholder. |
| {{candidate_response_text}} | Text of the reply being scored. Required placeholder. |
| {{exact_prompt_snapshot_rendered_for_judge}} | Saved prompt allowing the judge to see the original task. |
| {{case_title}} | The case title. |
| {{case_notes_or_empty}} | Notes on the case, or an empty string if there are no notes. |
| {{reference_response_text_or_empty}} | The reference reply, or an empty string if none is set. |
| {{true_or_false}} | Flag indicating whether the case has a saved reference reply. |
| {{full_snapshot \| compressed_snapshot \| partial_snapshot}} | Snapshot completeness tag. Write the placeholder in full. |

If an unknown tag appears in the template, the placeholder warning helps you spot the typo.

<a name="section-extra-benchmark-judge-material-judge-rubric-fields"></a>

## Identifiers and scoring rules

| Field | What to set and why |
| --- | --- |
| Rubric id | Identifier used to tell rule sets apart. |
| Scale min / Scale max | Integer scale bounds; max must be greater than min. |
| Scale anchor | Description of a specific score: what must be present or missing in the reply. |
| Criterion ID | Unique criterion code within the rubric. |
| Weight | Positive weight for the criterion. |
| Description | Specific reply qualities that the judge checks. |

Example 1–3 scale: "1 — contradicts an established fact; 2 — respects the fact but omits a key detail; 3 — includes both the fact and the needed detail." Add criterion appends a criterion to the draft, and Remove criterion deletes it.

<a name="section-extra-benchmark-judge-material-judge-draft-lifecycle"></a>

## Draft and saved preset

Built-in presets are read-only; create a copy with Duplicate Preset to make edits. Changes to a custom preset stay in a local draft for Run test: saving them back to the library is not currently supported, and switching to another preset replaces the current draft.

Make active picks a saved preset as the default, while Duplicate Preset copies the saved version of the source without local draft edits. Check the saved preset chosen in the form before starting a regular run.

> **Reference response mode limit**
>
> Optional, Disabled, and Required appear in the editor, but the selection is not currently passed to tests or saved. Reference inclusion depends on the case data and your template.

<a name="section-extra-benchmark-judge-material-judge-sample"></a>

## Sample response to judge and reference replies

Sample response to judge stores reply text for a trial test—you can even paste an intentionally weak reply to see how strict your rubric is. When left blank, the test uses the case's reference reply; if neither exists, the test returns an error.

A reference reply shows an example of a strong answer, not an exact wording match: describe acceptable phrasing variations in your criteria.

<a name="section-extra-benchmark-judge-material-judge-validity"></a>

## Result format and reply quality

Valid shows that the judge output matched the expected schema. Contract violation occurs on a format failure: a missing criterion, duplicate ID, or out-of-scale score. That outcome counts as a scoring error.

After a passing test, still read the rationale, individual scores, and raw judgment: valid formatting alone does not guarantee the judge checked facts accurately or applied criteria consistently.

## See also

- [Benchmark Lab](benchmarks.md)
- [Preparing Cases](benchmark-preparation.md)
- [Running a Comparison](benchmark-run.md)
- [Results and Final Score](benchmark-results.md)
- [Reading Reports and Exporting](benchmark-report.md)
