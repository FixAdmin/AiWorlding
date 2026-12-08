# Glossary

Short definitions of documentation terms with links to full articles.

<a name="section-conversation"></a>

## Conversation and participants

Core chat terms: who you are talking to, who you play as, and which model handles the replies.

| Term | Meaning | Learn more |
| --- | --- | --- |
| **API Profile** | Stores model connection settings: provider, server endpoint, key, and selected model. | [Connecting a Model](api.md) |
| **Character Card** | Defines your conversation partner: name, description, scenario, example messages, and greetings. | [Character Card](characters.md) |
| **AIWORLDING Card** | An independent copy of a card with its own gameplay assets: Tool Prompt, Start Correction, Custom Mechanics, and State template. | [AIWORLDING Cards](aiworlding-cards.md) |
| **Persona** | Describes you in the scene: name, hero notes, and available skills. | [Personas](personas.md) |
| **Greeting** | The character's opening message that starts the scene. | [Greetings and Translation](greetings.md) |
| **Reply Variant** | An alternate assistant reply on the same turn. The story continues from whichever variant is active. | [Reply Variants](variants.md) |
| **Branch (Fork)** | An independent chat starting from a chosen message in the original history. | [Conversation Branching](branches.md) |
| **Volume** | A new chat for the next stage of a long story. Conversation Volume Rollover archives the previous volume and carries over a summary with starting state. | [Conversation Volumes](volumes.md) |
| **Speaker Tags** | XML markup identifying the speaker in a line, such as `<p speaker="Mara">`. | [Speaker Tags](chat-speaker-tags.md) |
| **Demo** | A restricted edition sharing the same library: limits cards and presets and disables execution for selected features. | [Demo vs Full Edition](preview-edition.md) |

<a name="section-context"></a>

## Prompt and memory

Terms describing how the app builds the model request and selects conversation memory.

| Term | Meaning | Learn more |
| --- | --- | --- |
| **Model Request** | The prepared text and attachments sent to the model for generation: instructions, card, persona, world lore, memory, and history. | [Context Pyramid](settings-context-pyramid.md) |
| **Context Pyramid** | Sets the order and message roles of blocks in the model request. | [Context Pyramid](settings-context-pyramid.md) |
| **Prompt Preview** | Displays the full assembled prompt, context sources, and token usage. | [Prompt Preview](prompt-preview.md) |
| **Prompt Router** | Injects extra instructions into the request via keywords, semantic anchors, or an in-chat command. | [Prompt Router](prompt-router.md) |
| **Router Coach** | A built-in assistant inside Prompt Router on desktop: reads your routes, anchors, and notes to help draft rules without changing them directly. | [Router Coach](prompt-router.md#section-assistant) |
| **Instructions** | Behavior rules for the model coming from the character card, shared presets, and chat settings. | [Instructions and Presets](instructions.md) |
| **Lorebook** | A world knowledge book with entries triggered by keywords, by meaning, or kept always on. | [Lorebooks](lorebooks.md) |
| **Dynamic Chat Lorebook** | Notes and a change log for a single conversation. In Full, chapter summaries can trigger automatic updates. | [Lorebooks](lorebooks.md) |
| **Smart Context** | Manages the prompt budget in long chats: keeps recent lines intact and brings in chapters, summaries, and matched messages. | [Smart Context](smart-context.md) |
| **Chapter** | A span of chat history that Smart Context condenses into a short summary. | [Smart Context](smart-context.md) |
| **Embeddings** | Numeric meaning vectors used for semantic search. Runs through a configured provider or local model and a built index. | [Embeddings](embeddings.md) |

<a name="section-mechanics"></a>

## Mechanics and narrative

Terms for game state, commands, and scene planning.

| Term | Meaning | Learn more |
| --- | --- | --- |
| **Mechanics** | Track story facts outside chat prose: in-game time, items, quests, and custom stats. | [Game Mechanics](mechanics.md) |
| **XML runtime** | Parses Speaker Tags and applies the model's XML commands to conversation state. | [XML runtime](xml-runtime.md) |
| **World Clock** | An in-game clock and day counter tracked separately for each conversation. | [World Time (Time)](mechanics-time.md) |
| **Inventory** | A list of items and their quantities in a specific chat. | [Inventory](mechanics-inventory.md) |
| **Custom Mechanics** | Your own mechanics. The library holds the definition and rules, while live values live inside each chat. | [Creating Custom Mechanics](mechanics-custom-authoring.md) |
| **Status markers** | A Custom Mechanics type (Flag set) for named non-numeric states such as discovered clues; updated with `<flag ... />`. | [Custom Mechanics Types](custom-mechanics-types.md#section-extra-custom-mechanics-flags-custom-mechanics-flags-fields) |
| **Task tracker** | A Custom Mechanics type (Quest track) for a list of custom tasks with keys, descriptions, and statuses; updated with `<quest ... track="..." />`. | [Custom Mechanics Types](custom-mechanics-types.md#section-extra-custom-mechanics-quest-track-custom-mechanics-quest-track-fields) |
| **Quest** | The built-in quest system supporting offers, acceptance, outcomes, and rewards. | [Built-in Mechanics](mechanics-system-library.md) |
| **Mechanics Console** | Current-chat state panel showing Runtime Notes, mechanic values, and parse errors. Lets you reset a mechanic or delete entries. | [Mechanics Console](mechanics-state-console.md) |
| **Narrative Director** | Plans a story arc and directives that guide long-running plot progression. | [Narrative Director](narrative.md) |
| **Dice Check** | A d20 roll calculated by the app before the model replies and passed to it as a settled outcome. | [Dice Checks](dice.md) |

<a name="section-tools"></a>

## Tools and settings

App areas outside the chat window.

| Term | Meaning | Learn more |
| --- | --- | --- |
| **Gallery** | Your character card library and entry point to related sections of the app. | [Character Gallery](gallery.md) |
| **Prompt Vault** | A local library for images, videos, collections, and text prompts inside Gallery. | [Prompt Vault](vault.md) |
| **Benchmark Lab** | A tool for comparing models on identical prompts with responses scored by a judge model. | [Benchmark Lab](benchmarks.md) |
| **Dataset** | A collection of test cases with order and weights in Benchmark Lab. | [Benchmark Lab Datasets and History](lab-overview.md) |
| **Candidate** | A model and API profile evaluated in a Benchmark Lab comparison. | [Benchmark Lab](benchmarks.md) |
| **Chat Settings** | Side settings panel in chat with Prompt, Memory, Systems, Generation, and Interface sections. Prompt, Generation, and Interface settings apply across all chats. | [Chat Settings](chat-settings-frame.md) |
| **Experimental** | Advanced editors for templates, tool schemas, and layouts across individual modules. | [Presets and Advanced Settings](experimental.md) |
| **Web Client** | Browser access to AIWORLDING from a phone or another device via your desktop server. | [Phone and Web Access](mobile.md) |
| **Whitelist** | A list of IP addresses or devices permitted to connect to the local server. | [Phone and Web Access](mobile.md) |

## See also

- [Quick Start](start.md)
- [Core Concepts](concepts.md)
