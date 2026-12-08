# Lorebooks

In By Keywords mode, an entry activates from words in your latest message, Always Active keeps it in every request, and the token budget decides how many facts fit.

<a name="section-what-is-lorebook"></a>

## What is a Lorebook?

A Lorebook stores reference facts about your world—cities, factions, magic rules, past events—in separate entries outside the character card.

Each entry has fact text and activation rules. In By Keywords mode, it enters the prompt when a keyword appears in your latest message. Always Active injects the entry on every turn and uses context budget continuously. Disabled turns the entry off even if keywords match. When the budget fills up, priority decides which entries are included first.

For example, a North Tower entry with the keywords tower and north activates as soon as you mention the tower. To use a Lorebook in regular chat, link it to your character. Semantic activation requires configured embeddings and a ready index, while Dynamic Chat Lorebook handles automatic per-chat entries and is enabled separately.

<a name="section-entries"></a>

## Books and entries

### Lorebooks

Instead of pasting a giant reference manual into every request, you split details about cities, characters, and world rules into individual entries. For example, the **North Tower** entry with keywords `tower, north` is included only when your latest message mentions the tower and the context budget has room.

#### Create a book and find an entry

Open **Lorebooks** from Gallery or Settings, create a book with a required name, and add an optional description and tags. You can search, pin, and favorite books.

Inside a book, click **Add** to create entries or select existing ones on the left. While the **Filter entries...** search bar has text, drag-and-drop sorting is disabled; clear the filter to reorder entries manually. Switching between attached books flushes any pending autosaves automatically. The 500-entry limit is removed: a book stores all valid entries, and each request pulls in whichever entries pass activation, priority, and budget checks.

#### Fill in entry fields

| Field | Purpose |
| --- | --- |
| Entry Name and Content | Title for finding the entry in the list, and the fact or rule text sent to the model. |
| Keywords | Single comma-separated trigger word field combining primary, aliases, and related keys. |
| Status | Disabled excludes the entry, By Keywords triggers on matching words in the message, and Always Active activates without a keyword match (within budget). |
| Priority | High (100), Normal (50), or Low (10): sets selection order when more entries activate than the Lorebook budget allows. |
| Notoriety (β) | Secret, Rumored, or Default—tells the model whether a fact is hidden, a rumor, or common knowledge; does not affect activation itself. |

All entry fields save automatically.

> **Saving Keywords merges key categories**
>
> The editor displays primary, aliases, and related keys together, and saving the Keywords field writes the entire list as primary while clearing separate aliases, related, and translations categories.

#### Read counters and activation properly

In standard matching, keywords are checked against your latest message. When an entry activates, the app can also scan that entry's own text for whole-word matches and recursively pull in linked entries.

New entries get default activation settings, while per-entry toggles such as entry token budget, case sensitivity, whole-word mode, minimum trigger count, and match mode stay hidden in this editor and are preserved from imports or default configuration.

The token badge next to an entry estimates the combined length of its name and content for the active model; an approximate count may appear while exact background counting is still running. Keyword matching works without configuring embeddings, while semantic search over entries requires a ready embeddings model and index.

<a name="section-activation"></a>

## Keyword and semantic activation

Keyword matching checks your latest message and works right away with no extra models. Semantic search finds entries by meaning when you have configured embeddings and a ready index.

*North Tower entry with the keywords tower and north. Status is set to By Keywords.*

<a name="section-recent-history"></a>

## Keep lorebook entries with recent history

Open **Settings → Smart Context → World memory** and find **Entry duration**. With **Recent history** selected, an activated lorebook entry goes next to the message that triggered it. When that message leaves recent history in the prompt, its lore leaves with it.

In message-count mode, an entry stays for the number of messages you set. Upgrading keeps your existing mode until you switch it.

<a name="section-tokens"></a>

## Entry size in tokens

The counter estimates how many tokens the entry's name and text take under the active model and its tokenizer. While exact counting is still running, an approximate estimate is shown.

<a name="section-dynamic"></a>

## Dynamic Chat Lorebook

### Dynamic Chat Lorebook

Open Dynamic Chat Lorebook from Chat Settings → Memory (the Lorebook Activation section). This panel applies only to the current chat. In Full, a chapter summary can trigger updates to this chat’s lorebook. Set the limit in Settings → Smart Context → Summaries → Lorebook entries. The default is 5. Set it to 0 to stop automatic updates and keep saved entries.

