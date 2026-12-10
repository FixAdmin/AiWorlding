# In-game Time (Time)

World Clock tracks hours and story days per conversation so the model stays aware of time of day and scene duration.

<a name="section-mechanics-time-purpose"></a>

## Story clock vs real time

World Clock tracks days and hours inside the story and moves only from story events or your commands. Your computer's clock and real-world pauses between messages never affect it.

The app counts elapsed hours from the start of the conversation and displays them as a day number, time-of-day stage, and 24-hour time. For example, **Day 2, Morning (09:30)** means half past nine on the story's second morning. Calendar dates and months are not tracked.

The current clock goes to the model along with your other mechanics. For related settings, see [enabling game mechanics](mechanics-controls.md) and [checking state in the console](mechanics-state-console.md).

<a name="section-mechanics-time-display"></a>

## Where to find the clock in the UI

Once the first timestamp is saved, the clock appears in the chat header. On desktop it sits on the right and displays an analog dial, time digits, and the day number ([header layout](chat.md#section-header-strip)). On mobile, a time-of-day icon, time, and a separate circular indicator appear next to the character name. Hover or focus the clock to read the full time-of-day label.

| Indicator | What it means |
| --- | --- |
| Day n / DAY n | In-game day number, starting from day 1 of the story. |
| HH:MM | Time of day in 24-hour format, down to the minute. |
| Time-of-day stage | Dawn, Morning, Midday, Afternoon, Evening, Late evening, or Night (derived from the hour). |

| Time-of-day stage | Hour range |
| --- | --- |
| Dawn | 05:00–08:59 |
| Morning | 09:00–11:59 |
| Midday | 12:00–13:59 |
| Afternoon | 14:00–16:59 |
| Evening | 17:00–19:59 |
| Late evening | 20:00–22:59 |
| Night | 23:00–04:59 |

> **If the clock isn't visible yet**
>
> The indicator stays hidden until the first time entry is saved. Start chatting or wait for the first mechanics update, and World Clock will appear in the header.

<a name="section-mechanics-time-start"></a>

## Where the starting time comes from

A greeting with `<time set="09:00" />` can set the clock. When Runtime Fallbacks is enabled, a greeting without a time command can start an unset clock at the configured starting time, 09:00 by default. An existing clock retains its time.

<a name="section-mechanics-time-advance"></a>

## Advancing the clock manually or through dialogue

After the model responds, the clock moves according to the time command. If there are no commands, the usual response moves the clock by Turn Time's step only when the automatic commands are turned on.

1. Put `/` or `/time` in the message box.
2. Select `/timeset` or `/timeadd` from the list of clues (Tab adds the command).
3. Type the time or duration and click Enter.

The manual command changes the clock only in an open chat; the text does not appear in the correspondence and the model request. If the format is wrong, the menu will show a clue and leave the input in the field.

| The command | Example | How it works. |
| --- | --- | --- |
| `/timeset <HH:MM>` | `/timeset 9:00` | Takes time from `0:00` to `23:59` and moves the clock to the near future at this time, and if 09:00 is on the clock, she moves to 09:00 the next day. |
| `/timeadd <delta>` | `/timeadd 2h 30m` | Adds a positive interval from the units `d` (day), `h` (hour) and `m` (minute), for example `30m`, `1.5h`, `2h30m` or `1d 2h`. |

As the clock moves, all the mechanics that depend on the time are recalculated, and while the model generates the response, the manual commands are unavailable, so wait until the flow ends.

<a name="section-mechanics-time-xml"></a>

## Time commands in XML runtime

When the length of the scene is to be determined by the story itself, the model adds the tag `<time>`:

| XML command | The assignment |
| --- | --- |
| `<time set="09:00" />` | Initiates or synchronizes the time of the day (comfortable for a first greeting). |
| `<time add="30m" />` | Pushes the clock 30 minutes. |
| `<time add="2h" />` | Takes into account a two-hour transition, a road trip or a wait. |
| `<time add="1d" />` | Missing a full game day. |
| `<time add="3d" />` | It moves the clock three game days in advance, keeping the time of day, like 18:00 from day two to 18:00 from day five. |
| `<time set="07:30" day="+3" />` | Moves the scene to 07:30 three days after the game, like from 18:00's second day to 07:30's fifth. |

Please indicate in the instructions for which scenes the narrator needs a clear time command.[where to write the command format](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select)Without the XML command, the path description itself does not specify the length.

<a name="section-mechanics-time-memory"></a>

## How time helps story memory

Smart Context tags recalled memories and chapter summaries with labels like "two hours ago" or "three days ago" measured against the current in-game clock. That lets the model tell a fresh scene apart from an old episode, even if a hundred messages happened during a single story evening.

<a name="section-mechanics-time-fallbacks"></a>

## Fallback: when a reply omits duration

Runtime Fallbacks is off by default. The switch is under **Parameters** in the technical panel. When enabled, the engine can apply **Turn Time** to a new narrator reply that omits a valid time command. The default app-wide step is five game minutes.

| Situation | Effect on the clock |
| --- | --- |
| Opening greeting without a time command | With Runtime Fallbacks enabled, an uninitialized clock can start at the configured time (09:00 by default) without adding Turn Time. With the setting off, the greeting alone does not start the clock. |
| Ordinary reply without a time command | With Runtime Fallbacks enabled, apply Turn Time. With the setting off, retain the current time. |
| Reply with `<time add="2h" />` | Add two hours in either mode. |
| Rejected XML batch | The fallback can apply if reply processing continues and Runtime Fallbacks is enabled. |
| Player message without a narrator reply | Turn Time does not apply. |
| Failure to save the turn | The clock retains its previous state. |

Set the character’s Turn Time in **Chat Settings → Generation**. The range is 0 to 60 minutes in one-minute steps. The configured step belongs to the character, and each chat keeps its own clock. Manual time commands work in either mode.

<a name="section-mechanics-time-resolution"></a>

## Clock resolution and limits

World Clock tracks only the story day and time of day down to the minute, with no calendar dates, weekdays, seasons, or time zones. Manual commands cannot rewind the clock: `/timeset` always moves forward, and `/timeadd` accepts only positive durations.

<a name="section-mechanics-time-effects"></a>

## What else depends on in-game time

Custom Mechanics resources with **Change with story time** enabled drain or regenerate each time the clock moves, up to their configured per-step cap. Persona skill cooldowns also run on the in-game clock, including manual `/timeadd` and `/timeset` commands. In Narrative Director, active directive lifetimes (TTL) track the story clock as well, though built-in quests have no calendar deadlines.

You can inspect current values of time-linked resources anytime in [Mechanics Console](mechanics-state-console.md).

<a name="section-mechanics-time-history"></a>

## Reply variants and branching

When you trim the end of a chat or switch reply variants, the clock and any linked resources are recalculated from the remaining messages so changes from a discarded variant disappear from active state. A branch created with Fork inherits the clock and mechanics as of the branch point and tracks independently from there.

<a name="section-mechanics-time-troubleshooting"></a>

## If the clock behaves unexpectedly

| Symptom | What to check |
| --- | --- |
| No clock in the header | No initial in-game time has been saved for this chat yet; start the scene or send your first turn. |
| Clock stays still between messages | Real-world minutes spent waiting don't move the clock. Continue the scene or run `/timeadd`. |
| Command didn't apply and stayed in the input box | Check the `HH:MM` format for `/timeset` or use a positive interval with `d`, `h`, and `m` for `/timeadd`. |
| Command won't run while streaming | Wait for the model's reply to finish, then try again. If an error appears, save the support code. |
| Time changed after swiping | Check the active reply variant and Mechanics Console: the clock recalculates for the selected story branch. |

To see how the current time is passed to the model, open Prompt Preview for that conversation.

## See also

- [Enabling Mechanics](mechanics-controls.md)
- [Mechanics Console](mechanics-state-console.md)
- [Custom Mechanics Types](custom-mechanics-types.md)
- [Personas](personas.md)
- [Narrative Director](narrative.md)
