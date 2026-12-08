# Import and Export

Pick the format for your goal: full preservation of AIWORLDING features or compatibility with other apps.

<a name="section-what-is-transfer"></a>

## What transfers on import and export

Import adds a character from a file or link, while export packages a card for storage and sharing. Which fields transfer depends on the format: two cards with the same cover can be structured differently inside.

Native AIWORLDING formats carry the app's own fields and mechanics. Character Card V2 formats are suited for sharing with other apps in that family. After importing, always verify the name, avatar, greetings, instructions, and Lorebooks links.

Card export saves character data only. Chat logs, API keys, and shared media are excluded; the app has no full-database export into a single .aiw archive.

<a name="section-formats"></a>

## Character card formats

### Transferring cards

Before importing, the panel parses the card and shows its greetings and linked details. When exporting, choose a container by task: **AIWORLDING PNG** preserves supported app extensions, while **Character Card V2** formats target compatibility with other apps and carry only the standard field set.

#### Import from a file or URL

1. Open the import dialog in Gallery—or drop a supported file there—using PNG, JSON, YAML, CharX, `.aiwcard`, or a Chub.ai / CharacterHub URL.
2. Wait for card inspection: the panel shows detected greetings, persona or Lorebook details, and possible errors.
3. Pick the starting greeting and creation options.
4. Confirm card creation and wait for background import to finish.

If you drop multiple files at once, valid cards are created regardless of files with errors. Links are accepted only for supported sources and go through size and structure checks first.

> **Cards and Lorebooks import separately**
>
> Character import and standalone Lorebook JSON import have their own screens. If a card came with an embedded Lorebook, inspect its links and entries after import.

#### Choose an export format

Before exporting, the app saves any unsaved card changes first and then generates the selected format.

| Format | When to choose | Transfer limits |
| --- | --- | --- |
| AIWORLDING PNG | Sharing between AIWORLDING installations while keeping supported extensions of a standard card. | Embedded media vault files and extra links remain local. |
| Character Card V2 PNG | Transferring to third-party apps that support Character Card V2. | AIWORLDING extensions are excluded; one linked standard Lorebook transfers. |
| Character Card V2 JSON | When you need plain V2-standard JSON without a PNG cover. | AIWORLDING extensions are excluded; one linked standard Lorebook transfers. |
| AIWORLDING card (.aiwcard) | Full transfer of an AIWORLDING card: text, greetings, mechanics, state template, linked Lorebooks, and embedded media. | Excludes chats, editor sessions, API keys, and personal presets. Unavailable for standard cards and V2 export. |
| AIWORLDING JSON (.json) | Text-only transfer of an AIWORLDING card without embedded media files. | Media files, chats, editor sessions, API keys, and personal presets remain local. |

Importing any file creates a new character without the original card's chats. For strict V2 formats, the app warns in advance which AIWORLDING fields will be omitted.

<a name="section-import"></a>

## Importing a card

Open import in Gallery and choose a file or supported link. After loading, inspect the greetings, extensions, and attached Lorebooks; if a duplicate is found, pick the desired action in the dialog.

*Import Character dialog after inspecting guildmaster.charx: character card details, linked greetings, and Translate first messages during import enabled.*

> **Compatibility boundaries**
>
> The strict Character Card V2 standard cannot hold every AIWORLDING extension. Fields that format does not store are left out of the export file, while the source card in your library remains intact.

<a name="section-lorebooks"></a>

## Transferring Lorebooks

### Links and transfer

A Lorebook from the shared library can be linked to one character (or several), a workspace, or a conversation. In regular chat, the app checks Lorebooks linked to the active character and activates only enabled entries inside them.

#### Link a Lorebook to the right context

On the character card, open the link manager via **Lore** (**Lorebook Links**). The top section shows attached Lorebooks, and the bottom shows the library search **Find lorebook...** and the **+** (**Attach Lorebook**) button. Clicking the open icon on an attached Lorebook jumps straight to its editor.

If no Lorebook is attached to the character yet, a quick **Create lorebook** button appears in the empty top area: it immediately creates an empty Lorebook named after the character and attaches it without JSON import. Outside regular chats, such as in **Character AI Editor**, attached Lorebooks enter editor context only when **Use lorebooks in AI context** is enabled.

> **Detaching keeps the Lorebook in your library**
>
> Clicking Detach Lorebook (or removing a link) unlinks the Lorebook from the character while leaving the Lorebook itself and all of its entries intact. Permanently deleting a Lorebook along with its entries is only done from the Lorebooks library after separate confirmation.

#### Import JSON or export a lorepack

Import accepts native **AIWORLDING lorepack JSON** files and the compatible **Chub/SillyTavern world_info JSON** format: `entries` parses as a list or object, `key`, `keys`, and `keywords` merge with `keysecondary`/`secondary_keys`, `constant=true` becomes **Always Active**, and `disable=true` disables the entry.

Exporting a **lorepack** writes out the selected Lorebook, its entries, and link metadata. These actions transfer individual Lorebooks only: full workspace archives, the hidden Worlds section, and legacy Studio are not imported.

<a name="section-backup"></a>

## Card export and backups

Exporting a card transfers only the character. It does not save chat histories, API keys, or shared media files.

<a name="section-extra-catalog-guide-import-review-catalog-guide-import-source"></a>

## Choosing data type and source

| Control | What it does |
| --- | --- |
| Character / Lorebook | Switches between parsing a character card or a standalone Lorebook JSON package. |
| File | Accepts PNG, JSON, YAML, CharX, or `.aiwcard` through the file picker or drag-and-drop. |
| URL | Downloads a card from a supported Chub.ai or CharacterHub link (not a universal downloader for arbitrary sites). |
| Inspect / Analyze | Parses the source and displays the number of detected greetings, format, and validation errors before creating the card. |

Wait for inspection and writing to finish while the dialog shows import progress.

<a name="section-extra-catalog-guide-import-review-catalog-guide-import-greetings"></a>

## Starting greeting and translation on import

If the file has multiple openings, choose the starting greeting before creating the card; afterward, all alternates can be edited or reordered under Greetings.

With translation enabled during import, select a **Translation Preset**, a model profile in **Selected Profile**, and the number of first greetings to translate. Without a configured profile, translation is unavailable; cancelling stops the rest of the job while keeping already-translated slots.

<a name="section-extra-catalog-guide-import-review-catalog-guide-import-result"></a>

## Duplicates and conflict resolution

If the panel reports that a character from this source or with this name already exists in your library, choose an action in the dialog:

| Option | Result |
| --- | --- |
| Create Copy | Creates a separate independent card with the same content (handy to rename right away to keep Gallery organized). |
| Update | Updates the existing card with data from the imported source, replacing previous text. |
| Cancel | Cancels creation and returns to import settings. |

If an import error occurs, save the displayed support code. Details on export format differences are gathered in [greetings and translations](greetings.md) and [Lorebooks](lorebooks.md).

## See also

- [Character Card](characters.md)
- [AIWORLDING Cards](aiworlding-cards.md)
- [Lorebooks](lorebooks.md)
- [Diagnostics](diagnostics.md)
