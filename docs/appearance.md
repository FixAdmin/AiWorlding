# Appearance

App appearance and shared chat interface options live in separate panels.

<a name="section-what-is-appearance"></a>

## Appearance and reading behavior

Appearance settings adjust the reading screen: font, text scale, wallpaper, line width, smooth scrolling, speaker hints, and reduced animations.

The Generation, Interface, and Prompt groups in Chat Settings apply across all conversations in the app, while memory and mechanics belong to one chat only. Hiding the thinking panel only hides it visually; the Reasoning Continuity slider that carries native model thinking into the next turn is configured separately.

<a name="section-general"></a>

## General appearance

### Font and language

Open **Settings → Appearance**, pick a typeface from the font presets list, and set the scale with the slider or number box. The preview shows the resulting text size in pixels immediately.

Scale runs from 0.8 to 1.4 in 0.05 steps, defaulting to 1.0. Settings apply immediately and save after a short delay, and closing Settings finishes any pending save automatically.

#### Reduce motion and pick a language

The **Reduce animations** toggle (off by default) lowers the amount of UI animation. The language list below switches menu and screen text for the current UI version while leaving character cards and messages in their original language.

#### Display vs carryover of reasoning

In shared Chat Settings, thinking panel visibility and passing native reasoning into the next request are controlled by two independent fields. Auto-Expand Thinking expands or hides the panel in chat, while the Reasoning Continuity slider (Off, Last N, or All) decides whether model reasoning enters the next prompt.

When you hide the thinking panel on screen, Reasoning Continuity stays where it was set, so check both controls separately.

#### Chat wallpaper and saving

Set the chat backdrop in Chat wallpaper on the same tab where supported by your platform, and adjust reading layout in Chat Settings → Interface.

If a new look makes reading harder, switch back to the default font or scale 1.0. When a change has not finished saving yet, switch to another tab or close Settings to let it save, then reopen the section.

### Chat background and media

1. Open **Settings → Appearance → Chat wallpaper**.
2. In the desktop app, choose image upload and select a file from your computer.
3. Click Use background on the image you want to apply as your backdrop.
4. Check how the conversation looks in chat after saving.

The list shows the current background and saved options. Uploading from disk works in the desktop app, whereas the web client offers only the file-picking methods your browser allows; background files are kept in the app's image library.

#### Removing a background vs message attachments

Delete removes an option from the background library—switch to another background first if you want to keep your setup. Wallpapers affect only how chat looks; images and files for the model to inspect are added directly as message attachments. Changing or deleting a wallpaper never removes media attached to messages.

If uploading or deleting a background fails, read the error near the button and verify local storage access. Managing the wider media and prompt library is covered in [Prompt Vault](vault.md).

<a name="section-chat"></a>

## Shared chat interface options

### Chat display (Interface)

| Toggle | What changes |
| --- | --- |
| Show Token Counts | Shows token counts next to messages; total assembled prompt size appears in Prompt Preview (Input Tokens). |
| Show Provider Usage | Off by default. After a reply finishes, displays provider input/output tokens and cost (when returned by the provider) in the header. Hidden during generation; clicking opens details including cache reads and writes. Without provider data, the app does not calculate cost. |
| Reading Flow | Smoothly scrolls along as the reply grows after sending. If you scroll through history yourself, auto-follow pauses. |
| Show Semantic Index Status | Shows semantic index status next to messages without rebuilding the index. |
| Show Request Prep Time | Shows how long prompt preparation took before the provider replied. |
| Show Dice Rolls | On by default. Shows the die badge in your message footer for persona or suggested-reply rolls; turning it off only hides the icon while keeping the roll and its result in the prompt. |
| Speaker Clarification | Shows a speaker-name hint on replies with XML markup without altering the saved text. |

#### Video and image layout

| Control | What changes |
| --- | --- |
| Video autoplay | Automatically plays and loops videos in messages and the header avatar. When off, videos play manually and the avatar stays still. Your browser may still require clicking Play. |
| Stable Image Layout | Reserves space for an image during generation so message heights jump less; frame size adjusts as loading completes. Locked while image generation settings are saving. |

> **Playing video and viewing images**
>
> If your browser blocks autoplay, click Play on the player. Stable Image Layout reserves space in the feed only; click a finished image to view the original.

#### Set width and theme

Text Width sets the conversation column width from 400 to 1,200 pixels in steps of 20 (default 800); Reset beside it resets only the width. Color Theme switches the chat color theme.

Restore Defaults at the top of the right panel resets shared chat settings—Prompt, Generation, and Interface fields along with instruction texts—without touching API profiles, modules, or character data.

<a name="section-reset"></a>

## Resetting settings

Resetting a section or shared Chat Settings restores default reading options while keeping all chat history and other global app settings intact.

## See also

- [Chat and messages](chat.md)
- [Smart Context](smart-context.md)
