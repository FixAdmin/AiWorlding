# Instructions and presets

Where rules for the model live: on character cards, in shared presets, and inside individual chat settings.

<a name="section-what-are-instructions"></a>

## What instructions and presets are

Instructions tell the model how to speak, what role to play, and what rules to follow when replying. They come from the character card, shared templates, and individual chat settings, while presets store ready-made sets of these texts for different tasks.

Preset families do not overlap. The main dialogue template guides conversation, the summarizer template compresses history, a Prompt Writer preset sets artistic guidance for images, and a judge rubric works only inside Benchmark Lab. Changing one family leaves the others untouched.

Context Pyramid sets the order and roles of every part of the request. If reply style shifts after changing layouts even with identical field text, compare the final assembled request in Prompt Preview.

<a name="section-character"></a>

## Character instructions

### Prompt

Instruction Layers holds the editable Start Correction and Global Instructions blocks. Each block turns on and off separately: a disabled block stays out of new requests while keeping its saved text. Edits and preset changes save automatically; if an error occurs, a message appears beside the field.

For Global Instructions, you can choose a preset, create or delete a preset, and edit its name and text. Name and text are edited separately from picking the active preset; changes to global instructions affect all chats.

*Instruction Layers block in Chat Settings → Prompt: preset number, Start Correction scope toggle (first or all messages), Global Instructions, Post History, and Prompt Router toggle.*

#### Use Start Correction

Start Correction sets reply language and formatting rules from the beginning of a scene. Turn the block on with its toggle to pass this text to the model; the instruction attaches to the user turn silently without altering visible chat text.

The toggle, text, and scope live in shared Chat Settings and apply across all chats. By default, First user message mode is active—the instruction attaches to the first saved user message in the conversation, even if context trimming later pushes that message out of the request window. The second mode attaches it to every user turn. Your text saves automatically, and the editor can expand into its own workspace.

The Reset button restores default text and asks for confirmation because it permanently replaces your edits. To confirm that Start Correction entered a specific request, open Prompt Preview. If a save error appears near the field, resolve it before closing the panel.

#### Global instructions and routes

The Enable Prompt Router toggle allows automatic route selection for future requests; the active route's name appears beside it. Routes are configured in Prompt Router, and for a single turn you can pick a route manually right in the message input box using `$`.

See [Prompt Router](prompt-router.md) for details on routing rules.

#### Inspect the prepared request

Prompt Preview shows data freshness and the assembled parts of the request. Click Refresh to request an update, or click expand to open the preview in a wide workspace. When your provider returns prompt cache data, the summary shows Wire Tokens, the chat average, and actual cache hit percentage; calculated estimates and provider-reported numbers are labeled separately.

If data is still loading or building the prompt failed, a message appears beneath the blocks. For a full walkthrough of the preview, see [Prompt Preview](prompt-preview.md).

<a name="section-global"></a>

## Global instructions and character cards

### Instructions

Each card field goes into its own context slot: profile and extensions describe your conversation partner, Scenario sets the scene, System Prompt states system rules, and Post-History Instructions follow the selected slice of history. Text in Creator Notes is never sent to the model.

#### Enable instructions for a specific card

If a card has its own author main prompt, the **Global Instructions** toggle starts off so global rules do not clash with the author's intent. You can enable it explicitly right in chat settings for that character, and the choice stays bound to that character for current, new, and branched chats.

Cards without an author main prompt keep using the shared toggle as usual. Global instruction texts and presets themselves are edited only in app settings.

#### Name placeholders

| Placeholder | Where the value comes from |
| --- | --- |
| `{{char}}` | The character's Nickname if set; otherwise the main Name. |
| `{{user}}` | Your persona's Game Name in this chat, then the persona's library name, then the shared user name or default fallback. |

Spaces inside curly braces are allowed, and `<user>`, `<bot>`, and `<char>` are also supported. Verify the resolved substitution in [Prompt Preview](prompt-preview.md).

<a name="section-presets"></a>

## Selected and active presets

> **Selecting in the list opens a preview**
>
> Clicking a row in the list opens the preset text. To activate it, click Use or set it as your default preset.

System presets are protected from editing: to change their text, make your own copy with **Duplicate**.

<a name="section-pyramid"></a>

## Context Pyramid

Context Pyramid sets the order and roles of sources in a request. Changing the layout shifts the model's emphasis even with the same field text; check the result in Prompt Preview.

## See also

- [Context Pyramid](settings-context-pyramid.md)
- [Prompt Preview](prompt-preview.md)
- [Prompt Router](prompt-router.md)
- [Presets and Experimental Settings](experimental.md)
