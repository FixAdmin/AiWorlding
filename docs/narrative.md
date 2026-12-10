# Narrative Director

Narrative Director guides story arcs and directives. Presets are stored in the library, while planning runs inside each chat.

<a name="section-what-is-narrative-director"></a>

## What Narrative Director is

Narrative Director is a separate AI agent that works out where the plot could go, drawing on past events and the character card. It plans a story arc in advance. The main narrator gets a directive for the current stage and writes the scene.

Say you promised to repay a debt several chapters ago. The Director can build a new arc around that promise. A creditor might come to collect, and the next scene can depend on how you respond. The narrator gets the text of the next directive when that stage begins.

A template from the Scenario Presets library sets the planning rules. The narrator reports that the active directive is fulfilled with `<arc_directive status="fulfilled" />`. [If the model does not report an outcome](narrative.md#section-extra-narrative-fallbacks-narrative-fallbacks-signals).

<a name="section-planner-context"></a>

## How the planner builds its context

Narrative Director makes a separate model request for a new arc. The Scenario preset supplies creative rules. The planner also gets the character’s name, description, and personality, the selected player persona, the day and time from World Clock, current inventory and quests, and active Runtime Notes. It gets enabled entries from workspace, character, and chat lorebooks. The chat’s dynamic lore has its own section within the shared lore budget.

The planner reads current-volume chapter summaries in chronological order, with full summaries for recent chapters where the budget allows and shorter summaries for older ones. A new volume can also provide one canonical recap of the previous volume. The request uses summaries for story history, without expanding raw messages or archived volumes. The planner sees the previous arc’s overall scenario and final status. Summaries establish what happened, and current state takes precedence for facts that can change. If an old summary says you have a key and current inventory shows you gave it away, the new arc follows your inventory.

<a name="section-storyteller-context"></a>

## How the arc reaches the storyteller

The planner returns an overall scenario and a chronological sequence of directives. Universal suggests one to six directives and a total of 72–168 in-world hours. The scenario connects the stages through cause and effect. Each directive sets a near-term event and a duration in story hours.

Through Scene Direction, the storyteller receives the full scenario as backstage guidance and the details of the current directive. Characters learn about events as the story unfolds. The direction is anchored where the storyteller first uses it. Later turns and Regenerate reuse that position. If the context window or a summary removes the anchor and only newer messages remain in recent history, the direction goes before them.

<a name="section-world-clock-and-transitions"></a>

## How World Clock and turns advance the arc

World Clock records the chat’s story time. Accepted Time commands advance it, with Turn Time supplying the configured step when the reply gives no duration. The current directive’s deadline is measured from its actual activation. Separate turn-count rules determine when the app can accept `fulfilled`, when it can open the next stage, and the normal gap between stages. Event times written in the scenario guide the storyteller.

Suppose a two-hour directive starts at 09:00. At 09:30 the storyteller writes that a creditor has called in a debt and reports `fulfilled`. The player’s response can come later. With Wait for Deadline on, the next stage waits for 11:00 and the normal turn conditions. With it off, the next stage can activate in the same update. If no outcome is reported, the next check at or after 11:00 closes the directive as expired. `cancelled` ends the whole arc. [More about World Clock and Turn Time](mechanics-time.md).

<a name="section-timeline-consistency"></a>

## What changes with reply variants and new volumes

The chat has one visible timeline. When you select another reply, edit a message, or delete one, the app rebuilds arc state from the events still valid in that timeline. An outcome from a discarded variant stops determining the current stage.

A new volume can carry continuity through its canonical recap. Its next plan uses the new volume’s current clock, inventory, quests, and chapter summaries. The old directive’s placement in the previous volume stays with that history.

<a name="section-enable"></a>

## Enabling

> **Defaults are enabled**
>
> Narrative Director, Enabled for this chat and Auto Plan are on by default. With the default settings, automatic planning for the first arc starts after three closed chapters. Planning needs a working model profile. You can also request an arc from the chat panel.

<a name="section-presets"></a>

## Scenario presets

### Scenario Presets

A Scenario Preset stores the system rules and template that Narrative Director uses to build a story arc and directives in chat. The **Scenario** field on a character card describes the opening scene setting, whereas a scenario preset controls the planning logic itself.

#### Select, create, or duplicate

Open **Scenario Presets** from Gallery or Settings. System presets open read-only; to customize a template, make a copy with **Duplicate** or start an empty one with **New Preset**.

Selecting a preset in the list opens it for viewing and editing; to make a custom preset the default for future chats, click **Use as default**. Custom presets can be renamed and deleted with confirmation.

#### Edit text and save

The fullscreen editor suits long instructions. Custom changes save automatically with name and text-length validation, and any load or save errors appear right inside the editor window.

#### How presets connect to Narrative Director

> **The library editor changes only preset text**
>
> Under default settings, Narrative Director is enabled and active, while individual conversations use their own saved settings and require a working model profile. The preset library itself remains editable at any time.

While planning is turned off in a selected chat, the saved preset text does not participate in generation.

<a name="section-arc"></a>

## Goals and arcs

### Narrative Director

The Narrative Director panel is in Chat Settings → Systems. By default, the global setting, Enabled for this chat, and Auto Plan are enabled; creating a plan requires a working planner profile. Select a built-in preset or edit your own copy if the editor is open.

Next-reply suggestions are configured separately via Suggested replies under Generation (disabled by default).

#### Create or update a plan

The Plan button starts building an arc from the current chat state and context. An arc includes an overall scenario and a chain of directives for the narrator. A loading indicator appears while the plan is being prepared; if planning fails, an error appears with recovery options.

*Narrative Director panel in Chat Settings → Systems and the Active Arc dialog: Universal preset, arc status, and directive chain with fulfilled and active statuses.*

[Details: Narrative fallback rules, missing XML signals, deadlines, and planning errors](narrative.md#section-extra-narrative-fallbacks-narrative-fallbacks-settings)

The active directive is added to the prompt as a separate User message. When a beat first becomes active, it is inserted before the current user message, or after the last visible message when continuing without a new user line. Subsequent turns, context rebuilds, and Regenerate preserve this boundary until the next beat change; if window trimming or summarization removes the original position and recent history is newer than the boundary, the directive is placed before recent history. Prompt Preview displays the already saved directive and does not advance the arc.

Directives set story checkpoints, while specific scene progression stays driven by player actions and the narrator.

#### Work with an active arc

| Action | Result |
| --- | --- |
| Advance | Requests the next step of the arc when time and turn conditions are met. |
| Fulfil | Marks the active directive as fulfilled. |
| Cancel | Cancels the current arc or active planning. |
| Force restart | Starts a new arc from scratch, replacing the current direction. |

Verify the active goal before forcing a restart. The Fulfilled-handoff mode setting controls behavior after a directive is fulfilled; additional dialogs show state, the activity log, and planning details.

> **Who can see plan details**
>
> A directive guides the narrator: the character in the story knows only what has already unfolded in the scenes.

<a name="section-next-moves"></a>

## Suggested replies

Suggested replies and Scene Direction rely on their own templates and trigger conditions; generated line suggestions appear below the character's reply.

*Suggested Replies below the reply. The number on the left is the selection order.*

<a name="section-character-preset"></a>

## Character card preset

Setting Narrator Preset on a character card sets the default preset for new chats with that character. Leaving it empty keeps the global preset. [How to assign a preset on a card](characters.md#section-narrator-preset).

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-settings"></a>

## Check the enable toggles

Narrative Director has app-wide settings and per-chat toggles in the Runtime window: Enabled for this chat lets the planner run in the current conversation, while Auto Plan triggers automatic arc creation. Inventory and World Clock work independently of these toggles.

By default, global Narrative Director, Enabled for this chat, and Auto Plan are on, though saved values in your configuration may differ. Building a new arc still requires a working profile and model, enough context, and satisfied planning conditions.

The global Wait for Deadline toggle controls how transitions behave after a fulfilled directive and is on by default. It does not touch the clock itself or whether the planner is enabled.

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-signals"></a>

## Missed signals and Narrative fallback

| XML signal | What happens to the directive |
| --- | --- |
| `<scenario status="awaiting" />` | The expected event is still ahead: the directive stays open and continues guiding the scene. |
| `<scenario status="fulfilled" />` | The current directive counts as fulfilled if its minimum active duration has passed. The arc moves on to the next step if more directives remain in the plan. |
| `<scenario status="cancelled" />` | Cancels the active directive and the entire current arc. |
| No recognized Scenario signal | The directive stays active until its World Clock TTL expires, then closes automatically. |
| Missing status attribute or invalid value | The XML command is rejected and no transition takes place. |

Each directive has a TTL lifetime in story hours: a directive opened at 09:00 with a 2-hour TTL reaches its limit at 11:00 on World Clock, including after manually skipping time. Real-world minutes spent waiting for a reply do not move this timer.

TTL expiration closes an overdue directive so the planner can check conditions for the next one, though it is not counted as succeeded without a `fulfilled` signal. The arc ends when no open directives remain.

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-handoff"></a>

## Directive handoff and Wait for Deadline

| Setting or condition | How the plan advances |
| --- | --- |
| Wait for Deadline enabled | Even after fulfilled, the next directive waits for the previous directive's calculated deadline (start time plus TTL), then checks the minimum turn count and step pause. |
| Wait for Deadline disabled | The next waiting directive can start on the same update immediately after a valid fulfilled signal, bypassing the usual turn pause. |
| fulfilled signal arrived too early | Before the minimum number of active turns passes, the signal is not counted and the current directive continues running. |
| The previous directive has no recorded activation time | The app checks the ordinary turn and transition cooldown rules. |
| Next step conditions not met | The next directive stays queued as expected while the story progresses. |

Default app rules require at least 1 active turn before a valid fulfilled signal and a 1-turn pause between normal transitions; these thresholds are set in app configuration and cannot be edited in the chat panel.

For example, if a directive opened at 09:00 with a 2-hour TTL and the model closes it at 09:30, with Wait for Deadline enabled the next step opens at 11:00 once transition conditions are met, whereas with it disabled the next step can begin on the same turn.

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-timeout"></a>

## When planning fails or times out

A timeout means the app did not receive a reply in time, though the arc itself sometimes finishes saving. Because of that, after a failure the planner first checks the current chat's database for an already saved incomplete arc.

| What the check found | Subsequent behavior |
| --- | --- |
| Arc finished saving | The planner picks up the saved arc and clears the failure flag, so you need to create a second plan manually only if you want to replace the plot. |
| No saved arc | The attempt is marked as failed, the error is stored, and the next automatic run is scheduled with a delay. |
| Failures happen in a row | Delays between retries grow; after reaching the failure threshold, auto-planning enters a safety pause. |

By default, retry pauses are 30 seconds, 2 minutes, and 5 minutes in real time, and the safety threshold triggers after 5 failed attempts (exact numbers may vary in app configuration).

To see whether the planner is waiting for the next retry or an arc is already active, open the Runtime window and check Latest Error, FAILURES, and Next Retry, then review Activity Log.

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-profile"></a>

## Fallback planner profile

The planner calls the profile assigned to it in settings; if no separate profile is chosen or it was deleted, the request goes through the Tools profile. If the chosen connection has no working model or key, an error is returned without automatically switching to the main chat model.

<a name="section-extra-narrative-fallbacks-narrative-fallbacks-force"></a>

## Forcing a start or restarting an arc

While no arc is active, Force Create Arc is available in the panel; when an arc is already running, Force Restart Arc appears with a confirmation dialog. Check that the right conversation is open before restarting.

Forcing a run bypasses the auto-plan schedule and retry delay, but still calls the model and needs a working connection. The button is unavailable if no conversation is selected, another planner action is already running, or the global Narrative Director setting is off.

> **Restarting replaces the current story plan**
>
> Force Restart Arc discards the active arc and builds a new one from scratch. If you only want to check why planning failed or when the next retry runs, look in Runtime and Activity Log: restarting will not fix a wrong API key or unsuitable model.

## See also

- [Game Mechanics](mechanics.md)
- [Instructions and presets](instructions.md)
- [Chat and messages](chat.md)
