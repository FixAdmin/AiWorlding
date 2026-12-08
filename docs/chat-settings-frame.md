# Chat Settings

The settings panel is split into Prompt, Memory, and Systems on the left, and Generation and Interface on the right.

<a name="section-what-it-is"></a>

## Two columns of Chat Settings and setting scope

In Chat Settings, you configure model instructions, reply parameters, and reading options, and inspect memory and game systems. Prompt, Generation, and Interface apply globally across all chats in the app. Memory and Systems toggles apply to the open conversation, while Turn Time is saved per character.

*On wide screens, Chat Context sits on the left and Generation Settings on the right.*

For example, changing Temperature or Speaker Clarification affects every conversation, while Narrative Director toggles affect only the current chat.

<a name="section-settings-family-map"></a>

## Find a settings section

| Section | What lives here |
| --- | --- |
| Prompt | Start Correction, Global Instructions, Prompt Router, and the assembled prompt. [Open Prompt section](instructions.md#section-character) |
| Memory | Context health, active Lorebook entries, and summary and index maintenance. [Open Memory section](chat-settings-frame.md#section-extra-chat-settings-memory-what-it-is) |
| Systems | Game mechanics state, Runtime Notes, and the Narrative Director panel. [Open Systems section](chat-settings-frame.md#section-extra-chat-settings-systems-what-it-is) |
| Generation | Profile and reply parameters, reasoning, Current turn template, image guidance, and Suggested replies. [Open Generation section](chat-settings-frame.md#section-extra-chat-settings-generation-what-it-is) |
| Interface | Counters, speaker cues, scrolling, video, and chat appearance. [Open Interface section](appearance.md#section-chat) |

Settings that apply only to the current conversation (such as Enabled for this chat in Narrative Director) are marked directly inside their block.

<a name="section-open-navigate"></a>

## Open a section

Open Chat Settings from the header and jump to a block using the panel contents. On wide screens, both columns appear side by side; on narrow screens, the top toggle switches between Chat Context and Generation Settings.

Close the panel with the close button. While a reply is streaming or a save is still in progress, some buttons may be temporarily disabled.

<a name="section-save-reset"></a>

## Saving and resetting

Most settings save automatically. If a setting fails to save, an error appears next to the field or in a panel notice; read it before closing the window.

Restore Defaults in the right column returns shared chat settings (Prompt, Generation, and Interface) to their original values. It does not reset API profiles, module settings, or character data.

> **Check the setting scope**
>
> Changes to an API profile or the shared Prompt Router affect multiple chats at once. Check the scope in the relevant section description before editing.

<a name="section-extra-chat-settings-memory-what-it-is"></a>

## Memory status and context budget

Memory shows which details from long chats and knowledge books enter the model's context. It collects Smart Context health, activated Lorebook entries, and chapter summaries. For example, an old line can remain in chat history without entering the request, while a matching Lorebook entry enters context automatically. You can always verify the exact assembled request in Prompt Preview.

<a name="section-extra-chat-settings-memory-health-budget"></a>

## Read status and budget

The Memory summary shows Normal, Degraded, or Disabled status, the Issues count, and Smart Context size in tokens. If the model does not support built-in tools or tool calls are restricted, a note appears alongside it. The count of active Semantic Lorebooks entries is displayed when any are active.

Open Context Breakdown to inspect the prompt composition and token budget distribution for this conversation.

<a name="section-extra-chat-settings-memory-lorebook-retrieval"></a>

## Inspect Lorebook and retrieved entries

Semantic Lorebooks lists triggered entries, their source lorebooks, activation reasons, semantic match scores, priorities, and remaining turns. Context Breakdown and Smart Context Snapshot show selected chunks, index state, and issues such as missing or stale embeddings.

Refresh updates the panel data. Chapter buttons run re-indexing, Resummarize rebuilds a summary, and Materialize chapter creates a missing chapter across an uncovered span of chat history. Buttons stay locked while a job is running; after a failure, the error text stays visible in the panel.

<a name="section-extra-chat-settings-memory-dynamic-lorebook-entry"></a>

## Open Dynamic Chat Lorebook

The button in Semantic Lorebooks opens the Dynamic Chat Lorebook panel for the current conversation with Entries and Logs tabs, search, refresh, revert, edit, and delete controls. In Full, Lorebook entries in Smart Context controls automatic updates after a chapter summary.

Regular Lorebooks work independently and stay active even when Dynamic Chat Lorebook is turned off.

<a name="section-extra-chat-settings-systems-what-it-is"></a>

## Game mechanics and scene planning

Systems brings together game state and story planning for the open chat. Narrative Director builds the arc and directs the scene, while Mechanics Console shows already applied values for time, items, quests, and custom mechanics.

<a name="section-extra-chat-settings-systems-mechanics-snapshot"></a>

## Read mechanics state

Mechanics Console displays the current state of this conversation: Inventory item names and quantities, active Quests with pending reward counts and descriptions, and custom mechanics (including Counter, Resource, Progression, Status markers, Collection, and Task tracker). Remove items and built-in quests in Persona Switcher; here in the Console, you can reset a custom mechanic's state or delete an individual entry.

Data refreshes when you open Systems for the selected chat. If no conversation is open, the panel prompts you to open one; if reading fails, it shows an error. There is no single master switch for all mechanics here. Each system is enabled in its own settings.

<a name="section-extra-chat-settings-systems-narrative-entry"></a>

## Open Narrative Director

The Narrative Director panel in Systems shows the selected preset and active arc. By default, the global feature, Enabled for this chat, and Auto Plan are turned on; planning requires a configured model profile. The Suggested replies instruction is configured separately in Generation.

Read the [Narrative Director guide](narrative.md#section-arc) for details on working with arcs and directives.

<a name="section-extra-chat-settings-systems-mechanics-console-entry"></a>

## Open Mechanics Console

Beyond inventory and quests, Mechanics Console shows temporary Runtime Notes with their text and remaining duration, plus any custom mechanics whose keys are included in the current request. Empty sections stay hidden.

See [world state](mechanics.md#section-time), [authoring Custom Mechanics](mechanics-custom-authoring.md), and the [Mechanics Console breakdown](mechanics-state-console.md).

<a name="section-extra-chat-settings-generation-what-it-is"></a>

## Model selection and reply parameters

In Generation, you choose a profile and model, set Context Budget, and adjust randomness controls such as Temperature and Top P. There is no separate Response Length limit in ordinary chat: the app does not carve out part of the budget for reply length, so the model and provider determine reply size.

<a name="section-extra-chat-settings-generation-generation-controls-map"></a>

## Controls inside Parameters

At the top of Parameters sit the switches and editors for Image generation, Suggested replies, and Turn Corrections. Below them are Context Budget and token sampling controls, followed by Turn Time, Thinking Mode, Reasoning Continuity, Current turn template, and Auto-Expand Thinking.

The pencil icon next to Image generation or Suggested replies opens that module's instruction editor, while the toggle on the right controls whether it is added to the request. The question-mark icon next to a numeric setting or Thinking Mode opens the Parameter Guide with help and examples without changing your current values. For time details, see [Turn Time and clock fallbacks](mechanics-time.md#section-mechanics-time-fallbacks).

<a name="section-extra-chat-settings-generation-profile-model"></a>

## Choose a profile and model

In Model Configuration, you set the profile and model used for replies. Background tasks have their own profile pickers, where Use global profile fallback uses the main profile. Selecting a profile displays its provider and endpoint; when the list is empty, the picker is disabled.

The model field lets you pick another model on top of the profile, or leave it blank to use the profile's default model. When token counting is on, the active tokenizer model appears alongside it. API keys are configured in the global API section.

<a name="section-extra-chat-settings-generation-generation-limits"></a>

## Configure length and sampling

| Field | Range and effect |
| --- | --- |
| Context Budget | From 2,048 to 1,000,000 tokens in steps of 1,024 (default 8,192). Moving the slider updates the budget estimate immediately; no reply-length reserve is subtracted. |
| Temperature | From 0 to 2 in steps of 0.01. Sets variation and unexpectedness in phrasing. |
| Top P | From 0 to 1 in steps of 0.01 (default 1). Narrows the pool of likely tokens during generation. |
| Presence Penalty | From −2 to 2 in steps of 0.1 (default 0). Discourages the model from returning to already mentioned topics. |
| Frequency Penalty | From −2 to 2 in steps of 0.1 (default 0). Reduces verbatim word repetition. |
| Turn Time | From 0 to 60 in-world minutes in steps of 1 minute (shown when a character is in the chat). Sets the fallback clock step for an ordinary reply with no XML time command. Saved on the character, while each chat keeps its own world clock. |

Some providers and models ignore unsupported parameters. Presence Penalty and Frequency Penalty appear only where the connection can send them: on the Responses route these rows are hidden, though saved numbers are preserved and return when you switch connections. If the route check fails, the rows also hide and an error with a code appears nearby.

<a name="section-extra-chat-settings-generation-context-budget-indicator"></a>

## What the Context Budget percentage shows

From the total Context Budget, the app subtracts only the thinking reserve when that mode is active; the remaining tokens go to instructions, chat history, and memory. The percentage beside it shows how full that remaining space is. For example, with a Context Budget of 16,384 and a thinking reserve of 1,024, 15,360 tokens remain for context, so a 7,680-token input prompt shows 50%.

A larger thinking reserve leaves less room for conversation within the same Context Budget. The indicator caps at 100%, so check Prompt Preview for any exact overrun.

<a name="section-extra-chat-settings-generation-thinking-mode"></a>

## Thinking Mode: Off, Adaptive, and Budget

Thinking Mode allocates tokens for internal reasoning before the model answers. This helps in complex scenes, though it increases wait time and uses part of your Context Budget.

| Mode | How the reserve is allocated |
| --- | --- |
| Off | No separate reserve is set; reasoning depends on the model and provider settings. |
| Adaptive | Allocates the app's standard 1,024-token reserve. |
| Budget | You set Max Thinking Tokens manually: from 1,024 to 8,192 tokens in steps of 256 (default 1,024). |

After raising the reserve, check your remaining context budget. Auto-Expand Thinking affects display only: it expands the reasoning block while a reply is streaming without changing how much thinking the model uses.

<a name="section-extra-chat-settings-generation-reasoning-carryover-anchor"></a>

## Carry over reasoning and wrap your turn

The Reasoning Continuity slider has three positions: Off (default, no native reasoning is sent in the next request), Last N (sends reasoning from the latest N replies, starting at 1), and All (sends all reasoning from recent history). A warning about increased token use appears next to All. The request carries the native reasoning state of the chosen reply variant rather than a summary from the thought panel; invalid values of N are not saved. Support depends on the model and provider.

Current turn template wraps the text of the message you send in the model request. Clicking the pencil opens the editor even while the toggle is off. The template must contain exactly one `{user_input}` marker; you can add your own tags or notes around it. The template does not alter chat history or tag paragraphs. On-screen line styling is configured separately through Speaker Clarification in Interface; see [Speaker Tags](chat-speaker-tags.md).

<a name="section-extra-chat-settings-generation-generation-modules"></a>

## Prompts for individual modules

| Control | Effect and scope |
| --- | --- |
| Image generation | The switch adds instructions for image generation. Inside the editor, you can change the instruction text, cooldown in turns, image source, and Prompt Writer preset, toggle Use prompt writer (on by default), or reset the text to default. Edits save automatically; empty text and negative or fractional cooldown values are not saved. |
| Suggested replies | Global switch and instruction editor. When enabled, asks the model to suggest next replies only in XML-runtime chat mode. Off by default; turning it off does not remove suggestions already created under past replies. |
| Turn Corrections | Global switch enabled by default across all chats; the pencil opens the module list. Dialogue formatting (on by default) attaches a one-time hidden correction to your next turn if a reply has at least two direct-speech formatting violations. User phrase repetition (off by default) triggers when a reply repeats three or more consecutive words verbatim from your previous line with the same punctuation (differing whitespace still matches, while changed punctuation does not). You can turn off all modules; while the main switch is off, no corrections are added. The third module, Phrase blacklist, is described below. |

<a name="section-extra-chat-settings-generation-phrase-blacklist"></a>

## Phrase blacklist

Phrase blacklist is the third module inside Turn Corrections (off by default, with an empty list). Clicking the pencil opens the Phrases (one per line) editor, where each non-empty line defines one phrase and the header displays the count. You can edit the list at any time, though corrections are added only when both Turn Corrections and this module are enabled.

The app matches an exact word sequence while ignoring letter case, extra spaces, and punctuation between words: for example, "You know what's funny" and "You know, what's funny" match as the same phrase. Partial words, synonyms, and phrases with extra words inserted inside do not count.

When nothing matches, the list is omitted from the request. If a phrase triggers, a one-time hidden correction listing the matched phrases and the full list is attached to your next turn. Your visible message text and the already finished reply stay unchanged, and the correction is not copied into subsequent turns.

By default, the list holds up to 32 phrases, up to 400 characters per line, and up to 4,000 characters total; if exceeded, the editor shows an error without truncating your text. Editing the list applies to future replies and does not change older corrections. In the Demo, Turn Corrections is off, so Phrase blacklist does not run there.

## See also

- [Chat and messages](chat.md)
- [Appearance](appearance.md)
