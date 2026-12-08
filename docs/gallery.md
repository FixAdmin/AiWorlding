# Character Gallery

Gallery organizes your character cards and gives you access to the rest of your workspace libraries.

<a name="section-what-is-gallery"></a>

## What is Gallery

Gallery is your character catalog and entry point to the rest of your workspace libraries: personas, Lorebooks, Scenario Presets, Prompt Router, Prompt Vault, and Benchmark Lab. Open any card to read its description, start a new chat, or edit its fields.

You can start as many chats as you want with the same character, each with its own plot and settings. Canon and Classic card layouts, search, and favorites help you navigate a large library without changing how the character behaves.

<a name="section-browse"></a>

## Browsing and layouts

### Gallery

In Gallery, each library handles a different part of your story: a character card defines who you are talking to, a persona defines who you are, a Lorebook stores world facts, Prompt Router selects conditional instructions, and Prompt Vault pairs images and videos with prompts.

Before starting a new chat, open a character in Characters and attach any Lorebooks it needs. You pick your persona for that chat inside the conversation or set a default beforehand in Personas.

#### Open the section you need

The top tabs and the Gallery sidebar lead to your libraries for characters, personas, lore, rules, and media.

| Section | What it contains |
| --- | --- |
| Characters | Character cards, search, creation, import, and starting chats. |
| Personas | Your names, descriptions, avatars, and skills for conversations. |
| Lorebooks | Knowledge packs, activation rules, and character links. |
| Prompt Router | Routes, keywords, and semantic anchors for selecting instructions. |
| Scenario Presets | Preset library for Narrative Director. |
| Prompt Vault | Images, videos, and their linked prompts. |

#### Availability depends on your platform

On narrow mobile screens, Gallery has no top tab switcher: open sections from the side menu instead. On touchscreens, the top bar in Gallery and Prompt Vault hides as you scroll down and reappears as soon as you scroll back up. In the web version and over a local network, Prompt Vault depends on Media Vault API availability, and sections hidden by the build configuration do not open from the menu.

> **Model setup**
>
> If no connection profile or model is configured yet, a notice appears at the top of the Characters tab. You can still browse and edit cards normally. See [connecting a model](api.md) for details on profiles.

<a name="section-tags"></a>

## Tag filter

The **Filter by tags** button opens the Tag filter panel. On desktop, it sits to the right of the search bar and slides out to the left; on mobile, it sits on the left under the AIW logo and opens from the bottom.

*Search in the Gallery header and the open Tag filter popover: Show and Hide modes, Reset button, tag search, and card counts.*

**Show** mode keeps cards that match at least one selected tag (when the list is empty, all cards are shown). **Hide** removes any card carrying the selected tag, even if it is also selected under Show. The filter works alongside regular Gallery search, applies immediately, and saves across your entire library. Case does not matter: `NSFW` and `nsfw` count as the same tag. The **Reset** button clears both lists and the Search tags box.

<a name="section-actions"></a>

## Cards, themes, and Gallery actions

### Gallery cards

The search bar narrows the list on the current screen until you clear it. Favorites are saved inside each card, while your Canon/Classic layout, Gallery theme, and thumbnail blur preference are stored locally in your browser or app.

#### Search and the card list

While the search box contains text, the list shows only matching cards and hides the startup setup banner. Clear the search box to restore your full library.

Each card displays its name, avatar, brief metadata, and favorite icon; clicking a card opens its character panel or starts a chat. Images and videos load as lightweight previews as you scroll, so video avatars start playing only when a card enters the screen.

#### Layout, theme, and privacy

| Setting | What it changes | Default and scope |
| --- | --- | --- |
| Canon / Classic | Switches the Gallery grid layout. | Defaults to Canon; choice stored locally. |
| Gallery theme | Sets the Gallery color palette: Monochrome, Amethyst, Emerald, or Sapphire. | Falls back to Monochrome; applies only inside Gallery. |
| Privacy blur | Blurs cover thumbnails on the list screen. | Off by default; stored locally. |

> **Blur hides list thumbnails only**
>
> When you open a card or export it to a file, its images remain sharp and unencrypted.

#### Favorites, creation, and deletion

Favorites highlight key characters in your library. You can create a blank card or use quick start with samples; deleting a character asks for confirmation.

The library and card editor work even before you connect a model profile. You only need a model when generating a new chat reply or running AI tools.

<a name="section-add"></a>

## Add a character

Create a blank card or import an existing file through the import dialog or by dragging and dropping it onto the app window. See [creating a character](characters.md) and [transfer formats](import-export.md) for details.

<a name="section-libraries"></a>

## Connected libraries

Gallery tools open Personas, Lorebooks, Scenario Presets, and Prompt Router. Images and saved prompt drafts live in [Prompt Vault](vault.md), and model comparisons live in [Benchmark Lab](benchmarks.md).

## See also

- [Character Card](characters.md)
- [Import and Export](import-export.md)
- [Prompt Vault](vault.md)