Regular Lorebooks work independently and stay active even when Dynamic Chat Lorebook is off. When auto-processing is enabled, closing a chapter can create a new entry, update lines, or append text to an existing entry.

#### Find an entry or event

Switch between the Entries and Logs tabs; search filters whichever list is active. Click a row to open its details—source, mentions, activation status, or expiration. On narrow screens, the list and detail card open one after the other.

Refresh reloads the panel data, and Back or Close returns to the previous screen. If there are no entries or events yet, the list stays empty.

#### Rename, edit, or delete an entry

When editing is available for an entry, change the Entry name field directly in the detail card; the new name autosaves. Wait for the save status to finish, and if saving pauses or fails, fix the reported issue before switching to another entry. Which fields are editable (key, content, Aliases) depends on the entry itself.

To remove an entry from this chat, click Delete Entry, check its name in the confirmation dialog, and confirm. Deletion runs only after confirmation and affects only the current conversation (if the story brings the topic up again while sync is enabled, the entry may reappear). If deletion fails, the error stays next to the panel. Manual edits do not turn on automatic generation for future chapters.

<a name="section-missing"></a>

## If the model does not use an entry

Open [Prompt Preview](prompt-preview.md) to see whether the entry made it into the request. Then check the book's character link, activation mode, context budget, and whether the semantic search index is ready.

<a name="section-extra-catalog-guide-lorebook-controls-catalog-guide-lorebook-book-fields"></a>

## Manage a book and entry list

| Control | Editor behavior |
| --- | --- |
| Lorebook Name | Required book name shown in lists and switchers. |
| Description and Tags | Reference description for you and comma-separated tags; autosaved and never sent to the model. |
| Attached lorebooks | Quick-switch tabs for the current character's attached books; switching flushes pending autosaves and clears the selected entry. |
| Filter entries... | Filters the left entry list by name; while the filter is non-empty, manual drag-and-drop reordering is disabled. |
| Add / Delete entry | Creates a new entry with default book settings, or deletes the selected entry after confirmation. |
| Token count | Counts tokens for the entry's name and text under the active model (may show an estimate first, then the exact count). |

<a name="section-extra-catalog-guide-lorebook-controls-catalog-guide-lorebook-currentness"></a>

## Hidden entry settings and key merging

Standard matching scans your latest message, and once an entry activates, its own text can trigger linked entries via whole-word matching. Priority and context budget limits still apply.

The current editor UI does not expose per-entry controls for `token_budget`, case sensitivity, whole-word matching, minimum trigger count, or match mode. If a book was imported, those settings stay preserved in the background unless overwritten by field rules.

> **Editing Keywords clears separate import categories**
>
> The editor merges primary, aliases, and related keys into a single Trigger words line. Saving edits to this field writes the whole list to primary and erases separate aliases, related, and translations entries. Avoid changing Keywords unnecessarily on complex imported books.

Linking books to characters and transferring files are covered in [Lorebook links and transfers](import-export.md#section-lorebooks).

<a name="section-extra-catalog-guide-lorebook-import-catalog-guide-lorebook-import-source"></a>

## Upload and import preview

1. Open the **Import Lorebook** dialog and pick a single `.json` file using the Browse JSON file button or by dragging and dropping.
2. Review the package name, total entry count, Always Active entry count, and token estimate in the preview.
3. If format validation fails, fix the file based on the error message and select it again.
4. Click **Import Lorebook** and wait for saving to finish (the dialog cannot be closed while importing).

The preview only confirms valid JSON structure; after the book is created, edit keywords if needed and attach it to your character.

<a name="section-extra-catalog-guide-lorebook-import-catalog-guide-lorebook-import-mapping"></a>

## External format conversion

Both the native **AIWORLDING lorepack JSON** format and compatible **Chub/SillyTavern world_info JSON** files are supported. Array and object maps of `entries`, `key`/`keys`/`keywords` fields, and secondary keys convert automatically; the `constant` flag turns on **Always Active**, and `disable` sets status to **Disabled**.

If you edit the combined **Keywords** field after importing, separate key categories and translations are replaced with a single `primary` list. To transfer a book with its character links between AIWORLDING installations, use lorepack export in [Import and export](import-export.md).

## See also

- [Import and Export](import-export.md)
- [Embeddings](embeddings.md)
- [Smart Context](smart-context.md)
- [Prompt Preview](prompt-preview.md)
