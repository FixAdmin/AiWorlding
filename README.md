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

An ordinary turn takes one narrator call. Context Pyramid assembles the scene, memories, rules, and world state. The narrator sends back the scene and its game commands together. The runtime applies the commands and saves their effects with that reply. Switch to another saved reply and the next request uses that reply’s clock, inventory, and active notes. The same clock drives story deadlines, while background jobs prepare summaries, lore, and future scenes.

[Open the interactive map](https://www.aiworlding.app/docs/architecture-diagrams/viewer.html?map=architecture-map&lang=en) · [Read the architecture guide](docs/runtime-approach.md)

```mermaid
flowchart TB
  player["Player turn<br/>Action or dialogue"]
  prompt["Context Pyramid and request assembly<br/>Block order, roles, and boundaries<br/>Provider request format"]
  narrator["Narrator<br/>One model call per ordinary turn"]
  response["One reply<br/>Scene and game commands"]
  parser["Reply parser<br/>Commands embedded in prose<br/>Examples remain text"]
  commit["Validate and save accepted effects<br/>Journal tied to the reply variant<br/>Write failures roll back the transaction"]
  clock["WORLD CLOCK<br/>Story day, time of day, and elapsed time"]
  active["ACTIVE TIMELINE<br/>Selected variants and accepted effects"]
  subgraph cluster_input["Context before the turn"]
    setup["Card, persona, and presets<br/>Characters and author rules"]
    author["Start Correction and Tool Prompt<br/>Opening or recurring instructions<br/>Card command reference"]
    stateupdate["State Update<br/>Insert current mechanic values<br/>Pin new versions near the corresponding turn"]
    lore["Lorebooks<br/>Activation, priority, and budget"]
    recent["Recent history and Smart Context<br/>Select scenes and summaries<br/>Fit the request budget"]
    recall["Semantic dialogue recall<br/>Optional compression after retrieval<br/>Player lines stay verbatim"]
    earlier["Earlier Player Lines<br/>Verbatim lines within a character limit<br/>Grouped by story day"]
    summarytime["Permanent summary age labels<br/>Age measured in story time<br/>Refreshed when a summary is published"]
    router["Prompt Router<br/>Keywords, semantic anchors, or manual selection<br/>V2 pins rules at their activation turn"]
    scene["Scene Direction<br/>Pins its position in history at activation<br/>Holds that position on later requests"]
    rules["Editable instructions<br/>When to request an illustration<br/>When to suggest a player reply"]
    dice["Optional persona D20 check<br/>Roll before calling the model<br/>Include the result in the request"]
    skill["Selected persona skill<br/>One text instruction per turn<br/>Cooldown starts after saving the reply"]
    view["Prompt Preview<br/>Request blocks and first cache break<br/>Provider cache metrics"]
  end

  subgraph cluster_state["State and shared game clock"]
    inventory["Inventory and quests<br/>Balances, progress, and explicit rewards"]
    notes["Runtime Notes<br/>Available until they expire in story time"]
    custom["Time-dependent mechanics<br/>Resources and skill cooldowns"]
    director["Narrative Director<br/>Timeline, deadlines, and transition rules<br/>Current directive"]
    snapshot["State for the next request<br/>Clock, mechanics, and active notes"]
  end

  subgraph cluster_history["Reply variants and continuation"]
    rendered["Reply and System update<br/>Cleaned text and accepted effects"]
    select["Select a saved reply<br/>Replay effects without a model call"]
    regenerate["Regenerate<br/>Generate from the state before that reply"]
    fork["Fork from the selected point<br/>Copy the story up to the branch point"]
    volume["Optional Volume Rollover<br/>Player confirms the background task<br/>Carry over canon, state, and elapsed time"]
  end

  subgraph cluster_memory["Background memory and planning"]
    chapters["Chapter boundaries<br/>Token budget and story time jumps"]
    evidence["Closed chapter snapshot<br/>Shared rules and full chapter text"]
    summarize["Summarizer<br/>Full and short summaries<br/>Optional note"]
    summarynotes["Summary Notes<br/>Recent notes follow permanent summaries<br/>Count limit and shared budget"]
    dynamic["Dynamic Chat Lorebook<br/>Task instructions follow the chapter<br/>Create or update facts"]
    index["Semantic index<br/>Search past scenes and chapters"]
    planner["Scenario planner<br/>Chapters, summaries, and world state<br/>Separate model call for a new arc"]
    cache["Provider prompt cache<br/>Reuse the shared request prefix"]
    previous["Canon from previous volumes<br/>Condensed history for the next volume"]
  end

  subgraph cluster_response["Reply processing"]
    speakers["Speaker tags<br/>Parse names while streaming<br/>Variant-level assignments and chat colors"]
    corrections["Turn Corrections<br/>Check the cleaned reply<br/>One-time instruction for the next turn"]
    choices["Suggested Replies<br/>Stored with the reply variant<br/>Selected suggestion becomes the player’s turn"]
    image["Illustration request<br/>Check settings and cooldown<br/>Queue an image job"]
    media["Local media storage<br/>Generated images and chat attachments<br/>Cache supported linked images"]
  end


  player --> prompt
  prompt -->|Build request| narrator
  narrator --> response
  response --> parser
  parser -->|Commands in order| commit
  commit -->|Effects saved with the reply| active
  active -->|Apply or restore the time| clock
  setup --> prompt
  setup --> author
  author --> prompt
  snapshot --> stateupdate
  stateupdate -->|Version anchored near its turn| prompt
  lore --> prompt
  recent --> prompt
  recall --> recent
  earlier --> prompt
  summarytime -->|Age at summary publication| prompt
  summarynotes --> prompt
  rules --> prompt
  dice --> prompt
  player --> skill
  skill --> prompt
  clock -->|Check skill availability| skill
  player --> router
  router --> prompt
  director --> scene
  scene -->|Entry in prompt history| prompt
  prompt --> view
  active --> inventory
  active --> notes
  active --> director
  clock -->|Note expiry| notes
  clock --> custom
  clock -->|Deadline and activation| director
  clock --> snapshot
  inventory --> snapshot
  notes --> snapshot
  custom --> snapshot
  snapshot --> prompt
  clock --> router
  clock --> recent
  active --> rendered
  response --> speakers
  speakers --> rendered
  speakers --> prompt
  active --> corrections
  corrections -->|One-time correction for the next turn| prompt
  parser --> choices
  choices --> player
  commit --> image
  image -->|Generated illustration| media
  media --> rendered
  select -->|Replay accepted effects| active
  regenerate --> prompt
  active --> fork
  active --> volume
  active -->|Selected history| chapters
  clock --> chapters
  chapters -->|Closed chapter snapshot| evidence
  evidence -->|Chapter and summary instructions| summarize
  evidence -->|Same chapter and lorebook instructions| dynamic
  evidence -.->|Shared request prefix| cache
  summarize --> index
  active --> index
  index --> recall
  active --> earlier
  summarize --> summarytime
  summarize --> summarynotes
  dynamic --> lore
  summarize --> planner
  snapshot --> planner
  planner -->|Saved arc and directives| director
  volume --> previous
  previous --> recent
```

## Getting started

1. [Download and install AIWORLDING for Windows](https://www.aiworlding.app/en/download).
2. In **Settings → API**, connect a model through a provider or a compatible local server.
3. In **Settings → Embeddings**, set up an embedding model to search lorebooks and past chapters by meaning. [Set up embeddings](docs/embeddings.md)
4. Open a character card in **Gallery** and select **Start Chat**.

Your cards and chat history are stored on your PC. If you use a cloud model, requests are sent to the provider you select.

This repository hosts [Windows installers and release notes](https://github.com/FixAdmin/AiWorlding/releases).
