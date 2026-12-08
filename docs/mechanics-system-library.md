# Built-in mechanics

Built-in mechanics track story time, inventory, quests, and temporary conversation notes, and send one-off events and scenario statuses.

<a name="section-mechanics-system-library-open"></a>

## Open a built-in mechanic

1. In Gallery, open Custom Mechanics.
2. Under System, select Time, Inventory, Quest, Note, Event, or Scenario.
3. Review the description, Model commands list, and XML runtime change example.

Cards under System are read-only so you can check command syntax. If you need custom rules, create a definition under Custom using one of six types: Counter, Resource, Progression, Status markers, Collection, or Task tracker.

| Mechanic | What it stores or sends | How it behaves |
| --- | --- | --- |
| Time | The conversation's story clock. | Tracks story hours; commands start the clock or move it forward. |
| Inventory | Balances by item key. | Changes item quantity; removes the line at zero or below. |
| Quest | Built-in quest entries. | Creates a quest offer, moves it to active once accepted, then closes it with an outcome. Closing a quest does not add its reward to Inventory automatically. |
| Note | Temporary conversation notes. | Keeps text until replaced, deleted, or expired by story hours. |
| Event | A one-off action. | Fires a configured signal without creating persistent state. |
| Scenario | A scenario lifecycle signal. | Reports directive status to Narrative Director; has no state anchor of its own. |

Time, Inventory, Quest, and Note are inserted into the prompt through their anchors in Mechanics state template when the template itself is included via `{mechanics_state}`. Event and Scenario act as signals and do not appear in the state template. [How to show state and commands to the model](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

View the full Model commands list for built-in systems directly on their cards under System, and for custom mechanics open Command reference in the Prompt connection panel.

<a name="section-mechanics-system-library-quest"></a>

## Built-in Quest vs. custom Task tracker

Built-in Quest entries use offer cards, explicit acceptance, rewards, and the quest list in Persona Switcher. To start and close a built-in quest, the model uses the `<quest>` tag without a `track` attribute:

| Action | XML command | What happens |
| --- | --- | --- |
| Offer a quest | `<quest name="return_lost_ring_to_jeanne" status="active" reward="gold +80">Find and return Jeanne's lost ring.</quest>` | Creates an offer card with text and reward; the quest becomes active only after you explicitly accept it. |
| Close a quest | `<quest name="return_lost_ring_to_jeanne" status="completed" />` | Closes the quest with status completed (or failed, or cancelled). Closing a quest does not add the reward to Inventory: grant items with a separate `<item ... />` command. |

The custom Task tracker type is created as a separate Custom mechanic with its own key and a `track="key"` attribute in XML commands; its entries are stored separately from the built-in Quest list. [More about built-in quests and world state](mechanics.md#section-time).

<a name="section-extra-mechanics-system-note-mechanics-system-note-use"></a>

## Create, update, or delete a note

Open Custom Mechanics → System → Note to check Model commands. A repeat command with the same `name` replaces the note text and restarts its expiration timer from the current story clock.

| Action | XML command example | Result |
| --- | --- | --- |
| Create | `<note name="guard_shift" ttl="3h 20m">Oleg is guarding the eastern gate alone.</note>` | Saves a fact about the guard shift for 3 story hours and 20 minutes. |
| Update | `<note name="guard_shift" ttl="1h">Jeanne has joined Oleg at the eastern gate.</note>` | Replaces the text and sets a new 1-story-hour lifetime. |
| Delete | `<note name="guard_shift" />` | Immediately removes the note from current state (`<delete note="guard_shift" />` also works). |

> **Duration follows the story clock**
>
> TTL duration counts against World Clock, so story time must be initialized in the chat for Note to work. Expired notes leave state, and rolling chat history back can restore a previously active note.

<a name="section-extra-mechanics-system-note-mechanics-system-note-prompt"></a>

## How notes enter the prompt

Add the `{notes_block}` anchor to Mechanics state template: it outputs active notes with their remaining lifetime, and stays empty when no notes are active. The rendered template replaces `{mechanics_state}` in the prompt.

Active entries appear in Chat Settings → Systems → Mechanics Console → Runtime Notes. The `<note>` tags are stripped from the message text after processing and do not create a System update card.

<a name="section-extra-mechanics-system-event-mechanics-system-event-use"></a>

## What the signal looks like

Custom Mechanics → System → Event shows the command template `<event name="configured_command" />`. The card is a reference showing tag syntax: the example name refers to an action already configured in the app and does not create a new action in the library.

An Event command triggers one-time handling and stays in the event log, but creates no persistent state and has no anchor for Mechanics state template.

<a name="section-extra-mechanics-system-event-mechanics-system-event-limits"></a>

## When to pick another tool

If a change must accumulate or persist across turns as a number, pool, marker, list, or task, create a custom mechanic of the matching type. For story arc transitions, use Scenario; Event commands never automatically add anything to Inventory or Quest.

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
