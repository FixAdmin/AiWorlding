# Chat and messages

Send messages, stop streaming replies, and manage individual turns in your conversation history.

<a name="section-what-is-chat"></a>

## Chat as history and workspace

A chat brings together your conversation with a character, the linked persona, generation settings, and world state. When you send a message, the app builds the prompt and streams the model's reply as it arrives.

Four core actions work on messages: Copy puts the text on your clipboard, Edit changes a line in place, Regenerate creates an alternative reply at the same turn, and Fork splits the conversation into an independent branch.

In long conversations, earlier messages may enter the prompt as compressed summaries. You can still scroll up to read older lines, though editing them may be locked to protect memory integrity.

<a name="section-header-strip"></a>

## Chat header

The top bar of an open chat on desktop. On the left are the back button to Gallery, Chat Settings, the character's name, and the conversation switcher. On the right are World Clock and Persona Switcher.

*Example: character Guildmaster, time 09:00, DAY 1, and persona Unknown.*

In the mobile web client, you can hide the chat header to free up reading space by swiping up directly on the header. To bring it back, tap the very top edge of the screen or swipe down from it. The hide gesture is ignored while a reply is streaming or while **Chat Settings** or the conversation switcher is open.

<a name="section-send"></a>

## Sending and generating

### Sending and stopping

1. Check the active profile and model in the header.
2. Type your message in the input box and add attachments or a persona skill if needed.
3. Click **Send**, or press Enter if send-on-Enter is enabled.

Your message is saved as a new turn in history, and the connected provider generates the reply. Image support and extra features depend on the model.

#### Stop the current response

While a reply is generating, the Send button turns into Stop. Click it to abort streaming: any text already received can remain as a partial reply, and any game changes applied before stopping stay saved in chat state.

While streaming is active, sending a new message and some toggles are locked. Wait for completion or stop the reply first.

#### Retry a request or generate a variant

| Action | When to use it | Result |
| --- | --- | --- |
| Retry | The previous send ended with an error. | Re-runs the failed request; check the profile, model, and error message before retrying. |
| Regenerate | You want a different version of the latest reply. | Generates another response variant in the same turn slot. |
| Send | You want to send your next line. | Appends a new user turn. |

Each new provider call may incur API charges. Generating a new response variant does not add another user message.

#### Continue the scene with an empty send

When the latest assistant reply is complete, there is a user line before it, the input box and attachments are empty, and continuation is enabled, clicking Send continues the scene.

The model is told to continue the story without adding a blank user message to history. If your own message is already the last item with no reply yet, recovery for an unfinished send runs instead.

> **When continuation does not trigger**
>
> If Send does not continue the scene, enter regular text, wait for the current stream to finish, or check your continuation settings. After an error, use Retry.

### Message composer

The input box grows as you type. Pressing Enter sends the message if that option is enabled in interface settings; Shift+Enter inserts a newline.

Drafts are tied to the current conversation: when you switch to another chat, your typed text stays in the previous thread.

#### Dictate your line

The Start voice input button sits on the right inside the main Gallery chat input box. Click it to dictate into the message field, then send the finished text with Send.

While recording, the button becomes Stop voice input, and during startup it shows Cancel voice input. Pressing Escape cancels dictation and leaves any already-recognized text in the box for editing.

Hold the button for 3 seconds to open Voice input language. Same as app uses the app language, or you can pick and save another supported app language.

This button appears only in main character chat and only over a secure address—it is hidden on plain local-network pages. Recognition is handled by your browser; if the microphone or language is unavailable, you will see a helpful message.

#### Pick a slash command

Start typing with a slash `/` to open the list of matching commands. Move through the suggestions with your keyboard and confirm your choice. To send plain text that starts with a slash, begin with `//`.

The menu shows commands allowed in the current chat and build; unrecognized commands will not run.

#### Trigger Prompt Router with $

Type `$` at the start of your message or after a space to open the Prompt Router route list. Pick a route to insert its short `$alias` tag, add your message after a space, and send.

