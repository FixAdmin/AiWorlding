# Core Concepts

Character, persona, API profile, and Lorebook each control a separate part of the scene and can be changed independently.

<a name="section-conversation-model"></a>

## History, context, and world state

**AIWORLDING is a narrator-driven game runtime.** A normal turn centers on a single response from the narrator. In that response, the narrator continues the scene and uses commands to specify what changed in the world. For example, a guard hands you a pass, and a command in the same response adds it to your inventory. The engine validates the commands, applies them according to the game rules, and records the changes against the selected reply variant.

Every conversation has three parts: the message thread on screen, the prompt assembled for the model, and world state such as the clock, items, or quests.

If a character writes that they handed you a key, that happened in the story text. The item only enters your Inventory if the reply also emits a recognized command. Older messages always stay in the chat, even when they no longer fit verbatim into the next prompt.

Separating these layers lets you run long stories, compare reply variants, and branch into forks. Editing a card, picking a variant, and updating inventory each change a different part of the conversation.

<a name="section-a-conversation-example"></a>

## What happens over 100 messages

Imagine a long chat with mechanics, Smart Context, and Narrative Director enabled. The numbers refer to chat messages. The export shows summaries and other background results at the point where they appeared. Chapters close based on text length and can close after a large advance in story time.

**1–30. At the city gate.** At 09:00 on the first story day, the guard asks for 30 gold. Say you offer twenty. In V2, Prompt Router puts the bargaining rules next to that line. When you start talking about the road, the storyteller can still see how the bargaining worked while that line is in recent history. One reply variant spends the gold. The other takes a detour, which the narrator can record with `<time add="2h" />`. The backend applies it and saves 11:00 for that variant. Switching replies recalculates the clock and inventory from the selected events. The chapter reaches its token limit at message 30. [Prompt Router](prompt-router.md) · [Response variants](variants.md).

**What the model sees after the detour.** When an active template requests `{time_now_line}` in XML mode, the world state includes `<time day="1" time_of_day="11:00" elapsed="2h" />`. The elapsed time is measured from the story’s start at 09:00. Recent history can show `<time set="11:00" />` alongside the reply that ended the detour. The narrator can tell the current time and when a specific event happened. Thirty messages can cover a few story minutes, and one accepted time jump can take the scene to the next morning. [World Clock](mechanics-time.md).

**31–58. Inside the city.** With the default setting, the chapter becomes eligible for background summarization ten messages later. The model writes a full summary, a short summary, and one continuity hook. The backend saves them and indexes the summary for search. If Dynamic Chat Lorebook is enabled and there is a relevant fact, a separate job can update the gate’s entry with the new guard captain. The second chapter closes at message 58. Both requests start with the same general rules and the full chapter text, so the provider can reuse that part from its prompt cache. Task-specific instructions follow the chapter. [Smart Context](smart-context.md) · [Dynamic Chat Lorebook](lorebooks.md#section-dynamic).

**59–88. Back at the gate.** It is now the second story day. If Earlier Player Lines selects your promise at the gate, the prompt can show it under `[Day 1]`. The narrator can place it in yesterday’s scene. The third chapter closes at message 88. If auto-planning runs, Narrative Director sends a separate request with ready summaries and current state. Its `[WORLD_TIME]` section can read `Current in-world time: Day 2, Morning (09:30)`. [Narrative Director](narrative.md).

**89–100. The next arc begins.** Suppose the first directive activates at 09:30 on day two and lasts an hour and a half. Scene Direction gives the narrator the arc, current stage, and deadline `Story day 2, 11:00`. The new captain wants to talk before the guard changes. The backend checks that deadline against the chat’s world clock, whether ten replies or one long time jump bring the scene to 11:00. Seeing the current time and the deadline gives the narrator room to develop the scene over several turns and start the conversation when it fits.

The captain gives you a pass. Alongside the reply, the narrator sends `<item name="gate_pass" add="1" />`. The backend adds the pass to the inventory. On later turns, a template with `{inventory_now_block}` can show the model `<item name="gate_pass" amount="1" />`.

At 10:00 on day two, you learn the guide will return at 10:00 the following day. The narrator leaves itself a reminder `<note name="guide_return" ttl="1d">The guide will appear on day three at 10:00 at the earliest.</note>`. While the note is active, a template with `{notes_block}` gives the narrator the reminder and its remaining duration. At 10:00 on day three, the note drops out of the prompt.

<a name="section-settings-scope-example"></a>

## Library vs. single conversation

Cards, Lorebooks, and personas live in your shared library and can serve many conversations at once. The persona picked in a chat header and that thread's settings belong only to that chat. Changing your default persona affects new chats and leaves open chats untouched.

If a card defines its own main prompt, the Global Instructions toggle applies at the level of that character and its chats. Before making edits, check whether you are editing the shared card or a single conversation.

<a name="section-entities"></a>

## What makes up a chat

| Concept | What it controls |
| --- | --- |
| Character | Your conversation partner's personality, description, scenario, greetings, and author card instructions. |
| Persona | Your hero in the story: name, character notes, and available skills. |
| Conversation | The message thread and its attached world state. |
| API Profile | Provider, server endpoint, key, and model. |
| Lorebook | A book of world facts and the rules that bring them into the prompt. |
| Context | The final text and attachments sent to the model on the current turn. |

<a name="section-scopes"></a>

## Global settings vs. chat settings

Global settings define default behavior across the app. Character settings live in the card, while the active persona and game state belong to a specific chat.

> **Personas stick to each chat**
>
> Changing your default persona applies only to new conversations and never alters open chats. Check the active persona directly in the chat header.

<a name="section-visible-and-sent"></a>

## What you see vs. what the model receives

The visible chat thread and the actual request sent to the model often differ. Images inside chat history are not sent automatically on later turns, and older lines may be condensed into summaries. Use [Prompt Preview](prompt-preview.md) to inspect the exact assembled request.

<a name="section-local-and-provider"></a>

## Local data and external providers

Your library and chat history stay local on your device. Replies are generated wherever the model runs: on your computer or on an external AI provider's servers. When you connect an external service, the assembled request is sent to its server.

## See also

- [Personas](personas.md)
- [Lorebooks](lorebooks.md)
- [Prompt Preview](prompt-preview.md)
