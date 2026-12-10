# Smart Context

Smart Context builds the prompt for the next turn so the narrator can continue the scene with the player’s words, past events, and the current state of the world.

<a name="section-what-is-smart-context"></a>

## What is Smart Context

Before each reply, Smart Context selects what will help the model continue the current scene. The prompt includes recent messages and chapter summaries. When semantic search is set up, it can bring back a detail from an old exchange when it matters again. The context limit determines how much the model sees. The full conversation stays in the chat.

Earlier Player Lines quotes selected player messages from parts of the story that have already been summarized. For example, if you promised to bring a prisoner out alive, the exact wording helps the narrator remember a condition that a short summary might miss. This helps the story stay true to the player’s decisions over time.

*Settings → Smart Context tab: active status and BGE-M3 search model, Chapters length settings, and Memory recall parameters.*

When AIWORLDING builds the prompt, it prepares a copy of the recent history for the model. It removes technical signals the model should move past and can include confirmed changes to game mechanics. In Activation History mode, Prompt Router places a matched instruction alongside the player message that triggered it. [How Prompt Router works](prompt-router.md).

The Time mechanic keeps track of the story clock. When the active prompt template includes story time, the model can see the current time and how long ago a recalled scene took place, such as “two days ago.” If the reply contains no valid time command, the app advances the clock by the configured time per turn. [How story time advances](mechanics-time.md).

These steps give the next scene a consistent starting point. If a reply gets a story detail wrong, you can edit it or generate another version.

<a name="section-memory-example"></a>

## How memory works in a long story

Suppose a character told you the password to a hidden cache two hundred messages ago, and now you are back at the same door. The password can come back into the prompt through a summary or a semantic flashback with the original dialogue. Search can recover that dialogue from an older chapter that already has a summary.

If the password did not make it into the assembled request, the model cannot recall it—check your memory settings and search setup. If the password is in the request but the model still answers off-target, the issue is conflicting instructions or the model itself.

Use [Prompt Preview](prompt-preview.md) to inspect the actual assembled prompt without guessing.

<a name="section-memory-sources"></a>

## What helps the narrator continue the scene

| Source | What it does for the next reply |
| --- | --- |
| Recent history | Keeps the current exchange in order so the narrator can respond to the latest line with what just happened in mind. |
| Chapters and summaries | Carry the consequences of past events into later scenes, including deals, discoveries, and unresolved conflicts. |
| Semantic search (Retrieval) | Brings back a detail when it matters again. For example, it can recall a password when you return to the locked door. |
| Lorebooks | Remind the narrator who’s who and which rules of the world apply in this scene. |
| Dynamic Chat Lorebook | Records and updates facts as your story unfolds. A change of allegiance or a tavern’s new owner can carry through to future scenes. |
| Earlier Player Lines | Brings back the player’s exact words so decisions, promises, and conditions stay consistent across chapters. |

Use [Prompt Preview](prompt-preview.md) to see which lines, facts, and instructions the model will get on the next turn.

<a name="section-why"></a>

## Why a context budget is needed

No model can read an endless conversation at once. The app divides the available window between instructions, recent messages, and memory. Before raising every limit at once, check Prompt Preview to see what the model actually missed.

<a name="section-settings"></a>

## Core settings

### Smart Context

Open **Settings → Smart Context** and check the readiness block: it shows Embeddings status, the active model, and current indexing tasks. When Smart Context is off, requests carry ordinary recent history while saved messages remain in the conversation.

If readiness is not confirmed because no model is selected or an index is incomplete, open the Embeddings tab and configure your compute source.

#### Chapter and summary size

| Field | Effect and default value |
| --- | --- |
| Minimum chapter size / Maximum chapter size | Set the chapter size in tokens. The default minimum is 10,000 and the maximum is 16,000. Between those thresholds, a single confirmed jump of at least six in-world hours closes the chapter. A new day or a long journey can start a fresh chapter. Raising the minimum above the maximum also raises the maximum. |
| After close | Number of messages kept in normal context after a chapter closes before a summary is prepared (default 10). If the recent tail gets shorter, the latest finished summary returns to history and stays there until the message count reaches the threshold again; when set to 0, summaries are not brought back this way. |
| Chapter summary length | Target size of the detailed summary: 50 to 10,000 words, default 800 words. |
| Micro-summary length | Target length of the short summary, 150 words by default. The summary records what happened (“the old captain left town”). The continuity hook gives the storyteller an open thread (“the new captain is waiting at the gate”). |
| Lorebook entries | Caps the entries the model can propose in one pass, including new entries and updates. Range 0–10, default 5. Set it to 0 to turn off automatic updates. |