For example, an enabled **Quiet Scene** route gives you the short alias `$quiet-scene`. Sending `$quiet-scene I carefully open the door.` attaches its instruction to that turn.

Both Prompt Router and the route itself must be enabled for it to trigger. The `$alias` tag remains visible in your message, while the app strips it before sending to the model and injects the selected instruction. If the alias is not found or the route is disabled, Router falls back to normal automatic selection. How long the instruction stays active depends on Instruction placement (Persistent / Sticky or Activation history).

[Route configuration, automatic selection, and instruction placement modes](prompt-router.md)

#### Attach a persona skill

When your current persona has ready skills (enabled and not on cooldown), press and hold the Send button to open the skill list. Pick a skill to arm it for the next turn. A clear button next to Send disarms the selected skill before sending.

A skill sends its prepared instruction alongside your line. You can inspect any game-state effects in the world state after the reply finishes.

<a name="section-actions"></a>

## Message menu

### Message actions

On wide screens, hover over a message or open its menu. On mobile, use the buttons in the message bottom menu. Which items appear depends on the message author, streaming state, and enabled features.

*Hover actions on desktop: Fork from here, Delete, and Edit.*

| Action | What it does |
| --- | --- |
| Copy displayed text | Copies the visible message text with its formatting applied. |
| Add as case | Saves the prompt as a Benchmark Lab case: a name is required, and choosing a dataset is optional. |

If an error card appears on a message, it may include a Copy diagnostics button. It copies details about the failure—review the text before sending it to support.

#### Delete a message

Deletion requires confirmation and erases the selected message along with every message after it. Before confirming, check which turn marks the start of what you are removing.

> **Deleting removes the rest of the conversation**
>
> Make sure you also want to remove the replies after the selected message. Branches apply their own deletion limits.

#### Why an action may be missing

Some menu items are hidden or disabled when they do not apply to the message role or state. For example, lines inside a finished chapter summary may be locked from editing.

<a name="section-remarks-and-notes"></a>

## Remarks and author notes

| What to write | Where you see it | What the model gets |
| --- | --- | --- |
| `/* Finish the biography */` | A note in a character card’s text field. | The game prompt leaves out the note. |
| `// He hides the letter.` | Hidden when reading the message, visible when editing it. | The line goes to the model with the message. |
| `{{// You can choose any role here.}}` | A hint for the player inside a roleplay message. | The model gets the surrounding text. |

Start a remark with `//` on its own line outside a code block. You can put up to three spaces before the slashes.

<a name="section-edit-lock"></a>

## Editing restrictions

Older messages that are already part of compressed memory chapters are locked from editing. A tooltip next to the message explains why it is locked.

<a name="section-continuation"></a>

## Continuing without a new message

An empty send (clicking Send with no text) continues the scene if the chat already contains a prior user message, the latest assistant reply has finished, nothing is currently generating, and no files are attached.

No blank user message is added to the chat history. If your own message is already the last entry without a reply, the unfinished-send retry flow runs instead.

<a name="section-switch"></a>

## Switching conversations

### Conversation Switcher

Open Conversation Switcher in the header to start a new conversation or pick an existing one. After switching, wait for the history to finish loading before sending messages.

Each chat keeps its own message history and world state, while shared settings in Chat Settings apply across conversations.

#### Rename a conversation

Click the rename button next to a thread in the list, enter a new name, and click Save (Cancel restores the previous one). If saving fails, an error appears and you can edit the name again. Renaming makes threads easier to find without changing their messages.

#### Delete a conversation

Select Delete and confirm. Deletion permanently removes the conversation from the list; a thread with child branches cannot be deleted the same way as a leaf branch.

> **Verify the chat name**
>
> Check the conversation name before confirming deletion. Cancel closes the dialog without deleting anything.

<a name="section-extra-chat-entry-what-it-is"></a>

## Messages, persona, and world state

Each conversation stores its own message history, selected persona, and world state—world time, items, and other values. You can keep several separate chats with the same character and switch between them. For example, opening another chat loads its messages and settings, while your typed draft stays with its own conversation.

