# Speaker Tags

Speaker tags link lines inside a reply to character names so the chat labels and color-codes each speaker in the scene.

<a name="section-speaker-tags-purpose"></a>

## How XML speaker tags work

The speaker tag indicates who is pronouncing the replica. The name is given in the `speaker` attribute, such as `<p speaker="Hanna">The backup generator just tripped again.</p>`. The chat hides the XML character itself, links the fragment to Hanna's name and colors the replica.

The tag refers to a replica within a message: multiple characters can alternate in one response without creating separate cards or new conversations.

Write one participant's name the same way. The app links the color and signature to the name line, so changing the spelling will create a new speaker.

> **The mark comes from the model's answer.**
>
> Add the Speaker Tags format instruction to the active chat rules for the speaker tag.

<a name="section-speaker-tags-formats"></a>

## XML format and line boundaries

| XML | When to use | Example |
| --- | --- | --- |
| `<p speaker="Name">…</p>` | A paragraph marked by the speaker. The closing tag ends the sentence. | `<p speaker="Hanna">The generator cut out again.</p>` , please . |
| `<q speaker="Name">…</q>` | A line inside a quote with the same name as the speaker. | `<q speaker="Hanna">The generator cut out again.</q>` , please . |
| `speaker="?"` | The speaker is unknown, the name of a particular character is not assigned. | `<p speaker="?">Anyone in the radio room?</p>` , please . |

Always close the paragraph marked with the `</p>` tag. If the tag is not closed, the speaker's belonging can move to the next tag.

When there's two of you on stage, close each line separately: `<p speaker="Hanna">The backup generator just tripped again.</p>` and `<p speaker="Kenji">Don't touch the breaker. Check the fuel line first.</p>`.

Use only tag names `p` and `q` in the lower register and attribute `speaker`External attributes such as `npc` It's not a character role.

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
