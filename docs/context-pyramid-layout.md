# Configuring the Context Pyramid layout

How System Preset is structured, how to move blocks and groups, save your own layout, verify the request afterward, and restore the default.

<a name="section-settings-pyramid-default-layout"></a>

## How System Preset is structured

The official layout serves as the default reference and includes five main parts from top to bottom:

*System Preset from top to bottom: block number, block name, and message role.*

| Order | Role or type | Contents |
| --- | --- | --- |
| 1 | Developer group | Global Instructions → Character System Prompt / Main Prompt. |
| 2 | User group | User Persona → Character Profile → Character Extensions → Scenario → Example Messages → Permanent Memory → Static Lorebook → Earlier Player Lines. |
| 3 | Chat History · Mixed | Prepared history messages with their original roles. |
| 4 | User group | Dynamic Lorebook → Character Post-History / Final Instructions → Retrieved Raw / Dialogue Flashbacks → Retrieved Chapters → Persona Dice. |
| 5 | Current User Message · User | Important, followed by Current User Text. |

By default, Important contains: Image Generation Instruction → Suggested Replies Instruction → Start Correction → Prompt Router Instruction → Persona Skill.

System Preset is the official read-only layout; despite its name, not every group in it uses the System role. To change the structure, create a copy with Duplicate and edit that copy.

<a name="section-settings-pyramid-blocks"></a>

## Moving blocks and entire messages

Dragging a group's handle moves the entire message with all of its contents, while an individual block can be dragged within its group, into an adjacent area, or into an open gap. Use the Move up and Move down buttons next to a block to reorder without a mouse.

When you move a block into another group, it takes that group's role. Dropping a block into an empty gap creates a standalone message with its previous role. If a regular group becomes empty after you move its last block out, the editor removes that group automatically.

For example, moving Static Lorebook from a User group into a Developer group sends all entries from that lorebook with the Developer role, while shifting a row inside the same User group changes only the text order.

Each block in the pyramid exists once: moving it changes its position without making copies. You still edit the actual text inside each card or module's own settings.

<a name="section-settings-pyramid-structure-rules"></a>

## Elements that must stay in the layout

A valid layout includes each of the 20 content blocks exactly once, either inside a regular group or inside Current User.

The Chat History and Current User Message nodes must also appear once each. Inside Current User, one Current User Text block and one Important container are required. You can leave Important empty, whereas every regular group must hold at least one block.

To omit data from a request, turn off the source in its own settings; removing a required row breaks the preset.

<a name="section-settings-pyramid-boundaries"></a>

## Join and Split: how boundaries work

The Join button merges two adjacent regular groups that share the same role into a single message while keeping block order. It appears only at a valid boundary: you cannot join groups with different roles, Chat History, or Current User.

The Split command divides a regular group into two separate messages with the same role at the chosen gap. To give the second part a different role, split the group first, then change the new message's role.

| Before | Action | After |
| --- | --- | --- |
| User: Scenario + Example Messages | Split between blocks | User: Scenario and a separate User: Example Messages. |
| User: Scenario; followed by User: Example Messages | Join | One User message containing both blocks. |
| Current User containing the Persona Skill block | Split into standalone message on the block | A separate User group for Persona Skill; your message text stays in Current User. |

Adjacent groups with the same role stay separate in the editor until you click Join. Because some providers merge or reformat adjacent messages when sending, check both your saved layout and the assembled request in the preview.

<a name="section-settings-pyramid-empty"></a>

## Why a row is listed when no text appears in the request

The layout controls only where sources sit, while actual text depends on each module's settings and the current scene. A disabled feature, empty card field, unselected skill, or empty search leaves that row blank.

- When a source has matching data, its block enters the assembled request.
- When a source is turned off in its own settings, moving its row in the pyramid does not turn it on.

Editor rows have no on/off switches. For instance, moving Image Generation Instruction does not turn on Image Guidance, and moving Dynamic Lorebook does not start automatic entry creation; check the source's own setting and open Prompt Preview.

Empty blocks and groups never send blank messages, and boundaries between non-empty sections stay separate until you click Join.

<a name="section-settings-pyramid-presets"></a>

## Creating, saving, and applying a layout

