# Character AI Editor

Describe the edit you want in plain text. The AI editor updates character fields, displays changes, and shows its progress.

<a name="section-what-is-ai-editor"></a>

## What Character AI Editor does

Character AI Editor helps you adjust card fields with plain requests—for example, making a character's speech drier or fleshing out the meeting setting. It runs in a separate pane from roleplay chat and shows streaming output, tool calls, and affected fields.

Give the editor clear boundaries. A request to "improve everything" invites unnecessary rewrites, while "keep the biography intact and rewrite only Example Messages" produces a targeted edit.

Valid changes in Character AI Editor and Persona AI Editor apply straight to the card. Review opens a before-and-after diff, and Reject rolls back the latest unmodified AI edit.

<a name="section-open"></a>

## Open the editor

### AI Editor

Ask the editor to rewrite a description, refine Scenario, update greetings, instructions, metadata, or linked Lorebook entries. Context toggles control which materials the model sees, while permission to edit Lorebooks turns on separately.

#### Open the editor and prepare a profile

Open AI Editor from the selected character's panel and choose a profile under **API Profile** (grouped by provider and model with quick access to recent picks; switching profiles does not send a request). On narrow screens, extra settings live under **More**, and the context indicator helps track window fullness.

#### Monitor the session and changes

During a response, you see the reasoning stream and tool calls, and you can stop generation or send a follow-up. The **Changes** tab lists affected fields and Lorebooks; if a manual edit intersects with an AI action, **Review** opens the conflict resolution screen. If writing fails, **Retry Apply** repeats the save without calling the model again.

> **Edits apply immediately**
>
> Successful tool edits are written directly to the working card with no separate draft approval mode.

#### Review edits, undo, and exit

**Review Changes** opens the full before and after text, whereas cards in **Changes** show only a short snippet. **Reject** rolls back the latest AI edit as long as none of its fields were edited manually and no next message has been sent.

On exit, the editor saves the session chat and commits card changes; if a critical save fails, the window remains open. **Reset Session** (after a second confirmation click) clears the editor conversation history without rolling back saved card changes.

<a name="section-external-chat"></a>

## Edit a card in an external chat

In Full Edition, open **External chat** beside **Test** and choose **Copy workflow**. Paste it into the AI chat you use and ask for the change you want. If your assistant works with files, choose **Download workflow (.md)**.

Paste the returned JSON into the Character AI Editor input. For example, `{"format":"edits","edit":{"set":{"name":"Iona"}}}` renames the character to Iona. You can edit card text, greetings, linked Lorebooks and custom mechanics on AIWORLDING cards. Pasting saves valid edits immediately. Open **Review** to compare and undo them. If you changed the card in the app in the meantime, copy its current state back into the external chat.

<a name="section-apply"></a>

## How character edits are applied

> **Edits apply immediately**
>
> Valid Character AI Editor tool edits save directly to the card with no separate confirmation step. Review opens a comparison of the change already written.

*Changes tab in Character AI Editor: edits apply immediately (APPLIED), showing the -14/+38 token delta, Before/Applied lines, and Review Changes and Reject buttons.*

The figure shows the before-and-after diff view. The **Changes** list displays short edit cards, while **Review** reveals the full before and after text. The same comparison screen opens when restoring a version from history or inspecting Chub updates (for AIWORLDING cards, this includes restorable fields).

**Reject** undoes the latest unmodified AI edit until you manually edit that field or send a new message. **Retry Apply** repeats writing to disk if the previous save failed.

<a name="section-images"></a>

## Create portraits and greeting illustrations

