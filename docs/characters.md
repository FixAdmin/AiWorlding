# Character Card

A character card defines who you are talking to and the starting rules of the scene. Keep model instructions separate from notes meant for readers.

<a name="section-what-is-character"></a>

## What is a character card

A card sets your partner's personality and the opening frame of the scene. Name and Description establish who the character is. Scenario describes the setting of the meeting, System Prompt gives instructions for the model, and Greetings open the conversation. Creator Notes are for readers of the card; the model never sees them.

To shape natural dialogue without writing long rules, add samples in Example Messages. For a strict guildmaster, a single short pair of User and Character lines is enough to show a dry speech rhythm. You can pin an important sequence with the Always in context toggle.

The card gives you a solid foundation, while the final reply also depends on your chosen model, persona, chat history, and active instructions. When rules in different fields contradict each other, the character starts getting confused.

<a name="section-fields"></a>

## Core fields

### Character Card

The card stores the character's permanent baseline: description, scenario, system instructions, dialogue examples, and greetings. Conversations live separately as chats. When you edit card fields, future model requests update while already-sent messages stay untouched.

The token estimate in the panel shows ahead of time how much space in the model's context window the card sections will take.

#### What is in the panel

In view mode, you can expand the description, instruction extensions, scenario, system prompt, post-history instructions, example messages, and greetings. The edit button opens editing for those sections, while the avatar changes separately through media preview or replacement.

The **Edit metadata** button opens the **Character Metadata** dialog with **Name**, **Nickname**, **Author**, **Version**, **Tags** (comma-separated), and **Creator Notes**. While the card is read-only, metadata fields stay locked and become editable only in edit mode. The **Version** string stores an author tag such as `1.0.0` separately from AIWORLDING's built-in version history, so changing it does not create a new checkpoint in history.

**Example Messages** opens the **Example Messages Workspace**. Click **Add First Sequence** (or **Add Another Sequence** for another dialogue block) and build the scene with **+ Add User**, **+ Add Character**, and **+ Context Note**, corresponding to **User Message**, **Character Message**, and **Action / Narration**. Inside a sequence, drag lines to reorder them, click **Delete Sequence** to remove the whole block, and turn on **Always in context** to keep a sequence in the prompt even when normal examples are trimmed out of a long chat.

Markers like `<START>`, `{{user}}:`, and `{{char}}:` are only used as plain-text syntax when importing and exporting compatible cards (and if you paste text containing `<START>` into a line box, the editor splits it into separate sequences right away).

*Example Messages Workspace: User Message and Character Message bubbles, Always in context toggle, and + Add User, + Add Character, and + Context Note buttons.*

#### Autosave and closing

Changes save automatically as you edit. Before closing, the editor waits for the card, avatar, and session data to finish writing; if a critical save fails, the panel stays open with an error message.

**Reset Session** reverts the card and AI edits made during that edit session back to how they were when you entered edit mode. To prevent accidental resets, it takes a second click to confirm. **Create Fork** creates a separate copy of the card in Gallery, and deleting a card always asks for confirmation.

#### How fields participate in prompts

| Field | Role in prompt |
| --- | --- |
| Character description and extensions | Set the character's profile and extra structured instruction sections. |
| Scenario | Describes the current situation and circumstances of the meeting separately from personality. |
| System Prompt | Passes the card author's system instruction for this character. |
| Post-History Instructions | Inserted after the selected slice of chat history. |
| Example Messages | Demonstrates the desired tone and dialogue style; blocks marked Always in context are not trimmed alongside regular examples. |
| Creator Notes, Author, Version, and Tags | Help organize your library and document the card; never sent to the model. |

Prompt assembly order and shared toggles are covered in the [instructions guide](instructions.md).

<a name="section-editing"></a>

## Editing and saving

Open a card and click **Edit**. Fields save automatically; if saving fails, the error message stays on screen so you can see the problem. While AI generation is running on the card, exiting with a final save may be temporarily blocked.

If a save fails, leave the draft open, fix the cause of the error, and save again.

<a name="section-names"></a>

## Names in prompts

The `{{char}}` macro substitutes the character's name, and `{{user}}` substitutes your active persona's name in the current chat. Check any unfamiliar macros from imported cards against the final request in Prompt Preview.

<a name="section-history"></a>

## Version history

### Versions and Chub updates

Each saved entry in version history records the card's text, metadata, and avatar at a point in time and stays in the list even after a rollback. Autosave updates the working card incrementally and creates history entries at key checkpoints, while comparison shows differences before you apply a restore.

For cards imported via a Chub link, the app also checks for author updates. You inspect the changes in a review screen first before deciding whether to apply them. Substantive edits made on your computer stop automatic Chub prompts so your work is not overwritten.

#### Find and compare a version

Open the character's version history and click **Load older versions** if you need earlier entries. If the current card has edits not yet recorded in the latest saved version, the panel shows a separate warning.

**Compare with current** opens a full before-and-after comparison in the same interface as the AI editor review (for AIWORLDING cards, this also includes restorable card fields). Linked Lorebooks and chat conversations are not saved in version history, so use export when transferring a project.

#### Restore a selected version

1. Compare the past version with the current card via Compare with current.
2. The confirmation dialog shows the selected entry's date and reminds you that newer versions remain in history.
3. Confirm the restore and wait for saving to finish.

If the working card changed since the latest checkpoint, the app automatically saves its current state as a separate version before restoring. Restoring appends a new entry to the list and does not erase previous ones. If the card changed after you opened the comparison, refresh the comparison before confirming.

#### How automatic Chub checks work

The first time you open Gallery in a session, the app checks up to 50 tracked Chub or CharacterHub cards online; any remaining cards are picked up in later sessions without running a continuous background polling timer.