These settings apply globally to memory preparation, and the Reset button restores the section defaults. To manually recalculate or recompress an individual chapter, open that chat's Technical settings.

#### Core memory and Lorebook

| Setting | Purpose |
| --- | --- |
| Recent summaries | Number of recent permanent summaries kept in context. |
| World hooks | Number of short story-continuation hooks kept in context. |
| Entries per reply | Limits how many Lorebook entries can activate on a single turn. |
| Entry duration | Keep entries for a set number of messages or alongside the message that triggered them in recent history. |
| Global lorebook bonus | Boosts retention priority for global Lorebook entries over temporary candidates; adjust in small steps. |

These limits only control what enters a request and never delete entries from your books; if a needed entry is missing, check its trigger keywords and available budget.

#### Recalled messages and chapters

| Setting | Purpose and default value |
| --- | --- |
| Messages | Maximum recalled messages included in context; default 3. |
| Chapters | Maximum recalled chapters included in context; default 2. |
| Recall duration | Number of messages used to calculate freshness for recalled items; default 1. |
| Compress messages | Compresses recalled messages before adding them to the request; off by default. |

Archived messages participate in search once the index is ready and budget space is available. Use Quick test to check search behavior, and inspect the final selection for a specific chat in Prompt Preview or the Smart Context panel inside its settings.

#### Allocate the shared budget

Total sums the category shares. The app converts percentages into an approximate token allowance from the maximum context set in Chat Settings; Minimum recent chat reserves space for recent messages even when the other categories are full.

Auto mode gives unused space from one category to others, while Strict limits holds each category within its own quota. If the shares exceed 100%, limits scale down proportionally to fit the total budget. The Recalled history slider adjusts the combined history share while keeping the current ratio between chapters and messages.

| Category | Default share in Auto mode |
| --- | --- |
| Core memory | 40% |
| Chapter summaries | 16.83% |
| Recalled messages | 13.17% |
| Lorebooks | 30% |

When you increase one category's quota, remember that other categories get less room in the same model window.

#### Resetting and scope of settings

Each section has its own Reset button, and Reset All returns Smart Context settings to their defaults. These settings apply globally when building future requests; note your custom values before a full reset if you want to re-enter them manually.

Chapter states, background job queues, and resummarization for a specific conversation live in that chat's Technical settings, where you can refresh panel readings and inspect what entered the request.

<a name="section-compress-messages"></a>

## Compress messages

Open **Settings → Smart Context → Memory recall**. When semantic search recalls an old exchange, Compress messages includes the player’s full message and keeps paragraphs from the narrator’s reply that contain quoted text or text in ((double parentheses)). This leaves more room in the prompt for the current scene.

If the narrator’s reply is paired with the player’s message and has no such paragraphs, the full reply goes into the prompt. A recalled narrator reply with no player message and no such paragraphs is skipped.

This setting is off by default. The compressed version is used only in the prompt. You can still read the full messages in chat.

<a name="section-health"></a>

## Memory status

| Status | How to read it |
| --- | --- |
| Normal | Memory is working normally. |
| Degraded | Limits apply or a fallback path is active; open details. |
| Disabled | The module is turned off in settings. |

Even in the Normal state, retrieval may return nothing on a specific turn if no matching fragments are found.

<a name="section-earlier"></a>

## Earlier Player Lines

### Earlier Player Lines

Open **Settings → Smart Context → Earlier Player Lines**. The module is on by default.

This module brings back the player’s exact words from earlier in the story. It picks the most recent eligible lines first, up to the limit, then presents them in chronological order so the storyteller can follow how your decision changed. The count of ordinary recent messages is controlled by a separate setting. When you turn off Earlier Player Lines, adding earlier lines stops while your configured character limit stays saved.

#### Set the maximum length

The slider divides the limit range into 1,000 steps, and the number field beside it lets you type an exact character count. Collected earlier lines share the model's context window with memory and recent history, so check Prompt Preview after editing and lower the limit if other important blocks no longer fit.

