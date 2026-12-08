# Creating Custom Mechanics

A definition sets the data shape and allowed bounds, while live values are stored separately per conversation.

<a name="section-mechanics-custom-library"></a>

## Open the library or a character card

1. In Gallery, open Custom Mechanics.
2. Select an existing custom mechanic or click Create.
3. Specify the data type, a clear name, a short Tag key, and the options for that type.
4. Check the preview and example commands; changes save automatically.

*Custom Mechanic editor (Resource type): Name, Type, Tag key fields, test delta in Example change, and the {stamina_state} anchor under Prompt connection.*

System mechanics in the System group are read-only so you can verify command syntax. Custom definitions can be created freely; if autosave pauses due to a field error, fix the field and click Retry.

In the shared Gallery library, mechanics work without assigning them to individual chats. When you edit an AIWORLDING card (the Custom Mechanics tab labeled This character), definitions are saved inside that card: each mechanic there has its own Enable/Disable toggle and its own State template. When a key on a card matches a key from the shared library, conversations with that character follow the card's definition, even if that mechanic is disabled on the card.

<a name="section-mechanics-custom-command-reference"></a>

## Get commands for the selected type

In the Prompt connection panel on the right side of the editor, click Command reference. It immediately shows valid XML commands for your type: how to add a number, set an exact value, add a marker, or close a custom task.

Choose Type and fill in the settings first, then open the preview. Copy the command you need into any card field or instruction included in the prompt; viewing the reference does not change chat state. [Where to write command formatting rules](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

<a name="section-mechanics-custom-types"></a>

## Choose one of the six types

| Type | When to use it | Key fields |
| --- | --- | --- |
| Counter | A single number, such as reputation or debt. | Starting value sets the initial value; Minimum and Maximum bound values. Leaving a field blank leaves that side open, while zero works as a real bound. |
| Resource | A pool with a capacity, such as health or stamina. | Starting amount and Capacity set the initial balance and cap; Minimum amount limits drops. Display format changes only the UI label; the model receives numbers. |
| Progression | A tier and accumulated experience toward the next threshold. | Progress required sets stage size; Tier requirements switches between constant and linear growth; Increase per tier and Maximum tier configure steps and ceiling. |
| Status markers | A set of named states, such as clues or effects. | Allowed markers lists permitted names; Allow new markers controls whether new labels can be created. |
| Collection | A named list of entries, such as supplies or contacts. | Allow quantities enables counts on entries; Maximum entry name length caps each entry key. |
| Task tracker | A custom list of tasks with completion status. | Tracks tasks by key separately from built-in Quest entries; each entry appears in Mechanics Console. |

Available fields depend on the type. For example, Resource can enable Change with story time: a negative rate per story hour drains the pool as the clock moves and a positive rate restores it, while Maximum change per time step caps only that automatic step; explicit commands in text ignore it.

[The detailed breakdown of the six Custom Mechanics types](custom-mechanics-types.md) covers all fields, calculation formulas, and XML command examples.

<a name="section-mechanics-custom-identity"></a>

## Shared definition fields

| Field | What it configures |
| --- | --- |
| Name | The mechanic name in the library, System update cards, and Mechanics Console. |
| Tag key | A short identifier key for XML commands and the state anchor. For example, key stamina gives anchor {stamina_state}. |
| Type | The data model and rule set. |
| Tier name | The tier label for Progression, such as "Rank" or "Circle". |
| Display format | How numbers appear for Resource and Progression in the UI. |
| Maximum entry name length | Character limit for a single entry name in Collection. |

<a name="section-mechanics-custom-template"></a>

## Configure Mechanics state template

The State template button opens the shared template that replaces the `{mechanics_state}` anchor. It gathers current time, inventory, built-in quests, notes, and any custom states you include. Starting numbers are stored in each definition's fields and do not depend on the template text.

| Anchor | What it inserts |
| --- | --- |
| {time_now_line} | The current story time line. |
| {inventory_now_block} | The built-in Inventory item list. |
| {quests_now_block} | Current built-in Quest tasks. |
| {notes_block} | Active Runtime Notes. |
| {key_state} | The state of the custom mechanic with that Tag key. |

Only anchors explicitly written into the template appear in the final block. Click Reset to restore the app's default template text; values in open conversations are not reset. [See a ready-made example for a character card](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-anchors).

<a name="section-mechanics-custom-maintenance"></a>

## Editing and deleting without losing chats

The editor displays autosave status and highlights validation errors. If an edit failed to save, fix the highlighted field and wait for the green status. System cards in the System group cannot be edited: create a new mechanic for custom rules.

The editor has no separate archive action. Deleting a definition requires confirmation and erases it permanently, whereas Reset state inside a chat clears only live values for that conversation.

> **Deleting a definition**
>
> Make sure you no longer need the selected mechanic before deleting it: a deleted definition cannot be restored in the editor.

## See also

- [Enabling Mechanics](mechanics-controls.md)
- [Mechanics Console](mechanics-state-console.md)
