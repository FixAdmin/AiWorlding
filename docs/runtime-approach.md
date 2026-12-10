# What makes AIWORLDING’s approach different

How AIWORLDING connects a single narrator reply, the state of the selected variant, and the prompt for the next turn.

[Open the interactive architecture map](https://www.aiworlding.app/docs/architecture-diagrams/viewer.html?map=architecture-map&lang=en)

<a name="section-turn"></a>

## How a turn works

AIWORLDING is a narrative-first engine for text RPGs. It generates the next scene efficiently from the player’s chosen path. The narrator plays the characters and decides what happens in the scene. The game state gives the narrator the current time, relevant memories, and the consequences of earlier turns.

In an ordinary turn, the engine prepares the request and calls the narrator once. The narrator returns the scene and game commands in one reply. The engine applies the accepted commands and saves their effects with that reply. Background jobs prepare material for later scenes. A summarizer condenses finished chapters, the lorebook records facts, and Narrative Director plans events that the narrator can bring into play.


Solid arrows show the turn’s data flow. Dashed arrows show background work.

```mermaid
flowchart LR
  player["Player"] -->|Action or dialogue| prompt["Build the request"]
  inputs["Memory, rules, and scene state"] -->|Within the token budget| prompt
  prompt -->|One model call| narrator["Narrator"]
  narrator -->|Scene and commands| runtime["Parse and apply commands"]
  runtime -->|Accepted effects| variants["Saved variants"]
  variants -->|Selected outcome| world["World state and clock"]
  world -->|Time, items, and active notes| inputs
  world -->|In-game deadlines| director["Narrative Director"]
  director -->|Active directive| inputs
  variants -.->|Closed chapter| jobs["Background summaries and lore updates"]
  jobs -.->|Prepared memory| inputs
```

<a name="section-state"></a>

## Can you reach Rina before the patrol?

Rina stole the key to the restricted wing from the archive. She’ll wait on the greenhouse terrace until **22:00**, when the night patrol starts. In chapter one you told her, “If I get held up, hide the key under the third pot by the fountain.” A Runtime Note records where and when to meet her. The Narrative Director directive also expires at 22:00.

You write, “I cut across the courtyard.” In one reply, the gate is open and you reach the terrace at **21:50**. There’s still time to talk to Rina and head inside together. In the alternative reply, a patrol forces you to go around by the gallery. At **22:10** the terrace is empty and the note and directive have expired. If Earlier Player Lines retrieves your old words, the narrator can pick up the scene at the fountain.

Swipe back to the saved reply with the open gate and the engine restores **21:50**. You can still meet Rina. If the notes block is enabled, the next request includes the reminder again.




```mermaid
sequenceDiagram
  autonumber
  actor Player
  participant Runtime
  participant World as World state
  participant Director as Narrative Director
  participant Context as Context builder
  participant Narrator
  Player->>Runtime: Select the reply that reaches the terrace at 21:50
  Runtime->>World: Replay the accepted effects
  World-->>Runtime: Restore 21:50 and the state of the selected reply
  Runtime-->>Player: Show the selected scene
  Note over Player,Narrator: Selecting a saved reply needs no model call
  Player->>Context: I look for Rina on the terrace
  Context->>World: Read the state of the selected story
  World-->>Context: 21:50 and the terrace note
  Context->>Director: Get the current directive
  Director-->>Context: There is time to meet before the 22:00 patrol
  Context->>Narrator: Terrace scene, relevant memories, and current time
```

<a name="section-architecture-map"></a>

## Full turn map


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

<a name="section-system-connections"></a>

## How the systems connect

| Connection | What happens |
| --- | --- |
| Card, history, and Router → request | Context Pyramid sets block order and roles. Lorebooks, memory, and scene rules enter when their conditions and budgets allow. |
| Narrator → runtime → selected timeline | The narrator writes the scene and commands in one reply. The runtime validates commands and stores accepted effects with that reply. Selecting a saved reply replays its effects without another model call. |
| World Clock → notes, mechanics, and Director | Story time governs note expiry, resource changes, skill cooldowns, directive deadlines, and Prompt Router’s reset interval. |
| Selected history → memory and new volumes | Token limits and large story-time jumps affect chapter boundaries. A fork copies history up to the chosen point. A rollover carries forward condensed canon and a baseline for mechanics. |
| Closed chapter → two background jobs | Summarization and Dynamic Chat Lorebook start their requests with the same rules and chapter text. Summaries feed memory and planning. Extracted facts feed the dynamic lorebook. |
| Plan and state → next turn | Narrative Director checks deadlines and transition rules. The next request can include the active directive, clock, visible notes, and other enabled state blocks. |
| Earlier Player Lines → verbatim quotes | A character limit controls how much earlier dialogue to include. Player lines are ordered chronologically and grouped by story day, such as `[Day 1]`. |
| Semantic recall → Compress messages | Under Settings → Smart Context → Memory recall, `Compress messages` trims results after search and ranking. Player lines stay intact. The narrator’s side keeps paragraphs with quoted dialogue or thoughts in double parentheses. If none match, a paired reply remains intact and an unpaired result is skipped. |
| Summary publication → age labels | Permanent summaries use the clock at the last publication as their reference. By default, ages are grouped in 12-hour buckets and labels younger than six game hours are hidden. Advancing the clock between publications leaves this part of the request stable. |
| Scene Direction → fixed position | The directive enters as a separate entry. Later turns in the same episode keep its position relative to history, helping preserve the request prefix. |
| Summarizer → Summary Notes | The summarizer can keep a short reminder about a fact or loose end. The latest nonempty notes follow the permanent summaries and share their context budget. Runtime Notes expire according to World Clock. |
| Cleaned reply → Turn Corrections | Enabled modules check the cleaned reply and can add a one-time instruction to the next player turn. They make no additional model call. |
| Speaker tags → dialogue and speakers | The narrator names the speakers in its reply. The runtime parses tags during streaming, saves line assignments with the reply variant, and assigns colors within the chat. Templates that request the cast can receive the registered names. |
| Instructions → illustrations and suggestions | Editable instructions tell the narrator when to request an illustration or suggest a reply. The engine queues accepted image requests. The optional Image Prompt Writer can expand the description. Suggestions stay with their reply variant and become a player turn when selected. |
| Persona → D20 → request | An enabled check rolls before the model call. Regenerate rolls again. Selecting a saved reply restores its stored roll. |
| Persona skill → instruction and cooldown | The chosen skill adds a text instruction to the request. Its cooldown starts when the reply is saved and follows World Clock. Regenerate reuses the instruction from the original turn. |
| Prose and commands → parser | XML Runtime reads commands embedded in prose. Quoted examples and code blocks remain text. Valid commands can be applied alongside a rejected command. A write failure rolls back the transaction. |
| Model artifacts → cleaned history | Recognized unsupported control markup is stripped from the visible reply. For example, the parser can strip `<narrative_tag>…</narrative_tag>` and apply a valid time command beside it. The original output stays with the reply variant. |
| Images and links → local files | Generated images and imported attachments are stored locally. Supported remote images can be cached. Links resolve to saved media when available. |
| Volume Rollover → new volume | The optional background task prepares condensed canon and the next opening. The new chat inherits baseline mechanics and any active arc. Time skipped between scenes counts toward the clock and note expiry. |
| Context Pyramid → final request | The pyramid sets block order, roles, and boundaries. Start Correction adds instructions within its configured scope. The card’s Tool Prompt describes commands. As State Update changes, new versions are pinned beside the relevant turns in prompt history. |

<a name="section-context-assembly"></a>

## How Context Pyramid assembles the request

The standard preset starts with system instructions, character and player profiles, scenario material, permanent memory, static lore, and Earlier Player Lines. Recent conversation history keeps the original speaker roles. State Update and Scene Direction can enter near the end of that history on first use and keep their positions in later requests. Activated dynamic lore, retrieved chapters, and retrieved dialogue follow the history.

The current player message is separate. Depending on the preset it can include the chosen persona skill, image and suggested-reply instructions, Start Correction, Prompt Router instructions, and a resolved D20 roll. The card’s Tool Prompt describes its commands. Prompt Preview shows what the engine assembled for this turn.

<a name="section-model-history"></a>

## What goes back into the model’s history

The engine builds a model-facing copy of recent history from the selected replies and their saved effects. The visible chat shows cleaned prose.

- **Time.** Runtime Fallbacks is off by default. When it is off, a reply without a time command leaves the clock unchanged. With the setting on, Turn Time supplies the fallback step. A template that requests `{time_now_line}` can show the result beside a past reply as `<time set="21:50" />`. With Runtime Fallbacks off, explicit `<time add="…" />` commands retain their relative form in history.
- **Directive signals.** Scene Direction is anchored near the turn where the directive enters the request. Explicit `awaiting`, `fulfilled`, and `cancelled` signals let the model see what it decided earlier.
- **Missing signal.** With Runtime Fallbacks enabled and the active directive present in the request, the engine can project `<arc_directive status="awaiting" />` beside an eligible recent reply after that anchor. The marker leaves the directive open. A valid outcome or the deadline determines what happens next.

The engine remembers each saved reply’s fallback policy for replay. The current setting separately controls which synthesized lines appear in the next request.

<a name="section-technology-stack"></a>

## Where each technology is used

The desktop window and LAN web client use the same React interface and connect to the Rust engine running on the host computer.

| Layer | Technology | Role |
| --- | --- | --- |
| Interface | React, TypeScript, Vite | Chat, card editing, game panels, and context diagnostics. Vite builds the interface. |
| Desktop | Tauri 2 and WebView2 on Windows | Hosts the desktop interface. Typed Tauri commands connect React and Rust, with TypeScript definitions generated by Specta. |
| LAN browser | Axum, HTTP API, SSE, OpenAPI | The embedded server serves the interface. HTTP carries commands and SSE streams updates. |
| Game engine | Rust and Tokio | Assembles requests, calls providers, applies XML commands, stores state, and runs background jobs. |
| Storage and search | SQLite, SQLx, FTS5, sqlite-vec | Stores chat history, variants, and effects. FTS5 handles full-text search and sqlite-vec supports vector search. Accepted mechanics effects and their journal can be written in one transaction. |
| Embeddings | ONNX Runtime or an external API | Computes embeddings on the host computer or through the configured service. |

[Phone and web access](mobile.md) · [Data storage](settings-storage.md) · [Embeddings](embeddings.md)

<a name="section-background-work"></a>

## What runs in the background

Chapter summaries, Dynamic Chat Lorebook updates, arc planning, image generation, and volume preparation run when their own conditions are met. Summarization and Dynamic Chat Lorebook can reuse the same chapter prefix. Scene Direction stays anchored in history and permanent summary age labels refresh when a new summary is published. Actual cache reuse depends on the model route and provider.

<a name="section-cache"></a>

## Where the engine saves tokens and calls

Each game command describes a change for the engine to apply. Smart Context selects memories within the token budget, and Prompt Router activates instructions relevant to the scene.

The summarizer and Dynamic Chat Lorebook can make separate requests for the same closed chapter. They start with the same rules and full chapter text. Task-specific instructions follow the chapter so a compatible provider can reuse the prefix.

<a name="section-setup"></a>

## Ready to play after connecting a model

Connect a model and start a chat with a character card. The full edition includes the clock, inventory, memory, and narrative planning. Cards, Prompt Router, and custom mechanics let you configure the rules for your own story.

<a name="section-inspect"></a>

## Check it in your own chat

Open Prompt Preview in the full edition, switch reply variants, and refresh the preview. Compare the clock and inventory with the values the model receives on the next turn.