#### Restore previous behavior

To leave earlier lines out of requests, turn the module off; to restore the default limit, click Reset in the Smart Context section. If expected lines do not show up while the module is on, check the remaining shared budget and Prompt Preview.

<a name="section-maintenance"></a>

## Rebuild and resummarize

### Memory maintenance

In Chat Settings → Memory, choose Rebuild or Resummarize on the target chapter. Starting either requires an open conversation, enabled memory features, and available background jobs; processing can affect chapter summaries and the dynamic Lorebook.

While a job runs, progress and stage estimates appear, followed by a final status when it finishes: completed, failed, or cancelled.

#### Read job progress

Watch the stage name, progress, and subtasks—the chain can include chapter rebuilding, summaries, Lorebook sync, and finalization. Cancel and Refresh buttons appear while the job runs. Cancelling does not roll back steps that have already finished, so check the resulting state.

Index repair runs separately with running, completed, failed, and cancelled states. Error or cancellation messages stay visible in the panel until your next action.

#### Recover after an error

Read the error message, refresh the state, and fix the cause of the failure before starting again. An index is considered ready only after the job completes successfully; keeping the panel open or having partial progress does not mark it ready.

> **Embeddings model is not ready**
>
> Check your embeddings model setup and the selected conversation—without them, indexing may be blocked.

<a name="section-extra-context-guide-chapters-context-guide-chapter-meaning"></a>

## A chapter groups a span of conversation

A chapter groups a span of chat history and links that message range to a detailed summary, a micro-summary, and a continuity hook. This lets older events enter the next request in compact form without resending the whole history.

An open chapter continues collecting messages, while a closed chapter waits for processing, holds a finished summary, or shows an error. The summary and the search index are built separately: summary text can be ready before its index entry appears.

For example, a mention of a missing key sits in an old chapter. The summary conveys the overall flow of the scene, while semantic search can pull up the original lines with details. If a character forgot the key, check the panel to see at which stage the fact fell out of context.

<a name="section-extra-context-guide-chapters-context-guide-chapter-sections"></a>

## What each panel section shows

| Section | What it shows | How to use it |
| --- | --- | --- |
| Permanent memory | Information selected to stay in persistent context. | Compare it against facts that should carry over between turns. |
| Volume archive | Details about earlier volumes and carried-over history. | Check the source and volume number if an event belongs to an earlier part of the story. |
| Open chapter | The current message range and, when a budget is known, how full it is. | The percentage shows how much of the chapter budget is used. |
| Pending chapters | Ranges queued for processing and retry details. | Check the last error message and next retry time. |
| Summarized chapters | Finished detailed and micro-summaries, the model used, and update time. | Expand a row and read the summary text before reprocessing. |
| Missing ranges and issues | Coverage gaps, empty or missing summaries, and overlapping ranges. | Run recovery on the affected span. |
| Retrieved chapters and messages | Materials selected for the assembled request. | Expand items to compare match scores and see why each one was included. |
| Dynamic Lorebook | State of dynamic book entries for the current chat. | Check entry creation, enabling, and request inclusion separately from one another. |
| Operations and tasks | Processing status, duration, timestamps, and errors. | Stage completion confirms the finished job status. |

Some sections appear only when data is available. If the search list is empty, a chapter has not been created yet, or loading the panel fails, the screen displays different states; on an error, troubleshoot it first—the chat itself stays intact in history.

<a name="section-extra-context-guide-chapters-context-guide-chapter-fields"></a>

## How to read an expanded chapter's fields

| Field | Meaning |
| --- | --- |
| Range | Boundaries of the conversation span covered by the chapter. |
| Model / Updated | The model that created the summary and the update date; changing the model later does not rewrite a finished chapter. |
| Summary / Summary tokens | The detailed summary and its token count. Check the text against the original events. |
| Micro-summary / Micro tokens | The short summary of the same chapter; it is shorter and may skip minor details. |
| Continuity hook | A short anchor phrase for smooth scene continuation. |
| Embedding present / missing / disabled | Search index entry state: ready (present), absent (missing), or indexing off/unconfigured (disabled, not configured). |
| Status and job state | Current state of the chapter and its linked background work: pending, running, or failed. |
| Last attempt / Next retry / Last error | Time of the last attempt, next retry, and failure message; this timer applies to memory processing while chat replies generate separately. |
| Open chapter fill | Current text volume relative to the chapter budget; shown when both values are known. |

