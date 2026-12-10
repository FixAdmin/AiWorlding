# Diagnostics

Diagnostics tie a failure to a specific action, request, and app state.

<a name="section-what-is-diagnostics"></a>

## What diagnostics are

Diagnostics collect concrete traces of a problem: the assembled prompt in Prompt Preview, the failed stage of a background job, an error code, or a conversation export. Each panel covers a specific slice of what happened.

A full chat or Benchmark Lab case export contains far more data than a short error snippet. Before sharing any diagnostic file, check whether private chat messages are inside and never include an API key.

<a name="section-capture"></a>

## What to save

- Which action triggered the error.
- The error code and exact error message.
- The provider and model, without your API key.
- The state of the background job, chat, or connection.
- A diagnostic export or exact prompt snapshot when available.

<a name="section-surfaces"></a>

## Where to find details

### Chat diagnostics

Depending on the issue, open Prompt Preview, Smart Context Snapshot, Mechanics Console, or the error card under a reply. These panels show data for the open conversation, and some buttons require a ready connection or service.

If something went wrong on a specific reply, start with the error card and Prompt Preview. To inspect memory or game state, check Memory or Systems.

#### Compare the request with what is shown

Open Prompt Preview, check whether the snapshot is current and what blocks it holds, then compare it against the message thread. A single message's token counter measures only that message, whereas Context Budget and Input Tokens reflect the full assembled request.

If a needed fact is missing from the preview, check the selected persona, Lorebook links and rules, the index, and Smart Context status before raising limits.

#### Copy details and check privacy

Chat diagnostics exports as JSON. Use Refresh, Copy details, Copy diagnostics, or diagnostic export wherever those buttons appear. Exports can include message text, file names, and other personal data, so review the file before sharing and never add API keys.

### Chat technical settings

Open the settings menu inside a conversation and go to Technical settings. This panel loads for the selected chat when those features are active, while Generation, Interface, and Prompt belong to shared Chat Settings.

Prompt Preview shows the assembled request and its sources, while the Smart Context panel lists chapters, retrieved messages, pending jobs, and errors. Refresh the panel if the chat history changed recently.

#### Display vs. passing reasoning

Showing reasoning on screen and sending native reasoning in the next request are controlled separately: one toggle handles chat visibility, while the Reasoning Continuity slider (Off, Last N, or All) decides whether past reasoning goes into the next request. Hiding the display panel does not change the slider.

#### Refresh or reprocess items

In Technical settings, you can inspect chapter statuses, refresh panel metrics, resummarize a selected chapter or reindex its entry, and materialize a chapter to close a gap in history.

These actions run in the background; buttons stay disabled while a job is already running or the required model is unavailable. Check the selected chapter before confirming and watch the job list for completion.

#### Understand prompt cache metrics

Prompt cache lifetime tracks cumulative prompt-caching stats for observation only, with no separate toggle. Cache hit rates depend on the provider, model, and keeping the start of the request stable; if stats fail to sync, the panel shows an error and lets you refresh again.

#### Recover from a panel error

If panel data or the job list fails to load, read the error message and refresh once the connection recovers. If an individual job fails, inspect its status and confirm the active Embeddings model is available before retrying.

<a name="section-privacy"></a>

## Before sharing a file

> **Diagnostics may contain personal data**
>
> Before sending a file, verify it does not expose your chat messages, prompt texts, or local paths (especially in Benchmark Lab exports). Never attach an API key.

<a name="section-meaning"></a>

## Dismissing errors and retrying

### Notifications and errors

Clicking Dismiss clears a notification from screen without fixing the underlying cause. After dismissing a save or connection error, reopen the item and confirm whether your changes were saved.

#### Copy error details

When an error includes a full report, Copy error details copies the message, error code, and diagnostic summary to your clipboard.

1. Find the error notification and click Copy error details.
2. Confirm the text was copied.
3. Review the copied text before sending and remove any API keys or private details if present.

If your browser or system blocks clipboard access, select the error text and copy it manually.

#### Action button inside a notification

An action button on a notification opens settings, retries the operation, or jumps to the result. While running, it may lock or display a countdown.

Retrying a request to an external model may incur another charge. Settings buttons only open the relevant screen without changing options.

#### Startup data update errors

On launch, a persistent notification may report that saved data snapshots failed to update. Save the error code and message. If the notice says the migration will retry on next launch, expect it to run again after restarting.

Until recovery finishes, actions that depend on older snapshots may continue to fail.

## See also

- [Troubleshooting](troubleshooting.md)
- [Prompt Preview](prompt-preview.md)
- [Benchmark Lab](benchmarks.md)