1. Open **Settings → Experimental → Context Pyramid**.
2. Select **Duplicate** on a starting layout or click **New Preset** to build your own.
3. Enter a clear name and adjust the roles, boundaries, or block order you need.
4. Wait for autosave to finish: **Unsaved** and **Saving** mean changes are still being written; if saving fails, click the retry button.
5. Check the **Quality** and **Compatibility** ratings, review any warnings, and click **Use** to make the layout active.

The preset open in the editor is only selected for viewing and editing, while outgoing requests use the layout marked Active. After duplicating or creating a preset, your previous layout stays active until you apply the new one with Use.

Editing an already active custom preset affects subsequent requests as soon as it saves, so make a copy before experimenting. Existing replies in chat history stay unchanged when you switch layouts.

Preset names and the number of custom presets are capped by app settings. An invalid draft stays saved in the list so you can finish fixing it, though it cannot become active; if the active preset is damaged, the app falls back to System Preset and shows a warning.

<a name="section-settings-pyramid-assessment"></a>

## Quality and Compatibility: what the ratings check

The Assessment panel checks structural integrity and compatibility with known provider formats locally, without sending a test request, checking your API key or plan, or grading model reply quality.

| Metric | Values | How to read |
| --- | --- | --- |
| Quality | High / Medium / Low | High means a sound structure with no issues; Medium appears, for example, when context uses the Assistant role; Low indicates a broken required rule. |
| Compatibility | Native | The layout is sent without adaptation or restrictions under known provider rules. |
| Compatibility | Adapted | When sending, the provider adapter reshapes parts of the layout, such as moving Instructions or late instruction groups. |
| Compatibility | Degraded | The wire format alters the meaning of some context, such as a context group in the Assistant role; expand the details before applying. |
| Compatibility | Blocked | The structure contains an error and cannot be applied; fix the reported issue first. |

Quality checks the validity of the layout itself, while Compatibility shows whether role remapping happens on send, so High paired with Adapted is normal. Expand the messages beneath the ratings to read full details; click Retry assessment to re-run the check after an error without altering your preset.

<a name="section-settings-pyramid-preview"></a>

## How to verify the request after editing

Activate the preset, open the chat you want to inspect, and check [Prompt Preview](prompt-preview.md), which shows the exact request prepared for your selected provider.

1. Confirm that the expected blocks are non-empty and present in the assembled prompt.
2. Check their position relative to chat history and the current message.
3. Verify message roles and boundaries after splitting or joining groups.
4. Open the Important container to make sure the tags hold the exact hints you want.
5. If a block is missing, check that feature's source setting; if a role changed, check provider compatibility.

Prompt Preview shows the request as of when you opened it; refresh again after switching personas, skills, instructions, or memory settings. To test layout differences fairly, change one variable at a time while keeping the same model, history, and source text, or use Benchmark Lab for systematic comparison across multiple cases.

<a name="section-settings-pyramid-example"></a>

## Example: moving final instructions into a separate group

Suppose a character card's final instructions ask the model to write shorter replies. In System Preset, that block sits after Chat History inside a shared User group, and you want to send it with the Developer role without changing its text.

1. Duplicate System Preset and give the copy a test name.
2. Find the **Character Post-History / Final Instructions** block and drag it into a gap outside its group, or use Split to separate it.
3. Set the new group's role to **Developer** while leaving neighboring blocks in User.
4. Check the Assessment panel: a late instruction group receives the Adapted status on some provider formats.
5. Wait for saving to finish, click Use, and verify the final request in Prompt Preview.

This changes only one block's boundary and role. If your chosen provider converts a late Developer group back into User, model behavior may stay the same, and conflicting wording inside the card still needs to be edited on the card itself. You can return to the original setup anytime with System Preset.

<a name="section-settings-pyramid-recovery"></a>

## Restoring the default and deleting a preset

Clicking Restore default selects and immediately activates System Preset while keeping all custom presets in your library. Your character, Smart Context, API profiles, and chat settings stay untouched.

Custom presets require confirmation before deletion, while the built-in System Preset cannot be edited or deleted. Make a copy before deleting a layout you might want later.

Context Pyramid has no Off switch because every request uses a layout; to omit a specific hint, disable its source module instead. If Use is disabled, wait for saving to finish, resolve any structural errors, or check whether that preset is already active; Retry save re-attempts writing the preset without calling a model.

## See also

- [Context Pyramid](settings-context-pyramid.md)
- [Context Pyramid blocks](context-pyramid-blocks.md)
