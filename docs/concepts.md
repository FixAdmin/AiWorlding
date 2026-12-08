# Core Concepts

Character, persona, API profile, and Lorebook each control a separate part of the scene and can be changed independently.

<a name="section-conversation-model"></a>

## History, context, and world state

Every conversation has three parts: the message thread on screen, the prompt assembled for the model, and world state such as the clock, items, or quests.

If a character writes that they handed you a key, that happened in the story text. The item only enters your Inventory if the reply also emits a recognized command. Older messages always stay in the chat, even when they no longer fit verbatim into the next prompt.

Separating these layers lets you run long stories, compare reply variants, and branch into forks. Editing a card, picking a variant, and updating inventory each change a different part of the conversation.

<a name="section-a-conversation-example"></a>

## How a scene comes together

Suppose you open a guide character and play as an explorer. The guide's personality lives in the character card, your name and hero notes come from your persona, city lore sits in a Lorebook, and the current encounter unfolds in the chat. If mechanics are enabled, the clock and inventory track concrete scene facts separately.

When you send a line, the app bundles recent messages, instructions, and matching memory fragments into one request. Anything left out of that bundle is invisible to the model on that turn.

Need to change your hero's name? Edit the persona. Want to tweak the guide's voice? Open the character card. Fixing a fact about the city? Edit the Lorebook. To explore another turn of events, switch variants or fork a branch.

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
