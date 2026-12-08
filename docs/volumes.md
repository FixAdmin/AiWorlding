# Conversation Volumes

Conversation Volume Rollover archives the current volume and starts a new chat with carried-over state.

<a name="section-what-is-volume"></a>

## What a conversation volume is

A volume packages a major stage of a long story as its own chat. Conversation Volume Rollover archives the previous conversation and creates the next volume with a summary, an opening scene, and carried-over state.

Use this when one chapter of an adventure ends and you want to move to the next with a clean starting point. Unlike branching from the middle of a chat, a new volume moves the story forward past the end of the previous stage.

For example, once your characters reach a new city, the old volume keeps the journey there while the new volume opens at the city gates. Check the summary and carried-over values before your first turn in the new volume.

<a name="section-start"></a>

## Start a rollover

### New volume (Volume Rollover)

Select **Continue in new volume** in the Conversation Switcher. The app estimates the current chat and opens a confirmation dialog where you can assign a dedicated model profile for background stages and set a direction for the next volume.

To start a rollover, you need an open conversation, a working model profile, and available background services. The button is hidden or disabled if the feature is turned off in settings or another background job is already running.

*Continue in a new volume? dialog with token estimate and profile selector, and the active Creating new volume (Step 2 of 6) job card in Chats.*

#### Track the background job

After you start, the app analyzes the source chat, updates the combined volume summary, writes the title and opening message for the new part, and carries over state. You can watch each stage in the job row, read errors, cancel the task, or copy diagnostics.

Job statuses are Queued, running, failed, cancelled, or completed. If an error occurs, the source conversation stays unchanged. Read the failure message before trying again. You can remove a completed or cancelled job row from the list.

#### What carries over to the new chat

| What appears in the new volume | How it works |
| --- | --- |
| Opening message of the volume | Generated fresh as the start of the next part of the story. |
| Combined summary of prior volumes | Keeps a concise summary of the whole series as permanent context in the new chat. |
| Current state | When those modules are enabled, carries over your persona, chat settings, dynamic Lorebook, active arc, and mechanics state. |
| Archived copy of past messages and chapters | Used by memory search without appearing in the new chat feed; later edits to the old chat do not change this copy. |

> **How a volume differs from a branch**
>
> A new volume starts a chat from a fresh opening and archives the earlier history, while a branch keeps messages up to the fork point visible. Edits in the old chat do not change the new volume's archive.

#### Continue the series

Once the rollover finishes, the new independent chat opens while the old one stays in your list as a completed volume. Rolling over into a third volume later builds on the canon and archive of the second.

Rebuilding Smart Context in Memory updates memory inside one chat; use a volume rollover when you are ready to start the next part of the series.

<a name="section-archive"></a>

## Archive and new conversation

The previous volume is saved in the archive while the new chat starts with the prepared summary, an opening scene, and your up-to-date world, plot, and mechanics state.

<a name="section-job"></a>

## Progress and cancellation

The rollover runs in several background steps. Track its progress and cancel the task if needed; check the final state before starting another rollover.

<a name="section-prerequisites"></a>

## Requirements

This feature is enabled by default. You need a working API profile with an available model to generate the summary and opening scene.

## See also

- [Conversation branching](branches.md)
- [Smart Context](smart-context.md)
- [Connecting a Model](api.md)
