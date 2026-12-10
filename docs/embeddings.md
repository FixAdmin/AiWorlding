# Embeddings

Embeddings find matching entries and history snippets by meaning. They require a model source and a built index.

<a name="section-what-are-embeddings"></a>

## What are embeddings

Embeddings convert text meaning into numerical vectors so the app can match related entries even when the wording differs. For example, searching for "fever medicine" can match an entry about a "remedy that brings down a high temperature."

An embeddings model works strictly as a search index: it does not roleplay characters or write chat replies.

To use it, you need an embeddings source (a local model or an API service) and a built index over your material.

*Settings → Embeddings tab: Semantic Search summary, Indexing controls (Auto-index, Index missing, Reindex), collapsible API model section, and active local BGE-M3 Full model.*

<a name="section-retrieval-and-reranking"></a>

## How items are selected

Retrieval finds snippets closest in meaning to the current query, then checks what fits into the available context budget.

The similarity threshold controls how strict that filter is. A wider candidate set gives more options to choose from, while the model's overall context window stays the same.

After changing the embeddings model, always check your index status: vectors from different models are incompatible. If search misses expected results, check the index and thresholds before changing your main chat API profile.

<a name="section-mode"></a>

## Local model or API

### Embeddings model

| Setting | Effect |
| --- | --- |
| Local / API | Local computes vectors on your device, while API sends text to a chosen service through a compatible API profile. |
| Local engine | Software runtime for local models; defaults to ONNX unless your installer configured another engine. |
| Accelerator | Compute device: Auto or a supported GPU; GPU options appear only on compatible platforms. |
| Model and active model | Model list with pricing or context length (if provided by the service); the Active button sets the model for search and indexing. |
| Auto-index on character import | Automatically creates missing index entries when you import a character card. |

Fresh-install defaults are Local, ONNX, Auto, and no active model. Until a model is selected—or if the tab shows that Embeddings are disabled—indexing jobs and search tests do not run.

#### Download and activate a local model

1. Select Local and locate a model in the list.
2. Compare file size, pricing, or context length.
3. Click Download and follow progress in the tasks section.
4. After downloading, click Use or Active to assign the model for search and indexing.

The baseline download timeout is 10 minutes (your installer may configure another limit). Click Remove to delete a downloaded copy from disk: if the model is currently in use, activate another one first. To use an API service instead, select a profile that supports embedding models and verify the connection.

#### Fix model issues

- If a download cuts off, read the error message on the task and retry after it finishes.
- If no active model is assigned, pick a local model or API profile and activate it.
- If the API list shows no models, check the provider, API key, and whether that service supports an embedding API.
- If the chosen hardware accelerator fails on your device, switch Accelerator to Auto.

<a name="section-index"></a>

## Indexing

### Indexing and repair

The Missing counter shows how many items still lack an index entry. Clicking Missing only fills gaps for the active model while leaving existing entries intact; before starting, confirm that Embeddings are enabled and a model is active.

To add new cards to the index as soon as they are imported, enable Auto-index on character import in model settings. When this option is off, importing skips indexing and preserves existing entries.

#### Check and repair a selected scope

1. Click Check indexes to detect mismatches and gaps.
2. In the repair dialog, choose a scope: Lorebooks, non-message entries, or All.
3. Verify that the selected scope is right, then confirm Repair.
4. Watch progress and remaining time; if you picked the wrong scope, click Cancel.

Check indexes only performs inspection, whereas Repair fixes the selected scope when Embeddings are enabled and a model is active. A background task keeps running even after you close the settings window.

#### Use status and diagnostics

The task list displays active and completed operations, progress, remaining time, cancel controls, and failures. The Runtime diagnostics block refreshes manually and shows recent embedding model events, index integrity, and storage details.

If a task ends with an error, read its message and Runtime diagnostics, make sure the active model is available, and run Repair only for the problem scope.

#### Reindex Lorebooks separately

Lorebooks have a dedicated reindex mode that runs only on explicit choice. Opening the tab does not start reindexing the whole database; running it also requires enabled Embeddings and an active model.

<a name="section-jobs"></a>

## Background jobs

Model downloads, index building, and repairs show progress and can be cancelled. If an operation is interrupted, save the error details before running it again.

<a name="section-tuning"></a>

## Retrieval settings

### Semantic search

| Screen field | What it affects |
| --- | --- |
| Lorebook | Minimum similarity percentage for matched Lorebook entries. |
| Chapters | Separate minimum similarity percentage for matched chapters. |
| Messages | Separate minimum similarity percentage for matched messages. |

Each threshold ranges from 0 to 100%. Start with the defaults: Lorebook 45%, Chapters 50%, Messages 55%. Raise a threshold if you get too many unrelated results. Lower it if relevant details go missing when they are phrased differently.

Starting thresholds can differ across installations. Check your current numbers before editing and adjust one threshold at a time.

#### Test a query

1. Make sure Embeddings are enabled and your active model is working.
2. Open Quick test and enter a short phrase on the topic of material you know is in your library.
3. Run the test and inspect the matched snippets and search stages.
4. If the result is empty, check index readiness and gradually lower the threshold.

Results depend on query phrasing and index state, so an empty output is possible even when the model is working. Try rephrasing the query closer to the meaning of the text you want.

#### Window and result volume

| Screen field | What it affects |
| --- | --- |
| Messages | Maximum matched source messages passed to final selection. |
| Chapters | Maximum matched chapters passed to final selection. |
| Recall duration | Number of recent messages in the search freshness window; default value is 1. |
| Compress messages | Compresses matched messages before adding them to context; off by default. |

When unwanted snippets enter context, lower that category's limit or check your overall budget split. Change one limit at a time so you can track the effect.

<a name="section-repair"></a>

## Checking and repair

Expandable diagnostics show index status and repair commands. Before starting, verify that you picked the right scope: repairing missing data or rebuilding the index.

## See also

- [Smart Context](smart-context.md)
- [Lorebooks](lorebooks.md)
- [Troubleshooting](troubleshooting.md)
