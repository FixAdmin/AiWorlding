# Prompt Vault

Prompt Vault in Gallery collects local images, videos, collections, and text prompts.

<a name="section-what-is-prompt-vault"></a>

## What Prompt Vault is

Prompt Vault gathers local images, videos, collections, and text prompts in a dedicated Gallery tab. Each character has its own folder, while the shared list sorts materials by origin: your collections, generated images, and chat media.

Text prompts stay here as a library of drafts. Saving or editing prompt text in Prompt Vault never starts image generation.

*Prompt Vault header (breadcrumbs, view toggle, search, and + Prompt button) and an open prompt bundle with the Images strip and Image Prompt editor.*

For example, you can keep character portraits and reusable style snippets in one collection for new scenes. Items pulled from conversations may open as read-only so chat history stays intact.

<a name="section-open"></a>

## Open the library

On desktop, open the **Images / Prompt Vault** tab in Gallery. In the web client, this section depends on the server's connected media vault service; mobile navigation differs from desktop.

<a name="section-organize"></a>

## Characters, custom sets, and search

### Prompt Vault

A prompt bundle stores a positive and negative prompt and can link to multiple images or videos, a character, a message, or a collection. This lets you search for a saved scene by prompt words or browse all illustrations for a character in one folder.

#### Open the library

Open the **Prompt Vault** tab from the top Gallery bar (web and LAN modes require an available Media Vault API; on small screens, the entry moves to the side menu).

| Control | How to use it |
| --- | --- |
| Search / Clear | Searches prompt text and metadata; Clear restores the current collection contents. |
| Breadcrumbs / Back | Moves up one level or back to the vault root while keeping your position. |
| Characters / All Media | Switches between character folders and the shared media library (Custom, Generated, Inline Media, Other Media). |
| Folder card | Opens a character folder or collection (legacy folders created manually the old way are not shown). |
| Prompt card | Opens bundle details using keyboard, mouse, or touch. |
| Order and scrolling | Newer collections and bundles appear first, sorted alphabetically when timestamps match; additional items load as you scroll. |
| Volume | Adjusts and remembers video playback volume. |

Opening a character folder shows that character's name and avatar in the header.

#### Open details and inspect media

| Field | What you can edit |
| --- | --- |
| Positive prompt | Main positive prompt for the bundle or selected media item. |
| Negative prompt | Negative prompt, when the entry includes one. |
| Media metadata | Available details for the selected file and the bundle cover. |
| Media links | Switch between files in the bundle and collection links. |

Prompt text on the bundle itself and on an individual media file are edited separately, while media from chat history may open as read-only.

In the modal gallery, switch between **Images** and **Videos**. Clicking any file opens the fullscreen **Lightbox** with paging, wheel or pinch zoom, panning, zoom reset, and confirmed deletion.

> **Viewing in the vault does not send the file to the model**
>
> To let the model see an image in a conversation, add it through the chat input attachments.

#### When media fails to load

Loading depends on the file URL, format support, and the Media Vault API: in browser or LAN access, text lists may open even when the image service is unreachable.

<a name="section-prompts"></a>

## Text prompts

### Media and collections

One media file can belong to multiple collections, bundles, or characters at once. Unlinking it from one folder keeps the file in every other location.

#### Add media or a bundle

Drag local files into the library window or add them using the upload buttons; progress and results appear in a notification. The **Prompt** button creates a new bundle in the **All Media** view (inside a character folder, that button prompts you to switch to the shared view). Inside a bundle, you can edit the name, positive and negative prompt, cover, and available links.

#### Tell deleting apart from unlinking

| Action | Result |
| --- | --- |
| Remove from collection | Removes the link to the chosen collection while keeping the media file in the library. |
| Delete media item | Deletes the file itself from Prompt Vault after confirmation. |
| Delete prompt bundle | Deletes the text bundle and its links according to the dialog warning. |

The confirmation dialog explicitly states whether only the link or the object itself will be deleted.

#### Upload limits

Added media goes through format and size checks; importing arbitrary archives with a legacy folder layout into Prompt Vault is not supported.

<a name="section-media"></a>

## View media

Click a thumbnail to open the original file fullscreen and inspect details with zoom. If the item is linked to a character, the viewer header shows that character's name and avatar. Media from chats may open as read-only. Desktop Prompt Vault imports images such as PNG, JPEG, GIF and WebP, and videos such as MP4 and WebM. The default import limit is 2 GiB per file.

<a name="section-cleanup"></a>

## Deletion and cleanup

Before confirming deletion, check the operation name so you know whether you are deleting the object from the library, removing a collection link, or clearing the preview cache. Clearing previews does not delete chat messages.

## See also

- [Image Generation](images.md)
- [Attachments and media](attachments.md)
- [Character Gallery](gallery.md)