The update prompt appears only on the main Gallery screen and waits until you close any open chat, card editor, import modal, or settings screen. Checks track real changes to text and author metadata; rising popularity counters do not trigger notifications. Swapping only an image at the exact same URL may pass without notification.

#### Which cards receive updates

- New cards imported from a supported Chub or CharacterHub URL.
- Cards from older builds before this feature existed, file imports, other websites, and card copies are not tracked.
- Re-importing by URL with Update selected turns tracking back on for that card while overwriting its current content with the author's data.

You cannot tell tracking status from a URL in card details alone, and there is no manual button in the interface to connect older cards.

#### How local edits are protected

As soon as you edit card fields manually or via AI Editor, replace the avatar, edit, detach, or replace the Lorebook created during import, or restore another version from history, Chub tracking turns off. From then on, no new update prompts arrive for that card.

Toggling favorites, pinning, saving with no changes, and translating greetings do not reset tracking. Manually changing text back to the original does not turn tracking back on.

> **Review changes shows the full diff**
>
> In the update review, you cannot selectively merge individual fields with your edits: local changes are protected by stopping tracking instead.

#### Review and confirm updates

| Action | Result |
| --- | --- |
| Review changes | Opens a line-by-line comparison of all changed sections and lets you confirm updating the reviewed revisions. |
| Update all | Runs updates for every listed card. Re-checks the source before writing, so it may pull an even newer author edit. |
| Later | Postpones the notice for 48 hours before the prompt returns to Gallery. |

Closing the prompt works the same as clicking **Later**, while closing **Review changes** leaves cards untouched. If the author publishes another revision during your review, the outdated comparison is skipped and prepared again.

#### What changes and what stays

Once confirmed, author data updates: card fields, greetings, supported extensions, avatar, and the embedded Lorebook (if that Lorebook is already attached to another character, the update saves a separate copy so other characters are unaffected).

All of your chats, favorites, pins, and manually added links to other Lorebooks are preserved. If the author did not touch the source greeting, its translation stays current; if the original changed, the previous translation is marked outdated without automatically re-running.

#### Background updates, cancellation, and errors

Once started, the window closes and cards update sequentially in the background. You can cancel from the progress notification at any time, and cards that have already finished keep their updates.

If some cards fail to update, the notice names them, shows a support code, and offers to retry the remaining ones while keeping previous data. Errors during silent background checks do not pop up separate windows. After two consecutive responses from the source stating that a card was deleted or unavailable, tracking stops, while the local character and its chats remain intact.

<a name="section-aiw-copy"></a>

## AIWORLDING Card

You can copy a standard character into the extended AIWORLDING format. This copy carries its own mechanics, state template, and model guidance without altering the original card or its old chats. Read more in [AIWORLDING Cards](aiworlding-cards.md).

<a name="section-narrator-preset"></a>

## Character narrator preset

**Narrator Preset** pins one of your Narrative Director presets to the character for all of its new chats and marks it as Default for new chats of this character. When a preset is selected, its name appears on the compact card. Choosing Use current/global preset keeps the global setting, and **Clear** resets the selection.

You do not edit the preset text inside the card itself: edit it in the Scenario Presets library, and the card picks up the updated version right away. When importing a card, an embedded preset is added to your custom presets and linked to that character.

<a name="section-extra-catalog-guide-character-fields-catalog-guide-character-field-effects"></a>

## Differences between card fields

| Field | Purpose and behavior |
| --- | --- |
| Name and Nickname | Required display name and optional nickname for `{{char}}` substitution; editing affects future requests only. |
| Description | Permanent biography, appearance, and stable facts that hold true in every scene. |
| Personality | Separate block for temperament and speech style: for example, Description holds an archivist's city lore while Personality sets a pedantic tone. |
| Scenario | Current circumstances of the meeting: change it when scenes shift without rewriting the entire character profile. |
| First Message | Opening line for new chats; previously opened conversations keep their earlier opening. |
| Example Messages | Visual sequences with User Message, Character Message, and Action / Narration roles; stored as text separated by `<START>` on V2 import and export. |
| System Prompt | Author's system instruction specific to this character. |
| Extensions | Extra structured card sections included in requests according to their type's rules. |
| Post-History Instructions | Instruction inserted after the selected history slice for stronger influence on the next reply. |
| Tags | Comma-separated labels for filtering in Gallery; excluded from the model prompt and card token count. |

The card token counter totals only prompt text sections: **Creator Notes**, tags, media files, and attached Lorebooks are excluded from this count.

<a name="section-extra-catalog-guide-character-fields-catalog-guide-character-examples"></a>

## Sequences in Example Messages

Click **Add First Sequence** (or **Add Another Sequence** for a new exchange), then add steps with **+ Add User**, **+ Add Character**, and **+ Context Note**. Drag individual lines inside a block to shape the scene's rhythm; click the remove icon to delete one line, or click **Delete Sequence** to erase the whole block.

Turning on **Always in context** for a sequence keeps it in every request even after a long chat starts trimming regular dialogue examples. If you paste text containing `<START>` into a line box, the editor automatically splits it into separate sequences.

<a name="section-extra-catalog-guide-character-fields-catalog-guide-character-save"></a>

## Editing and reverting to past versions

1. Open the character and turn on Edit mode.
2. Make edits in text fields or example sequences; keep Name non-empty.
3. If saving fails, the editor stays open and displays the reason for the error.
4. Use built-in version history to roll back to an earlier state of the card.

## See also

- [Greetings and Translations](greetings.md)
- [Character AI Editor](character-ai.md)
- [AIWORLDING Cards](aiworlding-cards.md)
- [Instructions and presets](instructions.md)
