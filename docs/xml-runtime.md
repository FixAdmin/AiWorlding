# XML runtime

XML runtime links spoken lines to speakers and updates world state from model commands. When a tag is missing or malformed, fallback rules apply.

<a name="section-xml-runtime-purpose"></a>

## How an XML runtime reply is structured

Use `<p speaker="Hanna">They brought three fuses.</p>` to mark dialogue and `<item name="spare_fuse" add="3" />` to update inventory. Speaker tags and game commands are processed independently. The [Inventory guide](mechanics-inventory.md) shows a System update card.

Commands can appear as individual tags in the reply. The `<runtime>…</runtime>` wrapper is optional. Use `collection` on `<stat>` for collections and `track` on `<quest>` for custom tasks.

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

To have the model write the tags you need, add examples and conditions to any card field included in the prompt ([where to write command formatting rules](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select)), and under Chat Settings → Systems → Narrative Director → Runtime mode select XML runtime. After a reply arrives, inspect Prompt Preview and Mechanics Console.

<a name="section-turn-examples"></a>

## Two turns with XML commands

### The Sector B airlock

> I fit a spare oxygen cell and head for the outer airlock.

It takes forty-five minutes to reach the airlock. The panel shows a storm warning. The outer door will lock in two hours.

```xml
<time add="45m" />
<item name="oxygen_cell" remove="1" />
<note name="airlock_window" ttl="2h">The Sector B outer airlock will lock in two hours.</note>
```

The engine advances the clock 45 minutes, removes the cell from inventory, and saves the note. A template with `{notes_block}` passes on the warning and remaining time. After two in-game hours the note drops out of the block. The narrator plays out the door locking.

### The bartender’s call

The player sends the suggested reply “Check when the call came in” with `[interrogation 1d20+3 dc=15 adv]`. The engine rolls before the narrator answers. In this variant, the check succeeds.

> The bartender checks the log. “The call came later. Two in the morning. Pier four.”

```xml
<note name="dock_meeting" ttl="4h">The case changes hands at 02:00 on pier 4.</note>
<instruction activate="investigation" />
```

The note carries the time and place forward. If the route with activation command `investigation` is enabled in Prompt Router, its instructions appear in the next request.

<a name="section-xml-runtime-missing"></a>

## Fallback when a command is missing

| What's not to blame? | What the app does |
| --- | --- |
| Inventory teams | The list and the number of items remain the same even if the character in the text has stretched out the coins. |
| Custom Mechanics teams | The user performance remains the same, and only the Resource will move with the speed of time. |
| Time commands in normal response | When Runtime Fallbacks is turned on, the engine uses Turn Time's character or the general app step. |
| Scenario signal about completion | Narrative Director's Active Directory remains open until the end of the game. |
| The speaker seals | The replica has no clearly designated speaker. Visual reading cues don't add XML to the saved text. |

For example, if Runtime Fallbacks is turned on and the five-minute step of the clock moves from 09:00 to 09:05, the promised coins will only be in inventory on `<item>`'s accepted command.

<a name="section-xml-runtime-invalid"></a>

## What happens when a command has an error

XML runtime reads recognizable commands in order. A record with an incorrect parameter or a conflict between commands can leave the neighboring correct commands in force. If the tag is damaged so that the tag cannot be distinguished, the application will not receive a command from it. `key &amp; пропуск`to keep the key &amp; apos; pass.

After the deviation, the service XML is often cut out of the visible text, but the System update card appears only for real-world Inventory, Quest and Custom Mechanics events. If the command tag is missing from the replica, and there are no System update cards or updated numbers in the console, the command does not work.

If the response continues to be processed without an allowable tag `<time>`, the spare step Turn Time only applies to the Runtime FallbacksAfter the error, check the inventory. World Clock, Mechanics Console and status Narrative Director I'm going to do this one by one.

> **Check before repeating**
>
> If you see an error, check the syntax in Model commands or Command reference and correct the model instructions. Before you start again, check the current values so you don't accidentally count the object or score twice.

<a name="section-xml-runtime-related"></a>

## Where specific fallback rules are covered

For story time, see [Turn Time and time fallbacks](mechanics-time.md#section-mechanics-time-fallbacks); for the story planner, see [Narrative Director fallbacks and recovery](narrative.md#section-extra-narrative-fallbacks-narrative-fallbacks-settings); and for speaker markup, see [the Speaker Tags guide](chat-speaker-tags.md).

## See also

- [In-game Time (Time)](mechanics-time.md)
- [Inventory](mechanics-inventory.md)
- [Custom Mechanics Types](custom-mechanics-types.md)
- [Speaker Tags](chat-speaker-tags.md)
- [Narrative Director](narrative.md)
