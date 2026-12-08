# Game Mechanics

Mechanics keep exact track of story events: the in-game clock, items, quests, and your custom stats.

<a name="section-what-are-mechanics"></a>

## What game mechanics are

Mechanics track story facts separately from freeform prose: in-game time, inventory items, quests, and custom stats. You can always see which updates actually took effect.

A character saying "take this coin" stays part of the narration. Your inventory count changes only when a recognized XML command runs in the same reply. If prose and counters disagree, check the [command format](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select) and inspect Mechanics Console.

A manual reset in Mechanics Console clears only the current chat's state; the mechanic definition stays in your library.

<a name="section-mechanics-relations"></a>

## World state, skills, and story plans

World state stores current facts, persona skills describe your character's abilities, and Narrative Director holds the current story goal. A skill helps carry out an action, an arc leads up to a locked chest, and inventory confirms the loot you took.

When you fork a branch or roll over to a new volume, portable state moves along with the story. Before resetting or editing a mechanic, check which conversation is open.

<a name="section-custom-mechanics-meaning"></a>

## What Custom Mechanics are for

Custom Mechanics let you define your own scene rules: guild standing, stamina, discovered clues, or a task list. The definition sets the data type and valid bounds, while values are tracked separately per chat.

If a stat shows up in the panel but the model ignores it, open Prompt Preview and check whether its state anchor is included in your prompt.

Start with a simple setup: a couple of focused stats behave more predictably than a dozen overlapping rules.

<a name="section-persona-skills"></a>

## Persona skills

### Persona and skills

Open Persona Switcher in the chat header and pick the persona you want, or choose none. Your choice applies only to that conversation.

Switching personas affects future model requests without changing messages already sent.

#### Use a skill

1. Create a skill in the persona's profile: fill in Name, Instruction, and optionally an avatar and Cooldown, then wait for it to save.
2. Select that persona in Persona Switcher for the chat and type your message.
3. Hold the Send button for about two seconds until the skills list opens (a short click sends the message right away).
4. Pick a ready skill; the list closes and the input box highlights. To clear the selection before sending, click the X button next to Send.
5. Click Send briefly to include the skill's instruction with your turn.

A sent message with an applied skill displays a bar showing its name and avatar; hover or focus it to read the instruction. Armed skill selection is stored per conversation and per persona.

Cooldown is measured on the in-game clock and starts only after the assistant reply completes successfully: stopping or failing a reply does not start cooldown. If saving the selection fails, the list stays open so you can try again. Check world state afterward to verify any effects.

[Creating skills, Cooldown, and D20 checks](personas.md#section-skills)

<a name="section-mechanics-topic-map"></a>

## What you can configure and where it's covered

| Mechanic | What it tracks | Detailed guide |
| --- | --- | --- |
| Inventory | Items and quantities in the current chat. | [Inventory: items, usage, and checking state](mechanics-inventory.md) |
| Time / World Clock | In-story days and time of day, clock steps, and time-based rules. | [In-game time and World Clock](mechanics-time.md) |
| Custom Mechanics | Your own counters, resources, levels, markers, collections, and task lists. | [All six custom mechanic types](custom-mechanics-types.md) |
| Definitions library | Name, key, starting values, and rules for a custom mechanic. | [Creating and configuring Custom Mechanics](mechanics-custom-authoring.md) |
| Mechanics Console | Active state in the open chat and state resets. | [Viewing, resetting, and deleting state](mechanics-state-console.md) |
| Model instructions | Which commands and values go into the prompt. | [Command format and state template](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select) |

<a name="section-time"></a>

## World state: time, items, and quests

### World state

Once time is set in a conversation, World Clock appears in the header. It shows the day and time for that specific chat and advances with story events or manual commands.

#### Read the System update card

The System update card under an assistant reply lists applied changes to time, items, quests, and custom mechanics. Compact chips wrap inline and belong to the selected reply variant; reopening a chat does not replay the card animation.

Verify final values in World Clock, Persona Switcher, and Mechanics Console.

#### View and delete items and quests

Persona Switcher shows this chat's item and built-in quest lists, where you can remove any entry. Removal happens immediately without a confirmation dialog, so check the name before clicking.

A pending quest offer card shows its description, reward, and a Decline button. Clicking Suggested Reply does not accept the quest.

> **Manage quests through the quest card**
>
> If the accept action on the card isn't available, typing a reply in chat is not a substitute for accepting it.

<a name="section-inventory"></a>

## Inventory

Shows tracked items and remaining counts. If the model mentions an item in prose, check the System update card. See [XML runtime](xml-runtime.md) for the command format.

*Example: a command adds gold, and the System update card shows Inventory +3.*

<a name="section-quests"></a>

## Quests

Offered and accepted quests have different statuses. You can reject a new offer card with Decline; accepting, progress steps, and rewards appear in quest state.

*Pending quest offer: The North Gate, 3 gold reward, and the Decline button.*

<a name="section-custom"></a>

## Custom mechanics

In the Custom Mechanics library, you create definitions across six types and configure the shared state template sent in requests.

<a name="section-manual"></a>

## Manual edits in Mechanics Console

In **Mechanics Console**, you can view current values, read and delete Runtime Notes, reset an individual mechanic with Reset state, and delete entries by key. Resetting clears only data in the current chat; the mechanic definition stays in your library.

> **Check which chat is open before deleting**
>
> Make sure you are in the right conversation and have selected the right entry. A deleted Runtime Note can reappear later if its cause in the story is still active.

## See also

- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Mechanics Console](mechanics-state-console.md)
- [Personas](personas.md)
- [AIWORLDING Cards](aiworlding-cards.md)
- [Narrative Director](narrative.md)
- [Conversation branching](branches.md)