<a name="section-extra-chat-entry-chat-header"></a>

## What is in the header

On the left are the back button, Chat Settings, and the conversation switcher. Clicking the character's name or avatar opens the character card with fields, Cancel, and Save (a loading indicator appears while the card loads). On the right are the persona switcher and a model badge showing the active profile and generation state. Desktop placement is shown in [Chat header](chat.md#section-header-strip).

Once world time is set in a conversation, the world clock appears in the header. Click it to inspect current time details; opening the clock does not advance time.

<a name="section-extra-chat-entry-chat-history"></a>

## How history loads

The message list loads in pages: the app displays the visible portion and fetches earlier messages as you scroll up. After switching chats, wait for loading to finish before sending or editing messages.

> **If the list fails to load**
>
> If no conversation exists yet, create a new chat from the switcher. If reading an existing history fails with an error, starting a new chat will not repair the old one.

<a name="section-extra-chat-entry-chat-scope"></a>

## What changes apply to

| Action | Scope |
| --- | --- |
| Selecting a persona | Only the currently open conversation. |
| Prompt, Generation, and Interface | Shared settings across all chats; Turn Time is saved per character. |
| Model profile | Connection used to generate replies; depends on your configured API profiles. |
| Opening the character card | Opens editing for that character's description, instructions, and greetings. |
| Scrolling and paging | Changes only which part of the history is currently in view. |

<a name="section-extra-chat-rendering-what-it-is"></a>

## Formatting, speakers, and reasoning panel

Messages display formatted text, color-coded speaker cues, a collapsible reasoning block, and token counters. This helps you follow the scene and see what context the model relied on.

<a name="section-extra-chat-rendering-formatted-text"></a>

## Formatting and code blocks

Messages support Markdown, code blocks, and XML roleplay markup with safe HTML sanitization. Copy copies the visible text; example commands shown inside message text do not trigger game actions.

<a name="section-extra-chat-rendering-speaker-cues"></a>

## Identify the speaker

Colored bars and Speaker Clarification cues help distinguish scene participants and are configured in Chat Settings → Interface. You can reset speaker colors for a chat without modifying message text. If a speaker name is missing or unrecognized in the markup, the cue is hidden or shows an unknown speaker.

<a name="section-extra-chat-rendering-reasoning-and-tokens"></a>

## Reasoning and token counters

The reasoning panel displays the saved thinking summary returned with a reply, if provided. During generation, Auto-Expand Thinking expands it automatically and collapses it once finished while leaving manual expansion available. Passing native thinking state into the next request is configured separately with the Reasoning Continuity slider in Generation (Off by default, provider-dependent).

The counter on a message shows the size of that single message, whereas Input Tokens in Prompt Preview counts the entire assembled prompt. Counter visibility is configured in Interface.

<a name="section-extra-chat-suggested-replies-what-it-is"></a>

## Quick options for your next reply

Suggested Replies offer short options for your next reply based on the character's latest message. Clicking one sends that phrase into the chat just like text you typed yourself.

<a name="section-extra-chat-suggested-replies-suggested-availability"></a>

## When suggestions appear

Up to three Suggested Replies appear below the finished active reply variant if the model returned suggestions for that version. While a reply is still loading or a message is sending, clicking suggestions is locked.

Switching to another response variant may show a different set of chips; the suggestions themselves do not change the assistant's reply text.

<a name="section-extra-chat-suggested-replies-choose-suggestion"></a>

## Send a selected option

Click a chip, tap it, or press 1, 2, or 3 on your keyboard. The text is sent as your normal reply and triggers the model's next response.

> **Text send only**
>
> Clicking a Suggested Reply sends that phrase to the chat; it does not accept quests or change world state on its own.

<a name="section-extra-chat-suggested-replies-suggested-unavailable"></a>

## If no chips appear

Suggestions appear only when the active finished reply includes them. If none appear, simply write your own line.

## See also

- [Chat Settings](chat-settings-frame.md)
- [Response variants](variants.md)
- [Attachments and media](attachments.md)
- [Conversation branching](branches.md)
