# AIWORLDING

AIWORLDING is a Windows app for creating and playing text-based RPGs with AI.

[Download for Windows](https://www.aiworlding.app/en/download) · [Website](https://www.aiworlding.app/en) · [User Guide](docs/README.md)

![A Guildmaster session with character dialogue, an inventory update, chat context, and generation settings](images/guildmaster-chat.png)

## What you can do

- **Import a character or create one in the AI Editor.** AIWORLDING can import cards in popular formats, including PNG, JSON, YAML, and CharX.
- **Create your own persona.** Make the character you play as and give them active in-game abilities.
- **Use an agent to translate and adapt greetings.** The first message sets the pattern for the ones that follow. Adapt greetings to the format or language you want using your own rules.
- **Build the roleplay you have in mind.** Assemble the prompt in the app and add instructions and injections wherever you need them. Configure background agents that develop the story in a particular chat. The Smart Context Engine lets you control the context and set token budgets for almost every feature.
- **Build your own game mechanics.** Leave the tricky calculations to the game runtime. A math error from the LLM can knock the story out of sync. The runtime can track inventory, in-game time, or the state of mechanics you invented, and saves snapshots to keep that state up to date. Use the prompt to teach the LLM how to work with the runtime.
- **Write dynamic instructions for different scenes.** [Prompt Router](#prompt-router)
- **Give a separate agent the job of planning story arcs.** [Narrative Director](#narrative-director)
- **Generate images and keep them locally.** Generate images right in the story and use Prompt Vault to browse everything you've saved. Any image that makes it into AIWORLDING is saved locally for good.
- **Local server.** Keep playing in your browser on any device on the same local network while AIWORLDING runs on your PC.
- **Make your own roleplay benchmarks.** Save the full request payloads behind messages you want to test. Run the same test on different models and compare the results in a structured report.

The guide covers [many other mechanics](docs/README.md), from how text appears in chat to what goes into the context and how the story looks.

![AIWORLDING Gallery with character cards](images/gallery.png)

## How the main features work

### Smart Context Engine

On every turn, the Smart Context Engine builds a single request from your message, the current scene, and relevant memories. The graph shows the story growing, and the panel on the right shows what goes into the request.

[![Smart Context Engine showing story growth and how a request is assembled](images/smart-context-engine-detail.gif)](images/smart-context-engine.gif)

### Dynamic Lorebooks

Say you started with a card that describes one character well. Now there are ten different characters in your story, and everything you know about them is buried in the chat. That hardly seems fair.

That's why we made Dynamic Lorebooks fully customizable. After a chapter is summarized, a separate agent looks for facts and writes full entries about characters or anything else worth remembering. When something changes in the story, the agent can add to an entry or rewrite it to keep it current.

You can start with one character and end up with an entire universe that grew out of one chat.

### Prompt Router

When a card follows the same instruction for the whole story, the plot starts to feel predictable and repetitive. Sooner or later, you notice it. The story can adapt as you play when you don't have to keep switching instructions yourself.

In AIWORLDING, Prompt Router handles this with temporary instructions. Write an instruction for a particular genre or scene, then call it yourself or let it activate based on what's happening. If the instruction that gets picked has several variants, the router randomly chooses one. That's how semantic randomness works.

A card can have dozens of instructions available in the same story. Only the ones that activate go into the prompt, so the context doesn't grow with the whole stack. The same set of instructions can produce different stories.

Prompt Router can also analyze your messages across chats. Run the analysis to see which phrases you repeat most often, even when you word them a little differently each time. You can read examples of similar messages and use a suggested phrase as an anchor for an instruction.

### Narrative Director

There's often a point where you have to decide where the plot goes yourself. The story stops feeling like a story when all it does is echo what you ask for.

Narrative Director can take past events or details from the card and build a plot thread the main narrator wouldn't have picked up on its own.

Coming up with what happens next is easy. Following through on a decision you made long ago, giving your companion a quest of their own, or setting up an event as part of a full arc with later beats planned ahead takes a different kind of work. The main narrator wasn't built to do that on its own. That's why we made Narrative Director.

## RAG in AIWORLDING

Once you've set up embeddings, almost everything in your chat is indexed. Each message you write and every chapter summary are indexed alongside lorebook entries.

- **Lorebooks.** Semantic search picks entries set to activate by meaning, including entries from the current chat's Dynamic Lorebook.
- **Past chapter summaries.** If the current scene echoes an earlier chapter, its detailed summary can come back into the prompt.
- **Semantic flashbacks.** Search can find an old line you wrote or a bit of dialogue if those messages haven't been summarized yet.
- **Prompt Router.** The router matches the current scene to an instruction's semantic anchors and adds the instruction to the prompt.

RAG sometimes surfaces facts that have little to do with the current scene. We decided to make use of that randomness. Relevant facts keep the story consistent and in order. A less obvious detail from the past or the lore can give the story fuel for an unexpected turn. You can set similarity thresholds for lorebooks, chapters, and messages separately.

## Design philosophy

We take a defensive engineering approach. We expect the model to make mistakes, so we designed the runtime to limit how much those mistakes can affect the game state. The runtime handles calculations and keeps track of in-game time and inventory. The model has room to do what it does best — tell the story, one reply at a time.

### The whole prompt is built for one reply

The LLM gets the whole prompt and gives us one reply. We designed the runtime around that. On every turn, we try to fit as much useful information as we can into the prompt so the model can give a better reply to what's happening right now. Sometimes we make deliberate trade-offs to keep what the reply needs and save input tokens.

The runtime builds one good reply at a time. Put those replies together and you get a story you want to play.

### The story has to stay consistent

If the AI gets a fact from the past wrong, mixes up dates, or forgets a detail, it breaks the feel of the story and pulls you out of it. We designed the context to give the model events in the right order, with enough detail to keep the story straight.

### All or nothing

There's no system-wide cap on how many summaries and lorebook entries you can keep. They can build up as long as you play, within any limits you set yourself. A summary that covers the very first message can still be part of your permanent context thousands of messages later. The runtime was designed for that.

You can use Volume Rollover at any point to start the cycle over. Think of your whole chat as the first season of a show. You start season two with a single summary of season one and the semantic knowledge you've built up. Details from season one can come back into context at any time through semantic search.

### How the story looks matters

We designed the interface to go easy on your eyes, even during sessions that last for hours. We built our own text parser so well-formatted writing looks even better in chat, and kept the animations that matter smooth.

### Your content stays with you

AIWORLDING stores your content on your own device. Your chats, characters, and any media you add or generate stay with you. You can always come back to your stories and what you've made.

### Every extra wait pulls you out of the story

The runtime can perform millions of arithmetic operations in one turn. Before it sends the request, it picks out relevant events and lorebook entries, builds the prompt, and fits it into the token budget. Even with that much work, preparing the request can take only a small fraction of the time it takes to get the finished reply. When the reply arrives, the runtime reads the game mechanic commands and saves changes to the world state.

In a regular roleplay chat, the runtime sends the provider one assembled request, without a tool loop or a wait for extra model calls. One well-built payload gets one reply.

## How a turn works

AIWORLDING builds a request from the scene, relevant memories, and the current game state. In an ordinary turn, the narrator writes the scene and sends game commands in one reply. The engine validates the commands and saves their effects with that reply. Switching to a saved alternative restores its state for the next turn.

```mermaid
flowchart LR
    P["Player action"] --> C["Build context"]
    C --> N["Narrator"]
    N -->|Scene and commands| R["Apply game rules"]
    R --> S["Save effects with reply"]
    S -->|Selected state| C
```

[Read the architecture guide](docs/runtime-approach.md) · [Explore the full interactive map](https://www.aiworlding.app/docs/architecture-diagrams/viewer.html?map=architecture-map&lang=en)

## Getting started

1. [Download and install AIWORLDING for Windows](https://www.aiworlding.app/en/download).
2. In **Settings → API**, connect a model through a provider or a compatible local server.
3. In **Settings → Embeddings**, set up an embedding model to search lorebooks and past chapters by meaning. [Set up embeddings](docs/embeddings.md)
4. Open a character card in **Gallery** and select **Start Chat**.

Your cards and chat history are stored on your PC. If you use a cloud model, requests are sent to the provider you select.

This repository hosts [Windows installers and release notes](https://github.com/FixAdmin/AiWorlding/releases).
