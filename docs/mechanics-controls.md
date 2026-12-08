# Enabling Mechanics

Game mechanics update conversation state from XML commands in model replies. Controls are split between the global command format, Narrative Director settings, and your prompt text.

<a name="section-mechanics-controls-map"></a>

## Where each setting lives

To use the commands covered in this guide, choose XML runtime. Narrative Director is turned on per conversation, while the model reads command rules and current values from the prompt text. [How to show the model the command format](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

| What it configures | Where to find it | What it affects |
| --- | --- | --- |
| Mechanics command format | Chat Settings → Systems → Narrative Director → Runtime mode | Global setting for all chats. Select XML runtime so the app parses XML commands in replies. |
| Story planner | Chat Settings → Systems → Narrative Director | Turns Narrative Director and Auto Plan on or off for the current chat. |
| Command format and anchors | Character card and other prompt instructions | Define the command syntax and where current values are inserted. Any filled card field included in the prompt is read by the model. |
| In-game time | World Clock in the header and Turn Time in Chat Settings → Generation | World Clock shows the story clock once initialized; Turn Time sets the character's fallback time step. |

> **How to verify everything works**
>
> Check live values in Mechanics Console and inspect the assembled prompt in Prompt Preview.

<a name="section-mechanics-controls-runtime"></a>

## Enable XML runtime

1. Open Chat Settings and go to Systems.
2. In the Narrative Director card, open Runtime mode.
3. Select XML runtime and wait for the setting to save.
4. Make sure your character card and instructions include XML examples, then open Prompt Preview in the chat you want to check.

This setting applies across the entire app and controls XML parsing of game commands in every conversation. Custom mechanic definitions live in the Custom Mechanics library, while the Narrative Director planner is configured separately.

<a name="section-mechanics-controls-narrative"></a>

## Configure Narrative Director

In the Narrative Director panel, open the settings for the current conversation. The Enabled and Auto Plan toggles control the planner itself and automatic creation of new arcs in that chat. The shared Wait for Deadline toggle determines when control moves to the next step after a directive is fulfilled.

The global Narrative Director preset selector and actions for the active arc are right beside them in the same panel. After forcing a new arc or restarting one, check the status and Activity Log.

<a name="section-mechanics-controls-limitations"></a>

## Setting boundaries

State anchors decide which custom values enter the next request. Even without an anchor, any recognized XML command in a reply still updates conversation state and shows up on the System update card; you can reset unwanted values right in chat.

The Custom Mechanics section in Gallery is a library of definitions and does not have per-chat enable toggles. Built-in Inventory and Quest run as system mechanics without a user toggle.

To give the model both the rules and current numbers, place an anchor in your prompt text. See [command instructions](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select) and [creating a definition](mechanics-custom-authoring.md).

<a name="section-extra-mechanics-presets-mechanics-presets-select"></a>

## Where to put command rules

Time, inventory, quests, notes, custom mechanics, and directive progress change only when the model outputs recognized XML commands in its reply. To get the model to write them, explain the rules and syntax in text that actually goes into the request.

On a character card, any field sent in context works: Description, Scenario, System Prompt, Post-History Instructions, or Example Messages. Open Prompt Preview in that chat to verify the model actually receives those lines.

<a name="section-extra-mechanics-presets-mechanics-presets-anchors"></a>

## Insert state and an example into your card

The `{mechanics_state}` anchor inserts the block assembled by Mechanics state template, while an anchor like `{reputation_state}` outputs one specific mechanic by its Tag key. If a value shows up in Mechanics Console but is missing in Prompt Preview, check that the key matches and the anchor is in an active prompt field.

Here is a ready-to-use snippet you can paste into a character card's **System Prompt** or **Post-History Instructions**. It passes current world state to the model and shows three basic XML commands for time, items, and a custom `reputation` counter:

Example for System Prompt or Post-History Instructions

`Current world state:{mechanics_state}When the scene changes time, items, or reputation, include XML commands:<time add="30m" /><item name="gold" remove="5" /><stat name="reputation" add="5" />`

After pasting it, check Prompt Preview to verify `{mechanics_state}` expands into current values, then send a normal message to confirm the model applies a command in its reply.

<a name="section-extra-mechanics-presets-mechanics-presets-edit"></a>

## Check command syntax in the library

Look up built-in commands under Gallery → Custom Mechanics → System in the Model commands section. For your own mechanics, open Command reference inside the editor. Once configured, confirm XML runtime is selected in Chat Settings → Systems → Narrative Director → Runtime mode, and verify applied updates on the System update card and in Mechanics Console.

## See also

- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Mechanics Console](mechanics-state-console.md)
- [Diagnostics](diagnostics.md)
