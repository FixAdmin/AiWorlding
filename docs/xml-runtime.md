# XML runtime

XML runtime links spoken lines to speakers and updates world state from model commands. When a tag is missing or malformed, fallback rules apply.

<a name="section-xml-runtime-purpose"></a>

## How an XML runtime reply is structured

Speech markup uses a speaker tag like `<p speaker="Mara">Here are your three coins.</p>`, while state updates use commands like `<item name="gold" add="3" />`. Speaker tags and mechanics commands work independently of each other. For an example of a System update card, see [Inventory](mechanics.md#section-inventory).

Multiple commands can be grouped inside a `<runtime>…</runtime>` block, though standalone supported tags inside reply text are also recognized. Arbitrary invented tags are ignored by the engine; collections and custom tasks are also written only via the `collection` and `track` attributes inside `<stat>` and `<quest>`.

| XML tag | Applies to | Short example |
| --- | --- | --- |
| `<time>` | Story time (Time) | `<time set="09:00" />`, `<time add="30m" />` |
| `<item>` | Built-in Inventory | `<item name="gold" add="3" />`, `remove="1"`, `set="10"` |
| `<quest>` | Built-in Quest and custom Task tracker | `<quest name="ring" status="active" reward="gold +80">…</quest>`; with `track="key"` for Task tracker |
| `<note>` and `<delete>` | Temporary Runtime Notes | `<note name="guard_shift" ttl="2h">…</note>`, `<delete note="guard_shift" />` |
| `<stat>` | Counter, Resource, Progression, and Collection | `<stat name="reputation" add="5" />`, `<stat name="potion" collection="bag" add="2" />` |
| `<flag>` | Status markers | `<flag name="conditions" add="poisoned" />`, `remove`, `clear="true"` |
| `<arc_directive>` / `<scenario>` | Narrative Director directives | `<scenario status="awaiting\|fulfilled\|cancelled" />` |
| `<instruction>` | Prompt Router routes | `<instruction activate="combat" />`, `<instruction status="cancelled" />` |
| `<event>` | Configured Event action | `<event name="configured_command" />` |

To have the model write the tags you need, add examples and conditions to any card field included in the prompt ([where to write command formatting rules](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select)), and under Chat Settings → Systems → Narrative Director → Runtime mode select XML runtime. After a reply arrives, inspect Prompt Preview and Mechanics Console.

<a name="section-xml-runtime-missing"></a>

## Fallback when a command is missing

| Missing from reply | What the app does |
| --- | --- |
| Inventory command | The item list and quantities remain unchanged, even if a character hands over coins in prose. |
| Custom Mechanics command | Custom values keep their old numbers and state. Only a Resource with a time-based rate changes along with the clock. |
| Time command in a normal reply | The character's Turn Time or the default step runs. Missing items and other commands are not inferred. |
| Scenario completion signal | The active Narrative Director directive stays open until a valid outcome arrives or its story deadline expires. |
| speaker attribute | The line has no explicitly assigned speaker. Visual reading cues do not write XML back into saved text. |

Fallbacks do not cover every command: the clock moves forward five minutes via Turn Time, whereas coins promised in prose without an `<item>` tag never reach the inventory. Always confirm results in the state panels.

<a name="section-xml-runtime-invalid"></a>

## What happens when a command has an error

All XML commands in a single reply are validated together as one batch. If one tag has a syntax error, an unknown attribute, or an unsupported name, the engine may reject the whole batch along with valid commands beside it.

After rejection, service XML is often stripped from the visible message, while System update cards appear only for Inventory, Quest, and Custom Mechanics events that actually applied. If a command tag vanished from the reply without a System update card or updated console numbers, the command did not execute.

When reply processing continues without a valid `<time>` tag, the clock gets the standard Turn Time step. After an error, inspect Inventory, World Clock, Mechanics Console, and Narrative Director status separately.

> **Check state before retrying**
>
> If an error appears, verify syntax in Model commands or Command reference and update your model instructions. Before retrying an action, inspect current values so you do not grant an item or points twice.

<a name="section-xml-runtime-related"></a>

## Where specific fallback rules are covered

For story time, see [Turn Time and time fallbacks](mechanics-time.md#section-mechanics-time-fallbacks); for the story planner, see [Narrative Director fallbacks and recovery](narrative.md#section-extra-narrative-fallbacks-narrative-fallbacks-settings); and for speaker markup, see [the Speaker Tags guide](chat-speaker-tags.md).

## See also

- [In-game Time (Time)](mechanics-time.md)
- [Inventory](mechanics-inventory.md)
- [Custom Mechanics Types](custom-mechanics-types.md)
- [Speaker Tags](chat-speaker-tags.md)
- [Narrative Director](narrative.md)
