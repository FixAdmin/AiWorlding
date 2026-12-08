# AIWORLDING Cards

An AIWORLDING card combines a character profile, model guidance, custom mechanics, and a state template in one object.

<a name="section-what-is-aiworlding-card"></a>

## What an AIWORLDING card stores

An AIWORLDING card carries its gameplay rules alongside the character profile: Tool Prompt guidance, Tool Name, card-level Start Correction, Custom Mechanics definitions, and a State template. It is created as an independent copy of a standard card, so the original and its chats remain untouched.

This helps when a scenario needs to work out of the box with its own counters and items. A new conversation with that copy picks up its mechanics without affecting your shared library or other cards.

For example, a standard guide uses mechanics from global settings, while an AIWORLDING copy tracks its own inventory and stats. You can leave Tool Prompt empty: then no extra guidance is added to requests.

<a name="section-create-copy"></a>

## Create an independent copy

1. Open a standard character card.
2. Click the three-dots button (More actions).
3. Choose **Create AIWORLDING copy** and wait for confirmation.

This command creates a new standalone card with no conversations. The original character and all of its chats stay in place; clicking again makes another copy.

**Create Fork** in the same menu clones a standard card, while **Create AIWORLDING copy** converts the copy into the AIWORLDING format.

During conversion, text from Extensions is appended to the end of the character profile after a blank line with headings preserved so nothing is lost or duplicated. Post-History Instructions remains separate. If Extensions ends up empty, it is hidden on the copy.

On a new copy, Tool Prompt, this card's Start Correction, and State template remain empty and do not fill in from your global presets. The Narrator Preset carries over from the original if one was assigned.

<a name="section-author-fields"></a>

## Fields exclusive to this card

Open the copy and switch to **Edit**. Author sections unique to this card appear alongside standard fields.

| Field | Purpose |
| --- | --- |
| Tool Prompt | Model guidance sent along with requests. Leaving this field empty (or whitespace only) disables the guidance across chat, Test, and Prompt Preview; your personal Tool Prompt does not replace it. |
| Tool Name | Heading shown in the Tool Prompt editor. Can be left empty. If you set a name, use 1 to 64 Latin letters, digits, hyphens, or underscores. |
| Start Correction | This card's hidden instruction for the model's very first reply. The greeting does not consume it; Regenerate on the first reply triggers it again. Branches take inherited history into account. |
| Custom Mechanics | Mechanics marked This character. Definitions of all six types are stored inside this card and do not touch the global library or other characters. |
| State template | Opened from Custom Mechanics. Assembles live values of the card's mechanics in place of `{mechanics_state}`; the template itself does not alter numbers. |
| State Update | Shows the model state changes beside the turns they belong to. [How State Update works](aiworlding-cards.md#section-state-update). |

Current state enters the prompt wherever an anchor such as `{mechanics_state}` appears in card text. Write XML command format into any card field that goes to the model. [Where and how to show command syntax to the model](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

> **Two separate Start Correction fields**
>
> Start Correction on an AIWORLDING card belongs to this card only and triggers before the first generated reply. Start Correction in Chat Settings sets global chat guidance and can target the first turn or every player turn.

Tool Prompt is passed to the model as text guidance and is never run by the app as a tool call. If the model tries to invoke it as a function, the reply is not saved as successful; when the connection is incompatible, an error stays on screen.

<a name="section-state-update"></a>

## State Update

Open **Edit → State Update** on an AIWORLDING card. Use anchors to show the model the values tracked by your game mechanics. If your character uses a potion, the updated count appears in the prompt just before the player’s next message.

A new record appears when the resulting text changes. Older records stay beside their turns while those turns are in recent history. Once the turn with the latest version leaves that window, the model gets the current state before recent history.

<a name="section-play"></a>

## How the card runs in chat

A new chat with an AIWORLDING card reads its guidance, mechanics, and state template right away. Older chats on a standard character do not convert to this format automatically.

Personas, Lorebooks, Prompt Router, Context Pyramid, and summaries connect as usual: the card has no separate Prompt Router or Context Pyramid editors.

If a mechanic key matches between the card and your global library, the card's definition takes priority (even if it is disabled on the card). All other keys from the library keep working as before.

If mechanic or template fields have validation errors, the editor lists them directly. You can save the card as a draft so you do not lose your text: running chats keep their previous working state, while Test and prompt building ignore the draft until errors are fixed.

<a name="section-test-chat"></a>

## Test the card in Test

1. Open the card in edit mode.
2. Next to AI Editor, click **Test**.
3. In the Opening list, choose the greeting you want to test the scene from.
4. Send a test message and inspect the reply. To start the check over, click Reset Test chat.

Test opens an isolated sandbox. It stays out of the regular chat list and does not touch your saved games, card definitions, or global library.

After confirmation, **Reset Test chat** clears the sandbox conversation and draft. Deleting an individual line removes it from Test only. You cannot switch greetings while generation is in progress.

Test follows the same rules as regular chat: an empty Tool Prompt disables that guidance. Character AI Editor on an AIWORLDING card can edit Tool Prompt text, while Tool Name, State template, and mechanic definitions must be edited manually.

<a name="section-transfer"></a>

## Export and import by file

An AIWORLDING card exports in two formats: **AIWORLDING card (.aiwcard)** and **AIWORLDING JSON (.json)**. You cannot save it in Character Card V2 format.

An `.aiwcard` file packs all texts, greetings, mechanics, state template, linked Lorebooks, and embedded media. A `.json` file transfers the same texts, mechanics, template, and Lorebook links while leaving media files on the original computer.

Importing either file creates a new character without conversations, editor sessions, API keys, or personal presets.

Standard cards export as PNG (AIW), V2 PNG, or V2 JSON. [All transfer formats](import-export.md).

## See also

- [Character Card](characters.md)
- [Character AI Editor](character-ai.md)
- [Game Mechanics](mechanics.md)
- [Import and Export](import-export.md)
