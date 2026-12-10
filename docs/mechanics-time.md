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

The first greeting sets the starting point. If it includes `<time set="09:00" />`, the clock opens at that time; otherwise it uses the app's default start time (09:00 by default). Plain prose like "it was early morning" does not start the clock.

In an older conversation whose greeting didn't record a time, the app initializes the starting clock when you send your first message.

<a name="section-mechanics-time-advance"></a>

## Advancing the clock manually or through dialogue

Normally time advances after a model reply: long travel, sleep, or waiting jumps the clock forward by hours or days, while an ordinary exchange with no explicit time skip uses the default step (5 in-game minutes). For manual adjustments, use slash commands.

1. Type `/` or `/time` in the message box.
2. Select `/timeset` or `/timeadd` from the suggestions menu (press Tab to autocomplete).
3. Enter the target time or duration and press Enter.

A manual command changes the clock only in the open chat; its text is neither added to chat history nor sent to the model. If the format is invalid, the menu shows a hint and keeps your text in the input box.

| Command | Example | How it works |
| --- | --- | --- |
| `/timeset <HH:MM>` | `/timeset 9:00` | Accepts a time from `0:00` to `23:59` and advances the clock to the next occurrence of that time. If the clock is already at 09:00, it moves to 09:00 the next day. |
| `/timeadd <delta>` | `/timeadd 2h 30m` | Adds a positive interval using `d` (days), `h` (hours), and `m` (minutes), such as `30m`, `1.5h`, `2h30m`, or `1d 2h`. |

Whenever the clock moves, any time-dependent mechanics recalculate automatically. Manual commands are unavailable while the model is streaming; wait for the reply to finish first.

<a name="section-mechanics-time-xml"></a>

## Time commands in XML runtime

When the story itself should set how long a scene takes, the model includes a `<time>` tag in its reply:

| XML command | Purpose |
| --- | --- |
| `<time set="09:00" />` | Initializes or syncs the time of day (useful in a first greeting). |
| `<time add="30m" />` | Advances the clock by 30 minutes. |
| `<time add="2h" />` | Logs a two-hour march, trip, or wait. |
| `<time add="1d" />` | Skips a full in-game day. |
| `<time add="3d" />` | Advances three story days and keeps the same time of day, such as from Day 2 at 18:00 to Day 5 at 18:00. |
| `<time set="07:30" day="+3" />` | Moves the scene to 07:30 three story days later, such as from Day 2 at 18:00 to Day 5 at 07:30. |

Specify in your card instructions which scenes should move the clock noticeably more than casual talk, such as sleep, travel, or long waits ([where to put command rules](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select)). Describing a journey in prose without an XML command leaves only the fallback step on the clock. Open Gallery → Custom Mechanics → System → Time for the full list of examples.

<a name="section-mechanics-time-memory"></a>

## How time helps story memory

Smart Context tags recalled memories and chapter summaries with labels like "two hours ago" or "three days ago" measured against the current in-game clock. That lets the model tell a fresh scene apart from an old episode, even if a hundred messages happened during a single story evening.

<a name="section-mechanics-time-fallbacks"></a>

## Fallback: when a reply omits duration

If an assistant reply contains no valid time command, the character's fallback **Turn Time** step applies (or the app-wide default of 5 in-game minutes).

| Situation | What happens to the clock |
| --- | --- |
| First greeting with no time command | The clock starts at the app's default starting time (09:00 by default) without adding Turn Time. |
| Assistant reply with no time command | The fallback step is added: with a 5-minute step, 09:00 becomes 09:05. |
| Reply with a valid `<time add="2h" />` | Exactly 2 hours are added; Turn Time is not added on top for that turn. |
| XML batch rejected due to an error | No explicit shift is applied. If turn processing continues, the Turn Time fallback applies; check any other commands in the rejected batch separately. |
| User message with no model reply | The assistant fallback step does not apply. |
| Turn save failure | The clock stays unchanged and is rechecked once saving recovers. |

The **Turn Time** setting in **Chat Settings → Generation** can be configured per linked character from 0 to 60 minutes in 1-minute steps. At 0, ordinary replies without a `<time>` tag leave the clock untouched while explicit XML jumps and manual commands still work.

Because Turn Time is saved on the character's settings, that step applies across all of their chats, while each conversation keeps its own clock counter. Reopening a chat never re-adds already counted time, whereas editing messages or swiping to another reply variant recalculates it.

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
