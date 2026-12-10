# Prompt Router

Prompt Router injects extra instructions based on scene rules, via $ in chat, or with tips from Router Coach.

<a name="section-what-is-prompt-router"></a>

## What Prompt Router is

Prompt Router injects short instructions into the request only when the current scene calls for them. This keeps your base prompt compact instead of packing every situational rule into every turn.

Keywords look for exact words. Activation anchors match similar meaning. Negative anchors keep a route out when the scene goes the opposite way: for instance, a stealth reconnaissance rule stays off while characters are loudly arguing in a tavern.

You can also trigger an enabled route manually with `$` right in the chat box, and the built-in Router Coach helps write rules and anchors tailored to your route setup.

<a name="section-routes"></a>

## Routes and rules

### Prompt Router

Instead of keeping every behavioral rule in the prompt on every turn, Prompt Router adds an instruction only when the scene matches it. Whereas a Lorebook supplies world reference facts, the router shapes tone and how the model responds.

For example, a stealth-scene instruction with the activation anchor "trying not to draw attention" can pair with a negative anchor "arguing loudly" so the route stays off during a loud fight. A blocking **Nothing** rule suppresses instruction injection for one turn when blockers are enabled.

#### Configure a route and its instruction

| Field or action | What it sets |
| --- | --- |
| Title | Rule name shown in the library and in chat suggestions after $. |
| Injected instruction | Text to insert into the request. If a route has several variants, the app chooses among the enabled variants with nonempty text. |
| Enabled | Includes or excludes the rule from automatic selection. |
| Kind | A standard instruction injects text, while a blocking Nothing rule suppresses injection for the current turn. |
| Command alias | Short alias under Activation command; a blocking Nothing rule has no alias. |
| Anchors | Meaning-based example phrases: activation anchors help match the rule, and negative anchors exclude it on close opposite matches. |
| Keywords | Literal words or phrases that trigger the route directly. |

The model can activate a route with `<instruction activate="investigation" />` when the route and Prompt Router are enabled and its Activation command is exactly `investigation`. Repeating the command on an active route keeps the same cycle going. A manual choice with $ starts a fresh cycle. `<instruction status="cancelled" />` ends the current cycle and in V2 removes its instruction from the request history. In the Demo build, Prompt Router commands and instructions are not sent in the request: see [Demo vs Full Edition](preview-edition.md#section-what-runs).

#### Check Runtime settings and the index

| Setting (Runtime) | What it affects |
| --- | --- |
| Enabled | Allows automatic routing on new messages. |
| Blockers enabled | Lets a Nothing rule cancel instruction selection for one turn. |
| Base and Switch | Base sets the threshold for an initial match. For example, a conversation at the gate can activate bargaining rules. While bargaining is active, Switch calls for a stronger match to move to a different rule, such as pursuit. |
| Decay | Lowers the threshold on turns without a switch. If the scene gradually moves from bargaining to pursuit, the pursuit route has an easier time taking over. |
| Reset after | How much in-world time can pass between turns before the route cycle resets. |
| Top-K | Number of candidates shown in Probe diagnostics. |
| Suggestion message limit | How many recent indexed messages are analyzed when generating anchor ideas. |
| Instruction placement | Persistent (Sticky) repeats the active instruction on every new request; Activation history attaches it to the message that triggered it. |

The index indicator in the header shows whether all anchors are indexed for the current embeddings model: after editing or adding an anchor, click the reindex button to update the index.

In chat, you can pick an enabled route manually with `$` and its short alias before your message text: [manual route selection](chat.md#section-send).

#### Test a query and inspect history

The **Probe** field tests any phrase and displays matched keywords and anchor scores. Keep in mind that it tests a single message locally without turn-to-turn state transitions or full exclusion calculations, so live selection in a long chat can differ. Click **Activation history** to review rules that have already fired.

#### Use anchor suggestions and Router Coach

The **Suggestions** section analyzes indexed user messages and proposes new anchor phrases, showing progress with an option to cancel. Add useful suggestions to a rule with an explicit click.

The built-in **Router Coach** assistant reads your current routes, index status, and suggestions to help draft instructions, activation anchors, and negative anchors. You can pick a dedicated profile for it or leave **Use active profile** selected. Router Coach acts only as an advisor and never edits or enables rules automatically; copy any wording you like into your routes manually.

> **Context sent to the provider**
>
> When Prompt Router is enabled, the selected route text is sent to the model with your chat request; questions sent to Router Coach send your current router configuration to the chosen provider.

<a name="section-instruction-placement"></a>

## Instruction placement in V1 and V2

Use the **V1** and **V2** buttons in Prompt Router to choose where the active instruction goes.

V1 (Persistent) adds the active instruction to each new request while the route remains active.

V2 (Activation history) attaches the instruction to the player message that activated it. The model sees it alongside that message while it remains in recent history. If the message leaves recent history, the instruction drops out of the request. For example, the bargaining rules at the city gate stay next to your line about the price. Even when the party starts talking about the road, the storyteller can still see how bargaining worked while that line is in recent history.

<a name="section-test"></a>

## Test your query

Test rule matching with Probe and review Activation history. Simply having a route in your library does not activate it in the current chat.

<a name="section-chat"></a>

## Manual selection with $ in chat

Type `$` at the start of a message or after a space, start typing the name, and pick the route from the suggestions list. After the inserted `$alias`, write the rest of your line (both Prompt Router and the route must be enabled).

The tag stays visible in your chat message, while the app strips it and injects the instruction text before sending to the model. If an alias isn't recognized, normal automatic routing runs instead. For example: `$quiet-scene I carefully open the door.`

[Route aliases and manual selection rules](chat.md#section-send)

<a name="section-assistant"></a>

## Router Coach

**Router Coach** is a built-in assistant panel inside Prompt Router on desktop. It reads your current router configuration and helps you write instruction text, activation anchors, and negative anchors.

By default it uses your active model profile (`Use active profile`), or you can select any configured API profile separately from the **Preset** dropdown in the panel header. Your profile choice is saved locally.

*Prompt Router drawer alongside Router Coach: green indicators on active routes, the Nothing blocker, and the coach chat helping with anchors.*

When you message Router Coach, it automatically receives context about your setup: router parameters, enabled instruction variants and keywords, activation and negative anchors, their indexing status, and saved anchor suggestions with sample messages.

The assistant works in advisory mode only and never overwrites anything in your routes. Read its suggestions in the panel chat and copy the lines you want into your routes manually; a working API profile is required because each question is sent to the selected provider.

## See also

- [Instructions and presets](instructions.md)
- [Prompt Preview](prompt-preview.md)
- [Connecting a Model](api.md)