In Full Edition, configure an image source in [Settings → Image generation](images.md#section-source), then ask Character AI Editor to draw a portrait. For example, “Show me three portraits of this character in a lantern-lit archive.” Previews appear in the editor chat as each image finishes.

Choose **Set as avatar** from the menu on the portrait you want. To illustrate the opening scene, ask the editor to add a finished image to the first greeting. You can find the images and their prompts again under **Generated** in [Prompt Vault](vault.md), including when you’ve closed the editor.

<a name="section-session"></a>

## Session status and closing

The editor shows streaming output, tool calls, errors, and modified fields. While generation is active, closing the window is blocked. When closing, both the card and editor session are saved; if saving fails, the window stays open with the error text.

<a name="section-persona-editor"></a>

## Edits in Persona AI Editor

Persona AI Editor also writes successful edits directly to the persona, and Reject lets you roll back the last change. See [Persona AI Editor and skills](personas.md#section-skills) for details.

<a name="section-aiw-card"></a>

## Tool Prompt on AIWORLDING cards

On an AIWORLDING card, the editor can update Tool Prompt and create, edit, enable, disable, or remove mechanics. For example, ask it to add a stamina resource and describe how the character feels when it runs low. The editor’s Changes and Review tools show the edits.

[Learn more about AIWORLDING card structure](aiworlding-cards.md).

<a name="section-extra-catalog-guide-character-ai-controls-catalog-guide-ai-editor-profile"></a>

## Profile, reasoning effort, and saved chats

| Control | Purpose |
| --- | --- |
| API Profile | Selects the provider and model for AI Editor only; sending messages requires a configured profile. |
| Reasoning Effort | Sets reasoning depth when supported by the selected profile and model. |
| Send / Stop | Sends a prompt to the editor or interrupts active generation. |
| Saved editor chat | Switches between recent editing sessions and a clean New chat. The current chat must save before switching; on error, use Retry saved chat. |

Switching to a saved chat restores the earlier conversation and **Changes** cards without calling the model again.

<a name="section-extra-catalog-guide-character-ai-controls-catalog-guide-ai-editor-context"></a>

## What materials the editor receives

| Toggle or field | What AI Editor sees |
| --- | --- |
| Use lorebooks in AI context | Sends the Lorebook entries linked to this character to the model. |
| Allow lorebook edits | Allows editor tools to edit linked entries (requires Use lorebooks in AI context to be on). |
| Reveal alternate greetings in AI context | Includes alternate greeting text in context alongside the primary greeting. |
| Share compacts between editor chats | Includes saved compaction summaries from other editor sessions for the same character. |
| Reference character | Adds another character from your library as a style sample; All first messages sends all of its greetings, and Clear removes the reference. |

The context indicator tracks window usage against a 200,000-token pressure threshold and estimates history including reasoning separately. As history nears 100,000 tokens, the editor starts automatic background compaction; if needed, you can run compaction manually with `/compact` on its own line with no attachments.

When the context window fills up, the editor temporarily removes Lorebooks from requests first, then alternate greetings. You can restore access to those sections in a new or lighter session with **Restore access** near the input box; the card and Lorebook data themselves are not lost.

<a name="section-extra-catalog-guide-character-ai-controls-catalog-guide-ai-editor-workspaces"></a>

## Chat, Changes, More, and Review tabs

| Section or action | How to use it |
| --- | --- |
| Chat | Dialogue history, tool steps, and Retry response, Resume, or Regenerate buttons on failed messages. |
| Changes | Short list of card and Lorebook edits already applied. |
| More | On narrow screens, groups context settings, saved chats, and helper panels. |
| Review Changes | Full-screen Before and Applied comparison by section; also available to resolve conflicts with your manual edits. |
| Retry Apply | Retries saving an already-generated edit after a save error without calling the model again. |
| Reject | Rolls back the most recent AI edit until its fields are edited manually or a new message is sent. |

<a name="section-extra-catalog-guide-character-ai-controls-catalog-guide-ai-editor-recovery"></a>

## Recovering from failures

If a write error happens when switching saved chats or closing, keep the editor open and use the retry save button. **Reset Session** clears only the conversation and working state of the AI Editor session itself, leaving already-applied card edits in place.

<a name="section-extra-catalog-guide-character-ai-rules-catalog-guide-ai-rule-controls"></a>

## Rules tab options and presets

| Control | Effect |
| --- | --- |
| AI temperature | Slider and number box setting reply randomness for AI Editor only, with no effect on regular chats. |
| Reasoning Continuity | Carries the model's native reasoning across turns for follow-up replies when supported by the provider. |
| Rules preset | Selects a collaboration rule set: No extra rules (baseline behavior), a read-only system preset, or a custom preset. Favorites are starred and pinned to the top. |
| Preset overlay | Persistent rule text stored on the selected custom preset. |
| New Preset / Delete | Creates your own rules preset or deletes the selected custom preset after confirmation; existing card edits stay intact. |
| Post History Instruction | Hidden guidance added to the editor request; autosaves separately and never enters the card text. |

If you exceed the character limit or autosave fails, a warning appears beside the field: shorten the text within the allowed length so changes save.

<a name="section-extra-catalog-guide-character-ai-rules-catalog-guide-ai-rule-examples"></a>

## Combining a preset with one-off guidance

If you want the editor to follow one style every time—such as writing tight descriptions without extra adjectives—create a custom **Rules preset** and write the rule in **Preset overlay**. For a temporary restriction across one or two edits, like "do not change greetings right now", use **Post History Instruction** or state the requirement directly in your message instead of modifying the permanent preset.

## See also

- [Character Card](characters.md)
- [AIWORLDING Cards](aiworlding-cards.md)
- [Personas](personas.md)
- [Connecting a Model](api.md)
