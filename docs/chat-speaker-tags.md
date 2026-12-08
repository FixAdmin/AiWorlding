# Speaker Tags

Speaker tags link lines inside a reply to character names so the chat labels and color-codes each speaker in the scene.

<a name="section-speaker-tags-purpose"></a>

## How XML speaker tags work

A speaker tag indicates who says a line. You set the name in the `speaker` attribute, such as `<p speaker="Mara">We need to leave.</p>`. The chat hides the XML markup itself, links the line to Mara, and styles it in her color.

The tag applies to a line inside a message, so multiple characters can alternate within one reply without creating separate cards or new conversations.

Spell a character's name the same way every time. The app binds color and label to the exact name string, so changing the spelling creates a new speaker.

> **Tags come from the model's reply**
>
> To make the model output speaker tags, add Speaker Tags formatting instructions to your active chat rules. The app supports the XML markup covered in this guide.

<a name="section-speaker-tags-formats"></a>

## XML format and line boundaries

| XML | When to use | Example |
| --- | --- | --- |
| `<p speaker="Name">…</p>` | Tagged spoken paragraph. The closing tag ends the line. | `<p speaker="Mara">I'll check the bridge.</p>` |
| `<q speaker="Name">…</q>` | Quoted speech attributed to the same speaker name. | `<q speaker="Mara">I'll check the bridge.</q>` |
| `speaker="?"` | Speaker is unknown and no specific character name is assigned. | `<p speaker="?">Who's there?</p>` |

Always close each tagged paragraph with `</p>`. If a tag is left open, speaker attribution can bleed onto following lines until the next tag. A closed tag keeps action beats between lines as ordinary text.

When two characters are in a scene, close each line separately: `<p speaker="Torvin">Easy. I'm Torvin Stonebeard. We were waiting for you.</p>` and `<p speaker="Celestine">Good morning. Are you the new guildmaster? I'm Celestine.</p>`.

*Torvin's lines use his color and short left bar; consecutive lines with the same tag omit the label. Switching to Celestine gets her color and the Celestine: label.*

Use only lowercase `p` and `q` tags with the `speaker` attribute. Extra attributes such as `npc` do not assign a character role.

<a name="section-speaker-tags-colors"></a>

## Speaker colors and bars

For each recognized name, the chat chooses a color within the current conversation. A colored bar and text tint help you see at a glance who is speaking after an action beat.

If no name is set or a tag is closed incorrectly, that span renders as ordinary text without a speaker color. See [reading messages](chat.md#section-extra-chat-rendering-what-it-is) for how the whole message is formatted.

<a name="section-speaker-tags-streaming"></a>

## Live tagging during streaming and fixing errors

While the model streams a reply, tags and speaker labels update as text arrives. An unclosed or cut-off tag mid-stream will not assign a speaker yet; wait for the reply to finish and check the result.

If tags render as raw text or a name binds to the wrong line, open message editing to fix or remove the markup manually.

<a name="section-speaker-tags-clarification"></a>

## Speaker Clarification visual cues

The **Speaker Clarification** toggle lives in **Chat Settings → Interface**. When context makes it unclear who says a short line after an action beat, this cue displays the speaker's name next to the text.

This affects on-screen display only; saved text, chat history, and model requests do not change. If a line has no usable speaker data, no cue appears.

<a name="section-speaker-tags-persona-anchor"></a>

## Current turn template in Generation

In **Chat Settings → Generation**, **Current turn template** wraps only the text of the message you send to the model, without tagging reply lines.

Click the pencil button to open the template editor even when the switch is off. The template must contain exactly one `{user_input}` placeholder; you can add your own instructions or tags around it. The template is not saved to chat history and does not tag paragraphs. See [Generation](chat-settings-frame.md#section-extra-chat-settings-generation-what-it-is) for where the control lives.

<a name="section-speaker-tags-rewrite"></a>

## Convert chat history to XML format

The `/speaktagswap` command (aliases `/tagswap` and `/speakertags`) rewrites speaker tags across all messages in the current chat into the target format. It is hidden from Browse, so type it directly into the message box.

To convert older chat history to the XML paragraph markup described here, run `/speaktagswap paragraph`. Afterward, the chat shows how many messages were updated or reports that the history already uses the target format.

> **Rewriting changes the current chat's history**
>
> This command permanently updates all saved history in the open conversation. Any parent chat you branched from stays unchanged.

<a name="section-speaker-tags-colors-recovery"></a>

## Reset and restore speaker colors

If speaker colors in a chat get mixed up, run `/speakcolorreset` (aliases `/speakercolorreset`, `/speakercolors`). The command rebuilds the speaker color palette from message data and reports whether assignments changed.

It changes colors only: message text and missing speaker tags are left untouched. If a color still does not appear after resetting, check that the `speaker` attribute on that line is written properly.

<a name="section-speaker-tags-variants-editing"></a>

## Reply variants and manual edits

Each reply variant keeps its own lines and speaker tags. When you switch to another version of a reply, speaker styling updates to match that version's text.

When you edit a message manually and change names or tags, the display recalculates immediately on save from the recognized XML tags.

## See also

- [Chat and messages](chat.md)
- [Chat Settings](chat-settings-frame.md)
- [Appearance](appearance.md)
