# Personas

A persona sets your name, character description, and available skills for conversations.

<a name="section-what-is-persona"></a>

## What is a persona?

A persona describes who you are inside the story: your name, character notes, and structured skills for mechanics. While a character card answers "who am I talking to," a persona answers "who am I in this scene."

For example, with the same archive keeper, you can start one chat as a shy newcomer and another as a seasoned investigator. Only your own role changes; the character card stays the same.

Your selected persona stays bound to that specific conversation. If the model calls you by the wrong name, check the persona switcher in the chat header.

<a name="section-create"></a>

## Create a persona

### Personas

While a character card defines who you talk to, a persona defines who speaks for you: your name, description, and an optional **Game Name** used in dialogue. Switching personas updates how the model sees your character without changing character cards or earlier conversations.

#### Name, description, editor modes, and avatar

The persona editor opens in two modes: **Manual** (a direct form for your profile, D20 checks, and skills) and **AI Editor** (model-assisted editing for your name, description, and skill text). Core changes save automatically.

| Field or action | What it does |
| --- | --- |
| Search | Filters the persona list in your library. |
| Create / select entry | Creates a new blank persona or opens an existing one. |
| Name | Required persona name in the library. |
| Game Name | Optional in-chat name; falls back to Name if left empty. |
| Description | Text description of your character sent to the model. |
| Avatar | Image shown in the library list and persona switcher. |
| Set as default | Makes the selected persona the default for future new chats. |
| Delete | Deletes the persona from your library after confirmation. |

#### Default persona and per-chat selection

Clicking **Set as default** marks a persona as **Default**, so new conversations use it automatically. Existing conversations keep the persona they started with.

To assign a different persona to an open conversation (or clear it), open **Persona Switcher** in the chat header. That choice applies only to the current conversation and stays intact even if you later change your default persona or delete another entry from the library.

> **Name priority in {{user}}**
>
> Name substitution checks per-chat personalization first, then the library persona's Game Name, and finally its Name. You can inspect the resolved result in [Prompt Preview](prompt-preview.md).

<a name="section-choose"></a>

## Choose a persona for a conversation

Open **Persona Switcher** in the chat header and select the persona for this story (clearing the selection to use no persona is also saved). The switcher sits on the right side of the header, as shown in [Chat header](chat.md#section-header-strip).

*Branch Controls (Persona selector): active persona and branch persona list on the left; World Time, Persona Skills, and Inventory on the right.*

<a name="section-default"></a>

## Default persona

> **Existing chats keep their selection**
>
> Your default persona is only applied to new chats. If you change it later or delete a previous persona, existing conversations are not reassigned automatically.

<a name="section-skills"></a>

## Persona skills

### Skills

Each persona can carry its own set of named skills that you can trigger in chats using that persona. Each skill has its own instruction and cooldown, while d20 roll settings apply to the persona as a whole.

#### Create and edit skills

In the skills section of the editor, you can switch between existing actions, add new ones (up to your configured slot limit), and delete ones you no longer need after confirmation. Manual drag-and-drop sorting is not available here. Saving requires non-empty **Protocol Name** and **System Instruction** fields; changes save automatically, and any failure stays visible next to the form.

| Setting | Effect |
| --- | --- |
| System Instruction | Action text sent to the model when you use this skill in chat. |
| Cooldown | Minimum interval before the skill can be used again; values are rounded and kept within allowed limits. |
| Avatar | Icon to quickly recognize the skill in the panel. |

#### Configure checks for a persona

In the **Checks** section of the persona profile, the **Enable D20 checks** toggle turns on dice rolls. When active, you can choose **1d20** (standard roll) or **d20 adv** (advantage) along with a numeric modifier in **+ Number**.

Dice settings are shared across the persona wherever it is active in chat, while cooldowns are tracked per skill. If a turn explicitly includes a roll formula in the message text, it overrides the persona's automatic roll for that turn: see [how d20 checks work](dice.md).

#### Use a skill in the right chat

Once a persona is assigned to a conversation, its skills and active cooldown timers appear in that chat's skills panel. Each skill tracks readiness independently using world time and chat rules, so other skills stay usable while one is still recharging.

#### Switch between Manual and AI Editor

The persona editor header includes a mode switcher between **Manual** and **AI Editor**. Manual opens all form fields, dice settings, avatar, Set as default, and deletion, while AI Editor opens a side-panel chat with the model.

1. Switch the editor to AI Editor and pick an API Profile.
2. Ask the assistant to update the persona's Name or Description, or to add or edit skill instructions.
3. Valid edits apply to the persona right away; open Changes or Review Changes to compare Before and Applied values, or click Reject to undo the latest unmodified result.

> **Limits of AI persona editing**
>
> AI Editor only modifies the persona's name and description, plus skill names and instructions; Game Name, avatar, D20 settings, and deleting the persona stay in Manual mode. If saving fails, Retry Apply retries writing the edit without calling the model again, and Reject only undoes the latest edit before any new messages or manual changes.

## See also

- [Core Concepts](concepts.md)
- [Game Mechanics](mechanics.md)
- [Character AI Editor](character-ai.md)
