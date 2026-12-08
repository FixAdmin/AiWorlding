# Custom Mechanics Types

Start from what needs to change during a scene: a single number, a capped pool, a tier, a marker, an item list, or a task chain.

<a name="section-custom-mechanics-types-choose"></a>

## Compare the six types

| Type | Best suited for | Key difference |
| --- | --- | --- |
| [Counter](custom-mechanics-types.md#section-extra-custom-mechanics-counter-custom-mechanics-counter-fields) | Reputation, debt, influence points. | Stores one number; optional minimum and maximum bounds. |
| [Resource](custom-mechanics-types.md#section-extra-custom-mechanics-resource-custom-mechanics-resource-fields) | Health, stamina, charge. | Current pool is capped by capacity and can change automatically with story time. |
| [Progression](custom-mechanics-types.md#section-extra-custom-mechanics-progression-custom-mechanics-progression-fields) | Experience, skill, trust rank. | Converts accumulated progress into a tier number and progress toward the next threshold. |
| [Status markers](custom-mechanics-types.md#section-extra-custom-mechanics-flags-custom-mechanics-flags-fields) | Poisoned, injured, key found. | Tracks presence or absence of named labels without numeric quantities. |
| [Collection](custom-mechanics-types.md#section-extra-custom-mechanics-collection-custom-mechanics-collection-fields) | Party gear, contacts, locations. | Maintains a named list of entries; optionally stores a quantity per entry. |
| [Task tracker](custom-mechanics-types.md#section-extra-custom-mechanics-quest-track-custom-mechanics-quest-track-fields) | Custom tasks with completion or failure. | Stores tasks with a key, description, and status separately from built-in quests. |

Any of the six types updates from model XML commands, and Resource can also drain or recover with story hours. Choosing a type sets the storage structure: if entries need quantities, use Collection; if presence alone is enough, use Status markers.

> **State lives separately from the definition**
>
> A definition sets rules and starting values, while current numbers and lists belong to the conversation. When you change a definition in the library, open chats keep their values; to start fresh under the new starting rules, click Reset state in Mechanics Console.

<a name="section-custom-mechanics-types-xml"></a>

## XML command examples for each type

Substitute your own Tag key in the XML command. The examples below show how the model updates each type; check current state in Mechanics Console.

| Type and example key | XML command | What happens |
| --- | --- | --- |
| Counter: reputation | `<stat name="reputation" add="15" />` | Adds 15 to reputation within the configured bounds. |
| Resource: stamina | `<stat name="stamina" add="-5" />` | Reduces the stamina pool by 5. |
| Progression: experience | `<stat name="experience" add="240" />` | Adds experience and carries excess into higher tiers. |
| Status markers: conditions | `<flag name="conditions" add="poisoned" />` | Adds the poisoned marker using the &lt;flag /> tag. |
| Collection: supplies | `<stat name="healing_potion" collection="supplies" add="2" />` | Places two potions into the supplies collection. |
| Task tracker: relic_hunt | `<quest name="find_relic" track="relic_hunt" status="completed" />` | Closes the find_relic task in the relic_hunt tracker as completed. |

Click Command reference in the editor for the full set of operations for your type, including setting an exact value, clearing, and removing. The key name in the command must match the definition's Tag key. Commands still apply even if the definition's anchor is not included in the current prompt.

<a name="section-custom-mechanics-types-common"></a>

## Shared definition fields

| Field | Purpose | Notes |
| --- | --- | --- |
| Name | Readable label in the library, System update cards, and console. | Display label; XML commands use Tag key. |
| Tag key | Connects the definition to model commands and the state anchor. | Set a short ASCII key, such as stamina. System and reserved keys cannot be used; the editor displays errors right next to the field. |
| Type | Selects one of the six storage models. | After editing an existing definition, check live values in the conversation and run Reset state if needed. |

To show current values to the model, include the shared `{mechanics_state}` anchor or an individual anchor like `{stamina_state}` in your prompt text. [How to show state and example commands](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

<a name="section-extra-custom-mechanics-counter-custom-mechanics-counter-fields"></a>

## Starting value and limits

| Field | What it sets | Default and bounds |
| --- | --- | --- |
| Starting value | The number at the start of a new chat or after Reset state. | Defaults to 0. Clamped to any configured minimum and maximum. |
| Minimum value | Lower limit of the number. | Blank removes the limit; 0 acts as a real lower bound. |
| Maximum value | Upper limit of the number. | Blank removes the limit; 0 acts as a real upper bound. |

On every change, Counter automatically clamps the result to the configured range. If world rules cap a value at 100, set the upper limit here: even if the model sends +200, exactly 100 is saved.

Counter does not change on its own as story time passes and does not display fractions or percentages. Use Resource if you need a pool with capacity, or Progression if growth should open tiers.

<a name="section-extra-custom-mechanics-counter-custom-mechanics-counter-example"></a>

## Example: reputation from −100 to 100

1. Create a Counter named Reputation with tag key reputation.
2. Leave Starting value at 0, set Minimum value to −100, and set Maximum value to 100.
3. Save the definition and open Mechanics Console in a conversation to view the current number.
4. To return the accumulated scale to zero under the current definition rules, click Reset state in Mechanics Console.

| Before | Command | Saved |
| --- | --- | --- |
| 0 | +15 | 15 |
| 15 | +200 | 100 (upper limit applied) |
| 100 | −150 | −50 |
| −50 | −100 | −100 (lower limit applied) |

New bounds apply to subsequent updates right after you save the definition. If you changed Starting value for an already running chat, the previous number stays in that chat; run Reset state separately to update the starting point in that conversation.

> **Resets and starting values in a live chat**
>
> Changing Starting value sets the start for new chats and resets. To bring an existing conversation to the new starting number, use Reset state in Mechanics Console.

<a name="section-extra-custom-mechanics-resource-custom-mechanics-resource-fields"></a>

## Pool, limits, and display format

| Field | What it sets | Default and limits |
| --- | --- | --- |
| Starting amount | Initial current amount. | Defaults to 100. Clamped between minimum and capacity. |
| Capacity | Initial capacity and upper limit of the pool. | Defaults to 100. Requires a positive number. |
| Minimum amount | Lower bound for the pool. | Defaults to 0. Clearing the field allows negative values. |
| Display format | How the pool appears in updates and the console. | Value / maximum, Percentage, or Value / maximum and percentage. The model still receives numbers. |

Any change keeps the amount between the minimum and current capacity. With capacity 100 and minimum 0, adding 30 to 90 gives exactly 100, and spending 120 leaves 0.

| Display format | How 75 out of 100 looks |
| --- | --- |
| Value / maximum | 75/100 |
| Percentage | 75% |
| Value / maximum and percentage | 75/100 (75%) |

Switching Display format changes only the UI text label; calculations and capacity remain unchanged.

<a name="section-extra-custom-mechanics-resource-custom-mechanics-resource-time"></a>

## Automatic drain or recovery over time

| Field | What it sets | How it works |
| --- | --- | --- |
| Change with story time | Enables pool changes when World Clock advances. | Off by default; turning it on opens rate and step-limit fields. |
| Change per story hour | Rate of change per story hour. | Negative values drain the pool, positive values restore it; 0 disables time-based change. |
| Maximum change per time step | Caps the change for a single time step. | Optional positive number. Explicit XML commands from the model are not capped by this threshold. |

Suppose stamina is 100 out of 100, minimum is 0, rate is −5 per story hour, and the step limit is 20. Skipping two hours lowers the pool by 10. Skipping ten hours would yield −50 by rate, but the step limit caps the drop at 20, leaving 80.

Partial hours are scaled proportionally: at −5 per hour, advancing 30 minutes subtracts 2.5. The fractional part is preserved internally even though the UI label rounds to whole numbers, so small drains may appear in the console only after a couple of short scenes.

> **Two separate update paths**
>
> Clock-driven shifts obey Maximum change per time step and Resource bounds. An explicit command in a model reply bypasses the time-step limit and relies only on minimum and capacity.

<a name="section-extra-custom-mechanics-resource-custom-mechanics-resource-example"></a>

## Setup example and checking after save

1. Create a Resource named Stamina with tag key stamina.
2. Set Starting amount and Capacity to 100, Minimum amount to 0, and Display format to Value / maximum and percentage.
3. Enable Change with story time, set −5 per hour, and set a step limit of 20.
4. Open Mechanics Console in the chat, verify the value, and reset the bar using Reset state if you want to start from the new starting numbers.

For a resource that should change only from events and commands, leave Change with story time off. If the value should be able to turn negative (such as temperature or an energy balance), clear Minimum amount; if no upper capacity is needed, use Counter.

> **Edits do not overwrite live state**
>
> Starting amount applies when the mechanic first appears in a chat and when you click Reset state. Editing Capacity or the rate updates definition rules; check Mechanics Console for the open chat's current balance.

<a name="section-extra-custom-mechanics-progression-custom-mechanics-progression-fields"></a>

## Configuring thresholds and labels

| Field | What it sets | Default and limits |
| --- | --- | --- |
| Progress required | Units required for the first tier increase. | Defaults to 100. Requires a positive number. |
| Tier requirements | How subsequent thresholds scale. | Same at every tier keeps one threshold for all tiers; Increases each tier raises the requirement linearly. |
| Increase per tier | How much is added to each new tier's threshold. | Appears in linear mode; a positive number grows thresholds, 0 keeps them identical. |
| Maximum tier | Upper tier ceiling. | Blank removes the ceiling; otherwise enter a whole number from 1 upward. |
| Tier name | UI tier label, such as Rank. | Defaults to Tier; leaving it blank shows only the number. |
| Display format | Appearance of the tier and progress label. | Tier and progress / required, Tier and percentage, or Progress / required. |

Every conversation starts at tier 1 with 0 progress; there are no separate starting fields for them. Switching Display format changes only formatting in the console and event cards, while tier and points within the tier are stored separately.

When an addition crosses a threshold, the remainder carries straight into the next tier. A negative change can roll the meter back to a previous tier. At Maximum tier, progress stops at that tier's full threshold and accumulates no further.

<a name="section-extra-custom-mechanics-progression-custom-mechanics-progression-example"></a>

## Example: a skill with linearly growing thresholds

With Same at every tier and base 100, gaining 240 units immediately yields Tier 3 and 40/100: two 100-point stages are complete, and 40 goes into the third.

If you choose Increases each tier with base 100 and increase 25, each tier requires more points:

| Tier | Needed for next transition | Total points to enter |
| --- | --- | --- |
| 1 | 100 | 0 |
| 2 | 125 | 100 |
| 3 | 150 | 225 |
| 4 | 175 | 375 |

In this setup, 240 points give Tier 3 with 15/150 remaining: the first 100 reached tier 2, another 125 reached tier 3, and the remaining 15 went into the new stage. Adding 160 more moves to Tier 4 with 25/175. Subtracting 200 afterward lowers total progress to 200 and drops the meter back to Tier 2 at 100/125. The meter never drops below Tier 1 with zero.

With Maximum tier = 3, the meter climbs to Tier 3 and stops at 150/150. Under Same at every tier, Increase per tier has no effect on thresholds.

> **Choosing a growth mode**
>
> Increase per tier applies only when Increases each tier is active. When Same at every tier is selected, all transitions use the base Progress required number.

<a name="section-extra-custom-mechanics-progression-custom-mechanics-progression-apply"></a>

## Updating and resetting state

When the model sends a `<stat ... />` command, points are added or subtracted and the tier is recalculated. Threshold edits in the library set the new calculation rules right away; to restart accumulation from tier 1 in an open chat, click Reset state in Mechanics Console.

For a simple numeric scale without stages, choose Counter; for a spendable pool, choose Resource.

<a name="section-extra-custom-mechanics-flags-custom-mechanics-flags-fields"></a>

## Managing the marker list

| Field | What it sets | Default and limits |
| --- | --- | --- |
| Allowed markers | Comma-separated allowed marker names. | Empty by default. Acts as an allowlist when creating new markers is turned off. |
| Allow new markers | Lets the model add names not in the list. | Enabled by default. When turned off, Allowed markers must list at least one marker; unrecognized names are rejected. |

Unlike numeric types, Status markers has no quantities and no separate display format. Adding a marker that is already active creates no duplicate, and a remove command clears the marker completely. In XML runtime, markers update through the `<flag ... />` tag.

Write a short comma-separated list like `poisoned, injured, exhausted` and disable Allow new markers so accidental synonyms do not enter state. Use consistent key spelling in the definition and your model prompts: the editor does not normalize casing or spaces automatically.

<a name="section-extra-custom-mechanics-flags-custom-mechanics-flags-example"></a>

## Example: character conditions

1. Create a definition named Character conditions with tag key conditions and type Status markers.
2. List poisoned, injured, exhausted in Allowed markers.
3. Turn off Allow new markers so stray words do not become new flags.
4. Open Mechanics Console to see active markers, and use Reset state when you need to clear the set.

During a scene, `<flag name="conditions" add="poisoned" />` sets the marker, and after healing a command with `remove="poisoned"` removes it. Trying to add `unknown_marker` while the list is closed is rejected.

<a name="section-extra-custom-mechanics-flags-custom-mechanics-flags-state"></a>

## State in conversations and prompts

A new Status markers state is always empty. Editing Allowed markers changes validation for future commands and does not erase markers already active in a chat; to clear the entire set in the current conversation, run Reset state in Mechanics Console or delete individual markers there.

To let the model see active markers, add an anchor such as `{conditions_state}` to the state template or card instructions. [How to show state in the prompt](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

<a name="section-extra-custom-mechanics-collection-custom-mechanics-collection-fields"></a>

## Entry names and quantities

| Field | What it sets | Default and limits |
| --- | --- | --- |
| Allow quantities | Allows specifying a quantity above 1 in commands and shows the count in the UI. | Enabled by default. When disabled, additions and removals accept only 1, and set accepts 0 or 1. |
| Maximum entry name length | Character limit for each entry's name. | Defaults to 80 characters. Limits one name's length; does not limit the total number of entries in the collection. |

A collection starts empty. Each entry is keyed by its name: for example, "healing_potion" and "rope" are stored separately. With quantities enabled, adding again sums the count, spending reduces it, and dropping to zero removes the entry from the list.

> **Disabling Allow quantities hides counts without deduplicating additions**
>
> If you turn off Allow quantities, adding the same entry by 1 twice still accumulates an internal count of 2, even though the UI does not show the number. A single removal drops it to 1, keeping the line in place. To remove an entry completely in one step, delete it by key or set quantity to 0; if you want pure present/absent states, use Status markers.

If an entry is longer than Maximum entry name length, the update is rejected. There is no separate cap on the number of distinct entries inside a collection.

<a name="section-extra-custom-mechanics-collection-custom-mechanics-collection-example"></a>

## Example: camp supplies

1. Create a Collection named Supplies with tag key supplies.
2. Keep Allow quantities enabled so potions and torches are counted by unit.
3. Adjust Maximum entry name length if needed so names do not turn into long descriptions.
4. Verify entries and quantities in Mechanics Console; if the list needs to be cleared completely for a chat, use Reset state.

| Operation on healing_potion | Remaining in collection |
| --- | --- |
| Add 2 to an empty collection | 2 |
| Add 1 more | 3 |
| Spend 1 | 2 |
| Spend 5 | 0 (entry removed) |

A set command like `set="4"` immediately replaces the current number with 4 regardless of whether it was 2 or 10. Remaining counts never drop below zero.

<a name="section-extra-custom-mechanics-collection-custom-mechanics-collection-state"></a>

## Collection state and neighboring types

Changing settings in the library affects only future commands and does not rewrite the chat's existing list. In Mechanics Console, you can delete an individual collection entry or reset the whole list via Reset state.

If entries should have a description and completion outcome instead of a quantity, pick Task tracker. If a binary marker without a counter is enough, use Status markers.

<a name="section-extra-custom-mechanics-quest-track-custom-mechanics-quest-track-fields"></a>

## How entries work

Beyond the shared Name and Tag key fields, Task tracker has no extra settings fields in the editor. The initial list is empty; each new task is saved under its own persistent key and can carry a short description.

| Task status | Meaning | How it appears in UI and prompt |
| --- | --- | --- |
| active | The task is open and has no final outcome yet. | Marked as active in Mechanics Console; no final outcome is emitted in the model state. |
| completed | The task was completed. | Gets final outcome="completed". |
| failed | The task failed. | Gets final outcome="failed". |
| cancelled | The task was cancelled. | Gets final outcome="cancelled". |

A custom Task tracker operates separately from built-in Quest (Quests): its XML commands include a `track="key"` attribute, it has no `reward` field, and its tasks do not appear in offer cards or the Quests list in Persona Switcher.

If you need a list of items with quantities instead of tasks with outcomes, choose Collection.

<a name="section-extra-custom-mechanics-quest-track-custom-mechanics-quest-track-example"></a>

## Example: relic hunt

1. Create a Task tracker named Relic hunt with tag key relic_hunt.
2. The list starts empty; the first task appears after an XML command using the tracker key.
3. Use a persistent task key like find_relic and a short description so the model updates that specific entry.
4. After finishing with completed, failed, or cancelled, check the outcome in Mechanics Console; to clear the whole tracker in a chat, run Reset state.

While the task is active, the entry stores its key, description, and active status. When the scene wraps up, a command with the same `find_relic` key changes the status to completed (or another final outcome) without touching neighboring tasks.

> **Final statuses and rewards**
>
> Task tracker accepts three final outcomes: completed, failed, and cancelled. Unlike built-in Quest, this type has no reward field, so the model must grant items using a separate command.

<a name="section-extra-custom-mechanics-quest-track-custom-mechanics-quest-track-state"></a>

## Checking in the console and passing into prompts

The current task list for the selected chat is visible in Mechanics Console. There you can close or delete a single task or clear the entire list with the Reset state button while keeping the definition in the library. These entries do not appear in the built-in Quests list.

To keep the model aware of active tasks, add an anchor such as `{relic_hunt_state}` to Mechanics state template or card text and check the assembled prompt in Prompt Preview.

## See also

- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Enabling Mechanics](mechanics-controls.md)
- [Mechanics Console](mechanics-state-console.md)
