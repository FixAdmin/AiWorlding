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

The message numbers are illustrative. Chapters close based on text length and can also close after a large jump in story time.

**1–30. The ferry.** At 09:00 the inspector wants 300 credits to let your van board. You offer 200 and promise to leave a crate with the mechanic. When a matching Prompt Router V2 rule fires, the narrator receives the bargaining instructions alongside that line. In one reply the inspector accepts, and `<item name="credits" remove="200" />` deducts the money. In the other, you drive around the bay and `<time add="2h" />` puts the clock at 11:00. Swiping restores the time and cash for the selected reply.

**31–58. A new shift.** Once the chapter closes, the default settings give the chat ten more messages before the summarizer can prepare a full and a short summary. It can also leave a note about the crate. Dynamic Chat Lorebook can update the checkpoint entry if a scene establishes that a new supervisor took over. Both requests begin with the same chapter text.

**59–88. Back at the docks.** On the second day, the mechanic asks about the crate. Earlier Player Lines can return your exact promise under `[Day 1]`. When Narrative Director starts planning an arc, it gets the available summaries and the clock, for example `Current in-world time: Day 2, Morning (09:30)`.

**89–100. Before the audit.** The supervisor wants to talk before the 11:00 audit. The directive’s deadline follows World Clock. The supervisor hands you a badge, and `<item name="dock_pass" add="1" />` adds it to your inventory. At 10:00, you learn the captain will be away until tomorrow. The narrator records `<note name="captain_return" ttl="1d">Captain Novak returns on day three at 10:00.</note>`. A template with `{notes_block}` shows the note and remaining time. At 10:00 on day three, it leaves the block.

[Prompt Router](prompt-router.md) · [Smart Context](smart-context.md) · [Narrative Director](narrative.md)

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
