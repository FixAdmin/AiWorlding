# Built-in mechanics

Built-in mechanics track story time, inventory, quests, and temporary conversation notes, and report scenario status.

<a name="section-mechanics-system-library-open"></a>

## Open a built-in mechanic

1. In Gallery, open Custom Mechanics.
2. Under System, select Time, Inventory, Quest, Note, or Scenario.
3. Review the description, Model commands list, and XML runtime change example.

Cards under System are read-only so you can check command syntax. If you need custom rules, create a definition under Custom using one of six types: Counter, Resource, Progression, Status markers, Collection, or Task tracker.

| Mechanic | What it stores or sends | How it behaves |
| --- | --- | --- |
| Time | The conversation's story clock. | Tracks story hours; commands start the clock or move it forward. |
| Inventory | Balances by item key. | Changes item quantity; removes the line at zero or below. |
| Quest | Built-in quest entries. | Creates a quest offer, moves it to active once accepted, then closes it with an outcome. Closing a quest does not add its reward to Inventory automatically. |
| Note | Temporary conversation notes. | Keeps text until replaced, deleted, or expired by story hours. |
| Scenario | A scenario lifecycle signal. | Reports directive status to Narrative Director; has no state anchor of its own. |

Time, Inventory, Quest, and Note are inserted into the prompt through their anchors in Mechanics state template when the template itself is included via `{mechanics_state}`. Scenario reports directive status to Narrative Director. [How to show state and commands to the model](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

View the full Model commands list for built-in systems directly on their cards under System, and for custom mechanics open Command reference in the Prompt connection panel.

<a name="section-mechanics-system-library-quest"></a>

## Built-in Quest vs. custom Task tracker

Quest's built-in tasks work with offer cards, explicit acceptance, awards, and a list of quests in Persona Switcher. `<quest>` without an attribute `track`:

| The action | XML command | What's going on? |
| --- | --- | --- |
| Provide a query | `<quest name="restore_north_relay" status="active" reward="credits +150">Replace the blown fuse on the north relay.</quest>` , please . | It creates an offer card with the text and the award; the quiz becomes active only after you have explicitly accepted it. |
| Closing the query | `<quest name="restore_north_relay" status="completed" />` | Closes the completed (or failed, or cancelled) quiz. Closing the quiz does not add an award to the Inventory: assign items by a separate `<item ... />` command. |

The user type of Task tracker is set as a separate Custom mechanic with its own key and `track="key"` attribute in XML commands; its records are stored separately from the built-in Quest list. [More about the tasks and the state of the world](mechanics.md#section-time).

<a name="section-extra-mechanics-system-note-mechanics-system-note-use"></a>

## Create, update, or delete a note

Open Custom Mechanics → System → Note to check the Model commands. A repeat command with the same name as `name` replaces the text of the note and restarts the timing from the current history hours.

| The action | Example of XML command | The result |
| --- | --- | --- |
| Creating | `<note name="night_dispatch" ttl="3h 20m">Pavel is alone at dispatch until 02:00.</note>` , please . | It keeps watch information for 3 hours and 20 minutes. |
| Updating it | `<note name="night_dispatch" ttl="1h">Another dispatcher has relieved Pavel. Call the dispatch desk.</note>` , please . | Replaces the text and sets a new one-hour game deadline. |
| Remove it | `<note name="night_dispatch" />` | Removes the note from the current state immediately (also works with the `<delete note="night_dispatch" />` tag). |

> **Time follows game hours .**
>
> The TTL length is calculated by World Clock, so for Note to work in the chat, the game time must be initialized.

<a name="section-extra-mechanics-system-note-mechanics-system-note-prompt"></a>

## How notes enter the prompt

Add the `{notes_block}` anchor to Mechanics state template: it outputs active notes with their remaining lifetime, and stays empty when no notes are active. The rendered template replaces `{mechanics_state}` in the prompt.

Active entries appear in Chat Settings → Systems → Mechanics Console → Runtime Notes. The `<note>` tags are stripped from the message text after processing and do not create a System update card.

<a name="section-extra-mechanics-system-scenario-mechanics-system-scenario-status"></a>

## Available status signals

| Status | Meaning |
| --- | --- |
| awaiting | The expected event has not happened yet: the current directive stays open and continues guiding the scene. `<scenario status="awaiting" />` |
| fulfilled | The current directive is complete with its conditions met; the planner can move to the next step. `<scenario status="fulfilled" />` |
| cancelled | Cancels the current directive and the entire active arc. `<scenario status="cancelled" />` |

You can see the full list of examples under Custom Mechanics → System → Scenario (the `<arc_directive status="..." />` tag is also accepted in XML). The `fulfilled` and `cancelled` statuses drive the arc lifecycle managed by Narrative Director.

> **No separate state**
>
> Scenario does not create mechanic state and has no anchor for Mechanics state template; the command sends its signal directly to Narrative Director.

<a name="section-extra-mechanics-system-scenario-mechanics-system-scenario-scope"></a>

## Signals vs. planner toggles

The Scenario command only reports the outcome of the current scene. Enabling the planner, auto-planning, and deadline waiting are configured separately in Narrative Director settings; see [Narrative Director settings](mechanics-controls.md#section-mechanics-controls-narrative).

## See also

- [Enabling Mechanics](mechanics-controls.md)
- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Mechanics Console](mechanics-state-console.md)