<a name="section-extra-context-guide-chapters-context-guide-retrieval-fields"></a>

## Similarity and final ranking

Semantic reflects meaning similarity, while Score sets the final rating used to select and order snippets. Compare those numbers against the retrieved snippet text and the source that brought it into the request.

The Recent floor badge marks items included under the recent-messages rule regardless of semantic similarity, and Tokens shows the snippet size.

For example, a recent chapter about a walk stays in context due to recency, while an older chapter about a key enters by meaning. Expand both rows, check the text, then open Prompt Preview to see the final request.

<a name="section-extra-context-guide-chapters-context-guide-missing-fact"></a>

## Example: trace a forgotten fact

1. Open the technical panel for the exact conversation where the character forgot a detail.
2. Find the chapter covering that message range and read its summary.
3. If the fact is in the summary, check its index status and search results for the current turn.
4. Compare the selected items against what entered Prompt Preview and fit in the context budget.
5. Fix the failing stage: regenerate the summary, repair the index, adjust search thresholds, or resolve contradictions in text.

Sometimes a fact is already in the request, yet the model ignores it. In that case, check character card instructions, presets, and model behavior, changing only one condition at a time.

<a name="section-extra-context-guide-maintenance-context-guide-maintenance-purpose"></a>

## Pick the action that matches the failing stage

Four commands in the technical panel solve different tasks: Refresh reloads the current state, Resummarize prepares one chapter's summary again, Reindex updates its search entry, and Rebuild recalculates Smart Context for the entire conversation.

When a chapter lacks an index entry, update the index with Reindex. Resummarize fixes an inaccurate summary, Refresh clears stale panel readings, and a full rebuild reconstructs conversation memory after asking for confirmation.

<a name="section-extra-context-guide-maintenance-context-guide-maintenance-actions"></a>

## Action reference

| Action | Scope and result | When to use |
| --- | --- | --- |
| Refresh | Reloads the current state of the technical panel. | After making a change or waiting for a background job to finish, so you see current data. |
| Resummarize | Restarts summary preparation for a single chapter. | When summary text is empty, missing, or distorted events. |
| Restart pipeline / Retry on a chapter | Repeats processing for the selected message range. | When a chapter row shows a processing error and a retry button. |
| Reindex on a chapter | Creates or updates that chapter's search index entry. | When the summary is ready but the search entry is missing; requires configured Embeddings. |
| Action for a missing range | Creates a chapter for a skipped span of conversation. | When the panel detects an uncovered history gap and offers to close it. |
| Repair indexes in chat tools | Adds missing index entries for the current conversation only; other chats and your library stay untouched. | When search entries are missing in this chat alone. |
| Rebuild Smart Context | Recalculates chapters, top-level summaries, and indexes for this conversation, replacing the previous Smart Context. | When you need to completely rebuild memory for this specific chat; verify the scope before confirming. |
| Cancel | Requests stopping a running task. | When an operation needs to be aborted; wait for the final status—results already written remain saved. |

<a name="section-extra-context-guide-maintenance-context-guide-maintenance-progress"></a>

## Rebuilding includes follow-up stages

After the main Rebuild step, the app may continue refining summaries and syncing the dynamic lorebook. Statuses like Finalizing summaries and Finishing mean follow-up stages are still running; the pipeline completes only after they finish.

While a background job runs for a chapter or conversation, rerun buttons stay disabled. The indexing percentage shows the share of finished search entries out of scheduled tasks.

If an error occurs, check the model assigned for tools and summaries in settings, then retry the failed stage. Resummarization may call an external model, and closing the technical panel does not stop a job that has already started.

<a name="section-extra-context-guide-maintenance-context-guide-diagnostics-actions"></a>

## Download diagnostics

Download diagnostics exports a diagnostic file for the current chat to troubleshoot failures. To transfer a conversation or character, use chat or card export instead.

1. If the issue has already occurred, download diagnostics first.
2. Repeat the action that caused the failure if you need fresh details.
3. Save the new file along with a brief description of the step you took and the result you observed.

## See also

- [Context Pyramid](settings-context-pyramid.md)
- [Prompt Preview](prompt-preview.md)
- [Embeddings](embeddings.md)
- [Lorebooks](lorebooks.md)
