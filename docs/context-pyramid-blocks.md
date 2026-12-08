# Context Pyramid blocks

What each request block contains: instructions, persona, card, memory, world lore, history, current turn, and Important.

<a name="section-settings-pyramid-identity-blocks"></a>

## Instructions, persona, and card: what each block contains

| Block in editor | Content and source | Purpose |
| --- | --- | --- |
| Global Instructions | Active shared instructions allowed by chat and character settings. | General reply rules; check toggle state and text in instruction settings. |
| Character System Prompt / Main Prompt | Main system text from the character card. | Author directions on how to portray the character. |
| User Persona | Description of the active participant persona. | Details about who you are speaking as in the conversation. |
| Character Profile | Character description and personality combined into one block. | Consistent character image; separate Description and Personality rows do not exist in the pyramid. |
| Character Extensions | Additional instructions from the card meant for the model. | Supplement the main profile; creator notes meant for readers do not enter here. |
| Scenario | Scenario from the character card. | Starting situation and circumstances of the meeting. |
| Example Messages | Dialogue examples from the card. | Establish the desired speech and reply style. |
| Character Post-History / Final Instructions | Final instructions from the card. | Reminders that usually sit after history right before the reply; in a custom layout you can move them. |

For example, in a guide character's layout, Character Profile sets a reserved manner, Scenario describes meeting at the gates, Example Messages demonstrates brief lines, and Main Prompt holds the role. Separate blocks let you move example dialogue while keeping the character description in place.

To edit personality or scenario text, open the [character card](characters.md), and use the pyramid only to change the order of ready material. If a card field is empty or turned off, its row stays empty in the request.

<a name="section-settings-pyramid-memory-blocks"></a>

## Memory, world lore, and recalled history

| Block in editor | What it represents | What it depends on |
| --- | --- | --- |
| Permanent Memory | Always-included memory gathered by Smart Context. | Memory status, summaries, and allocated budget, without resending the full archive. |
| Static Lorebook | Lorebook entries with permanent activation. | Book links on the character, entry rules, and budget. |
| Dynamic Lorebook | Lorebook entries with conditional activation. | Activation rules of specific entries created manually or by the model. |
| Earlier Player Lines | Earlier player lines added by a separate module. | Module toggle and character cap on top of recent history. |
| Retrieved Raw / Dialogue Flashbacks | Original messages from the archive matched to the current topic. | Semantic search, index readiness, and budget. |
| Retrieved Chapters | Summaries and materials from recalled story chapters, separate from recent lines. | Chapter readiness, search, and budget. |

> **Dynamic Lorebook vs. Dynamic Chat Lorebook**
>
> In the pyramid, the Static and Dynamic blocks separate always-active entries from conditionally active ones. The separate Dynamic Chat Lorebook feature automatically creates entries for a specific chat in its own settings; moving the Dynamic Lorebook row does not trigger generation.

For example, a basic world rule comes from an always-active entry, tavern details activate when mentioned, and an old conversation about the innkeeper surfaces through semantic search. Reordering changes where these blocks sit in the request, while search precision and summaries are tuned in their own sections.

First [Smart Context](smart-context.md) and [Lorebooks rules](lorebooks.md) select the material, and then the pyramid arranges the finished blocks. Moving Retrieved Chapters higher in the list does not run search or widen the model's context window.

<a name="section-settings-pyramid-turn-blocks"></a>

## Current-turn cues

| Block in editor | Purpose | How it is used |
| --- | --- | --- |
| Persona Dice | Dice roll result for the current turn. | Passes the already-calculated roll outcome. |
| Prompt Router Instruction | Text of the route triggered in Prompt Router. | Adds the route instruction; routing rules themselves are set up separately. |
| Image Generation Instruction | Hint telling the model to prepare an illustration prompt. | Runs when Image Guidance is on; the manual /imagen command runs separately. |
| Suggested Replies Instruction | Instruction to suggest next reply options. | Controls turn suggestions; displaying Suggested Replies and mechanics are configured separately. |
| Start Correction | Hidden instruction from shared Chat Settings for opening or all turns. | Applies only to the first saved user turn in a chat by default; the second mode applies it to every player turn. |
| Persona Skill | Instruction for the persona skill selected for the current turn. | Passes the prepared skill into the request; the skill itself is picked in chat. |

These rows reserve positions for cues that do not appear on every turn. To check where they land in a request, set up a matching scene—for example, pick a skill or enable the relevant instruction.

For example, when inspecting tracks, Persona Skill passes the skill instruction and Persona Dice adds the roll result. Separate scene guidance is added by the planner: [how Narrative Director sets Scene Direction](narrative.md#section-arc).

<a name="section-settings-pyramid-history"></a>

## Chat History: history with its own roles

The Chat History block inserts conversation messages while preserving their original order and dialogue sides inside. That is why the editor displays its role as Mixed without letting you pick another role.

You can move the entire history block above or below other request groups as a whole. Join and role changes on adjacent groups do not apply to Chat History.

How many detailed lines sit inside this block depends on memory settings and the context budget: older events move into summaries and retrieval blocks.

<a name="section-settings-pyramid-current-user"></a>

## Current User Message and Current User Text

Current User Message assembles your current turn with a locked User role, while Current User Text holds the text of your line. Attached images and files also belong to this message and do not appear as separate rows in the editor.

Inside Current User Message, you can reorder your line, the Important container, and nested blocks: for example, placing cues before your text or moving them after it without affecting the line itself.

You can drag an ordinary block from an external group into Current User, where it takes on the outer User role, or move it back into another group and adopt that group's role. When splitting a block into a standalone message outside Current User, it starts as User, after which you can change the new group's role.

Current User Text always stays inside the current user message: you can shift it relative to neighboring items in the container, but you cannot pull it out as a separate block or switch it to Developer.

<a name="section-settings-pyramid-important"></a>

## Important: tagged area inside User

The Important container collects nested blocks inside Current User Message and wraps them in `<important>…</important>` tags inside that same user message when sent.

In the default layout, Important sits before Current User Text and holds five blocks: Image Generation Instruction, Suggested Replies Instruction, Start Correction, Prompt Router Instruction, and Persona Skill. Only the blocks that have text on the current turn enter the request; if all five are empty, empty tags are omitted.

You can freely move blocks into and out of Important, change their order inside, and move the container itself above or below your reply text. An empty Important container remains in the editor as a slot for future blocks; how closely the model follows Important tags depends on the model itself.

## See also

- [Context Pyramid](settings-context-pyramid.md)
- [Configuring the Context Pyramid layout](context-pyramid-layout.md)
