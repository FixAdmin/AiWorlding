# Benchmark Lab

Benchmark Lab runs selected models against saved prompts and scores their replies with a separate judge model.

Desktop only

<a name="section-what-is-benchmark-lab"></a>

## What Benchmark Lab is

Benchmark Lab compares models and presets on the same real prompts instead of relying on guesswork from a single reply. Each experiment has five steps:

1. Save real chat messages as **Cases** so every model responds to the exact same context.
2. Group cases into a **Dataset**, where you set their order, enabled state, and weights.
3. Add the profiles and generation settings you want to compare (**Candidate Profiles**).
4. Pick a **Judge Preset** containing the judge instructions and scoring rubric.
5. Start a **Run**: the app collects replies from each candidate, sends them to the judge, and combines scores, latency, and token usage in one report.

*Model comparison chart in Benchmark Lab: 0–100% scale, per-case dots, Candidate 1 win (3W 0T 0L, Lead +14.0), and criterion breakdown.*

For example, you can test two models across ten demanding roleplay scenes and see right away which one stays in character, follows rules, and meets your latency expectations.

<a name="section-benchmark-interpretation"></a>

## What the model score means

Scores always depend on your dataset, rubric, criterion weights, and selected judge model. Changing weights or scale bounds shifts the final percentage even without running candidates again.

Read each score alongside the judge's reasoning, latency, and token usage. Generation failures and judge formatting errors are tracked separately rather than averaged in as zeros.

Keep in mind that candidate and judge calls run through their own profiles and may be billed separately by your providers.

## See also

- [Datasets and Benchmark Lab History](lab-overview.md)
- [Preparing Cases](benchmark-preparation.md)
- [Running a Comparison](benchmark-run.md)
- [Judge and Scoring Presets](benchmark-judge.md)
- [Results and Final Score](benchmark-results.md)
- [Connecting a Model](api.md)
- [Chat and messages](chat.md)
- [Diagnostics](diagnostics.md)
- [Reading Reports and Exporting](benchmark-report.md)
