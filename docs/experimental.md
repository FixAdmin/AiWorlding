# Presets and Experimental Settings

Experimental gathers template and schema editors for advanced modules. The features themselves are enabled separately.

<a name="section-what-is-experimental"></a>

## What lives in experimental settings

Experimental gathers template and schema editors for advanced modules: Context Pyramid, Summary, Dynamic Chat Lorebook, Volume Rollover, Scene Direction, and Service Tag Tool Schema.

Each editor prepares text or schemas for later use and does not start background jobs. For example, you can set up a template for Dynamic Chat Lorebook while automatic entry generation stays off. Check the active selection and whether the feature itself is turned on separately.

<a name="section-modules"></a>

## What the modules do

### Experimental presets

1. Open **Settings → Experimental** and pick the module family card you want.
2. Select a preset in the list to load it into the editor (Selected): official options are read-only, so create a blank variant with **New** or copy an existing one with **Clone / Duplicate**.
3. Enter a name and the text. Scene Direction, Summary, Dynamic Lorebook and Volume Rollover default to 50 custom presets per family, 64 characters per name and 50,000 per template field.
4. Click **Use** on the option you want and wait for activation so it receives the **Active** badge and takes effect on requests.

Selected handles viewing and editing in the editor only, whereas requests use the preset marked Active. A custom preset's name and body autosave after editing and blur, and pending edits save before closing or switching tabs. New and Clone may be disabled if custom preset creation is blocked in config or you hit the preset cap; deleting your own preset asks for confirmation.

#### What each family edits

| Family in Experimental | What is edited | Visibility and runtime conditions |
| --- | --- | --- |
| Instructions After Chat History | Extra instructions added after chat history. | Card appears when the editor is enabled. |
| Scene Direction | System and user templates for scene direction. | Card appears unless disabled in config; requires Narrative Director enabled and a ready model profile. |
| Summary prompts | Chapter summary template and prompt preview. | Card appears unless disabled in config; generating summaries requires Smart Context jobs and an eligible model profile. |
| Dynamic Lorebook prompts | Prompt template and preview for the Dynamic Lorebook writer. | In Full, automatic updates after a summary require a positive Lorebook entries limit in Smart Context and a working model. |
| Volume Rollover prompts | Template for preparing the next conversation volume. | Card appears when available and not disabled in config; editing the template does not trigger a rollover. |
| Service Tag Tool Schema | The tool name, description and JSON Schema for its arguments. For example, `{"type":"object","properties":{},"additionalProperties":false}` describes an empty argument object. Preview shows how the tool name, description, parameters and tool choice are sent to the provider. | Present on this tab; schema contents depend on the selected provider and tool mode. |

Beyond those six families, Global Instructions and Start Correction appear on the tab when enabled. The Context Pyramid card opens the [Context Pyramid editor](settings-context-pyramid.md), while [Prompt Router](prompt-router.md) opens as a standalone tool outside Experimental.

The Preset profiles switcher at the top of Experimental swaps a bundle of nine presets at once: Post History, Tool Prompt, Scene Direction, Summarizer, Dynamic Lorebook, Volume Rollover, Global Instructions, Start Correction, and the active Context Pyramid preset. Create another copies the current bundle into a new active profile (the first defaults to Profile 1), the pencil icon opens Rename profile, and Delete profile removes the bundle while keeping individual presets in their libraries.

#### Preview and placeholders

Preview behavior depends on the family: Instructions After Chat History and Scene Direction display the rendered instruction text; Summary prompts, Dynamic Lorebook prompts, and Volume Rollover prompts assemble a sample model request using context available for that task; and Service Tag Tool Schema shows delivery details and opens raw provider parameters on demand.

The editor lists the placeholders for the current family. For example, `{registered_names_list}` inserts character names wherever that placeholder is available. To customize a built-in template, copy it and add one rule while keeping its response format. Ask Summary to keep names and debts, Dynamic Lorebook to update a place when its owner changes, and Volume Rollover to open on the consequences of the last scene. In Instructions After Chat History, ask the model to leave decisions to the player. In Scene Direction, give the storyteller room to build toward the deadline. Open Preview to see the resulting request.

#### Independent toggles and retired editors

Presets guide how the model processes the chapter. The Lorebook entries setting in Smart Context → Summaries controls automatic Dynamic Lorebook updates.

The Markup, Speaker &amp; Service prompt presets editor is currently inactive, and presets saved there previously do not affect requests; there is also no separate Chat Tool Schema editor, because Service Tag Tool Schema controls tool delivery to the provider. Chat still detects and renders [Speaker Tags](chat-speaker-tags.md) whenever they appear in replies.

#### Recovering from errors

If a preset does not save, read the message beside the field, wait for the active save to finish, and verify that the name is filled in and length fits within the family's limits. Unavailable New or Clone buttons mean custom preset creation is disabled in config or their limit is reached.

If the preview is empty or misses expected context, check placeholders, the active preset, and the feature's own prerequisites: switching the active preset cannot replace a missing model, empty data, or a disabled module. For [Prompt Router](prompt-router.md) rules and game system settings, open their dedicated screens.

<a name="section-lifecycle"></a>

## Working with presets

Create a blank custom variant or copy an existing one with **Duplicate**. Selecting a row shows its text, while applying it requires clicking **Use**. System presets are protected from direct editing; stay within length limits and clear validation errors.

<a name="section-runtime"></a>

## Editor vs running feature

A template defines instructions for a future task, while execution depends on its own toggles and conditions. Disabling tool background jobs stops only those related processes and leaves other background jobs untouched. Tool schemas in Service Tag Tool Schema describe the provider delivery format and trigger nothing on save.

## See also

- [Context Pyramid](settings-context-pyramid.md)
- [Instructions and presets](instructions.md)
- [Prompt Preview](prompt-preview.md)
- [Feature Availability](availability.md)
