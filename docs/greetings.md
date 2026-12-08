# Greetings and Translations

Primary and alternate greetings set the opening options for a scene. Translations are stored alongside the originals.

<a name="section-what-is-greeting"></a>

## Greetings as scene openings

A greeting opens the conversation with the character's first message: it sets the location, voice, and a hook for your reply. Alternate greetings give a single card multiple different openings without creating duplicates.

For example, the same guide can meet you at a busy train station or on a mountain trail in the rain. Editing greetings in the library affects new chats and does not overwrite an already-open conversation.

A translation is stored next to its source greeting. If you edit the original text or reorder slots, check that each translation still matches its opening.

<a name="section-greeting-list"></a>

## Primary and alternate greetings

Edit openings directly on the card. The first greeting (position 1) opens new chats by default, while the rest keep your set order.

Before your first line in a new chat, the [Greeting Selector](variants.md#section-regenerate) appears so you can choose any starting slot. Editing text or slot order on the card never overwrites a greeting already open in an existing chat.

*Before the first reply, Greeting Selector lists available greetings. Slot 1 is selected.*

<a name="section-translate"></a>

## Editing greetings and translating

### Greetings

The primary greeting opens the scene in a new conversation, while alternate slots let you prepare several openings for one card—for instance, a brief introduction and a scene already in motion. Translations are kept alongside the original lines so you can switch languages without losing the source text.

#### Create and reorder options

In the greetings section, you can edit the primary line, add alternate slots, or delete extra ones. When there are two or more slots, each gets a **Change position** menu to move it to position 1 through N; drag-and-drop is not used here.

Position 1 always becomes the primary greeting for new chats. Slots with identical text stay separate entries, and changing slot order does not overwrite the greeting in an existing single-message chat. Editing text or order marks the linked translation as outdated so you do not confuse it with a fresh revision; the original text stays stored separately.

#### Translate one greeting or all of them

1. Pick the target language under Translation Preset.
2. In Selected Profile, choose a model profile or keep your current active profile.
3. Click Translate on a slot, or click Translate all to translate all eligible greetings in the background.
4. Watch the status on each greeting card and click Cancel translation if you need to stop the job.
5. Click Compare to view the source text beside the translation, or use Rollback to revert to the original.

| Action | Result |
| --- | --- |
| Translate / Retranslate | Creates a translation for the selected greeting or refreshes an existing one. |
| Translate all | Runs background translation for all untranslated or outdated slots. |
| Cancel translation | Stops the active translation job for a specific slot. |
| Compare / Hide Compare | Displays the source greeting and saved translation side by side. |
| Rollback | Reverts the selected greeting to its original text if the translation was not edited manually. |
| Rollback all | Reverts all translated slots that have not been edited manually. |
| Retry chat update | Retries pushing a finished translation into the starter chat if the translation saved but the chat failed to update. |

Slot statuses show whether text is translated, failed, or outdated after editing the original. Placeholders `{{char}}` and `{{user}}` are passed to the translator as written: the model may keep or inflect them, and name substitution in chat continues working under the normal rules.

#### Translation rules

Rule sets are chosen from system or custom **Translation Presets**. System presets are read-only, so clone one with Duplicate or create a new one with New Preset to make edits. Deleting a custom preset asks for confirmation.

| Field | Purpose |
| --- | --- |
| Preset Name | Name shown in the list; required and capped at a maximum length. |
| Language Code | Target language code, or MULTI for a multilingual preset. |
| Language Name | Readable language name; filled automatically for single language codes. |
| Prompt Template | Instruction template sent to the translator, with a character counter and length limit. |

If configuration disables custom presets, system presets remain available to select and run translations.

<a name="section-stale"></a>

## When the original changes

If you edit the original text or reorder greetings, the linked translation is marked outdated. Re-run translation so the text matches the original again.

<a name="section-restore"></a>

## Revert to the original

Translation tools let you roll back either a single greeting or all translations at once to the original text. Check the command scope before confirming.

<a name="section-extra-catalog-guide-greeting-media-catalog-guide-greeting-media-add"></a>

## Adding a link or local file

1. Open the **First Message** editor on the character card.
2. Click **Add Media** and paste an address via **Insert URL** or load a file via **Import File** (local file import works in the desktop app).
3. Wait for the preview to appear; if loading fails, fix the URL or choose another file.
4. Drag the block by its drag handle to where you want it in the text and close the editor.

| Action | Result |
| --- | --- |
| Drag media into text | Reorders text and media blocks inside the greeting. |
| Remove media block | Removes the media embed from the greeting while leaving surrounding text intact. |
| Preview | Displays an available image or video; a preview error indicates a loading or format issue with the source. |

<a name="section-extra-catalog-guide-greeting-media-catalog-guide-greeting-media-transfer"></a>

## How greeting media connects to chat and export

A media block belongs to the greeting itself and displays at the start of the chat for reading. To send an image to the model in a specific turn, add it through [chat composer attachments](attachments.md).

How media files transfer depends on the container you select when exporting the card; format limits are listed in the [import and export section](import-export.md).

## See also

- [Character Card](characters.md)
- [Connecting a Model](api.md)
