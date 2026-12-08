# Mechanics Console

Shows live values for inventory, quests, custom mechanics, Runtime Notes, and apply errors for the open conversation.

<a name="section-mechanics-console-open"></a>

## What the selected chat's panel shows

Open Chat Settings → Systems and expand Mechanics Console. The panel displays state specifically for the open conversation: Inventory items, active quests and pending rewards, temporary Runtime Notes, and custom mechanics.

*Expanded Mechanics Console in Chat Settings → Systems: Inventory, Quests, Runtime Notes, and Custom Mechanics sections with reset and delete buttons.*

Custom mechanics in the console are filtered to keys included in the current prompt (visible in Prompt Preview). If your mechanic does not appear in the list, add its anchor to the prompt first: the stored values are not lost when filtered. If the prompt contains a nonexistent key like `{missing_state}`, the panel warns with `Mechanic not found`.

The story clock opens via World Clock in the chat header, and items and quests are also accessible in Persona Switcher.

<a name="section-mechanics-console-states"></a>

## Live values and Reset state

Each custom mechanic row shows its display name and current value in this conversation: the number for Counter, balance and cap for Resource, tier and progress for Progression, active labels for Status markers, entries for Collection, and tasks with status for Task tracker.

The reset button on a row (the Reset state action) clears that mechanic's live state in the open chat and restores the starting values from its definition in the Gallery library or the This character tab of an AIWORLDING card. The definition itself in the library or on the card is not changed. For Status markers, Collection, and Task tracker, you can also delete individual entries by key.

> **Resets apply only to the open chat**
>
> Resetting or deleting an entry immediately changes conversation state and affects subsequent model requests. Check the chat title before confirming.

<a name="section-mechanics-console-notes"></a>

## Runtime Notes and processing errors

The Runtime Notes section lists temporary context notes, remaining lifetime in story hours, and any load failures. They are stored separately from regular chat messages. Deleting a note requires confirmation; if the story reason for the note still holds, later updates can recreate it.

If a processing error appears next to an entry, that change did not apply. Read the message and support code on that row and refresh the panel before repeating a turn.

<a name="section-mechanics-console-inventory-quests"></a>

## Items and quests in Persona Switcher

Removing an item or quest via Persona Switcher takes effect right away with no confirmation dialog, so check the entry name before clicking.

If reply text promises an item, quest, or time jump, but neither a System update card nor Mechanics Console recorded any change, rely on the live state in the panel and verify the XML command format.

## See also

- [Enabling Mechanics](mechanics-controls.md)
- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Game Mechanics](mechanics.md)
