# Context Pyramid

How a model request is assembled, how blocks, groups, and messages work, and how the five roles differ.

<a name="section-settings-context-pyramid-concept"></a>

## What Context Pyramid is

Context Pyramid defines the structure of the request AIWORLDING sends to the model in a character conversation. It includes your line, instructions, character description, persona, world knowledge, memory, history, and current-turn cues. In the editor, you control the order of these materials, their roles, and message boundaries.

For example, you can pass a rule like "keep speech restrained" as an instruction, place a city description inside user context, and leave your reply as the last message. Rearranging, merging, or changing the role of those same texts alters the shape of the request, and the model may interpret them differently.

For regular play, the built-in System Preset works out of the box. When you want to test another block arrangement or compare delivery formats, create a custom layout and verify the resulting request on your chosen connection.

<a name="section-settings-pyramid-terms"></a>

## Block, group, message, and role

| Term | What it means | Example |
| --- | --- | --- |
| Block | Content from one source. In the pyramid you change its position; the text itself is edited in the card or settings. | Character Profile combines the character's description and personality. |
| Group | One or more blocks combined into a message with a shared role. Order inside the group is also set in the editor. | Global Instructions and Main Prompt sit together in one Developer group by default. |
| Request message | A separate unit of data sent to the model. It may not appear in the visible chat history. | A group containing world description goes out as a User message even though you did not type that text in the input box. |
| Role | The label telling the model and provider how to treat a message: instruction, user material, or assistant line. | User and Assistant separate the two sides of a dialogue. |
| Boundary | The divider between adjacent request messages. | Split divides a group into two parts; Join merges compatible adjacent groups. |

Top-to-bottom order sets the sequence of parts in the request. The number next to a block shows only its position in the list.

<a name="section-settings-pyramid-role-system"></a>

## System: system instructions

The System role marks a message carrying system rules, such as response format requirements or general scene constraints.

Moving text into System changes how it is delivered, though switching a role does not resolve contradictory text or stray dialogue written inside a description. Providers handle System differently, so check the compatibility rating and Prompt Preview.

<a name="section-settings-pyramid-role-developer"></a>

## Developer: app and character instructions

The Developer role is meant for app instructions and character behavior rules. In the standard layout, this includes the group containing Global Instructions and Character System Prompt / Main Prompt.

Depending on the provider, Developer is sent as a separate message or combined with opening system instructions. Verify the final shape of the request on your target connection.

<a name="section-settings-pyramid-role-instructions"></a>

## Instructions: dedicated instruction delivery

The Instructions role marks material the app sends as instructions in a provider-supported format. It sits next to System and Developer; its only tie to Global Instructions is the similar name.

With OpenAI Responses, a group with the Instructions role goes into a separate instructions field when placed as the very first outgoing message of the request. Placed later, it stays in place using the Developer role. Other providers may also adapt its position and format, so Compatibility for such a layout can show Adapted.

Pick this role when you want to send instructions through a service's native format and inspect the actual assembled request for that provider.

<a name="section-settings-pyramid-role-user"></a>

## User: user material and context

The User role marks the user side of the dialogue. In the standard layout, your lines as well as groups holding persona data, character details, world lore, and recalled memory are sent with this role. Those request messages are prepared by the app and do not add extra entries to chat history.

For example, a city description inside a User group remains reference material even if you change that group's role. An ordinary User group can be split or switched to another role, whereas Current User Message is always locked to User.

<a name="section-settings-pyramid-role-assistant"></a>

## Assistant: assistant-side material

The Assistant role marks a message as an assistant line. In chat history, these are replies already received from the model; if you assign this role to an ordinary context group, the model sees that reference text as if it had written it itself earlier.

The editor allows this setup, though Assessment marks a context group in the Assistant role as Medium and Degraded. For normal dialogue structure, return to System Preset.

<a name="section-settings-pyramid-role-limits"></a>

## Roles, characters, and provider formats

A role in the pyramid belongs to the request message, while the speaker name belongs to a line inside history. Descriptions of your persona and conversation partner can be sent inside a User group without altering participant names in the chat.

System, Developer, and Instructions are for instructions, while User and Assistant are for dialogue material. Because every provider interprets roles in its own way, reordering blocks alone cannot guarantee one universal hierarchy across all models.

Anthropic and Google move leading instruction groups into a separate system section, and may convert instruction groups placed after user material or history into User at that same position. OpenAI Responses keeps positions intact while adapting Instructions. Your layout saved in the app remains untouched.

Chat History shows the role Mixed because it already holds messages with their own roles. The Tool role cannot be chosen for an ordinary group: tool rows in history belong to calls from supported tools.

## See also

- [Instructions and presets](instructions.md)
- [Prompt Preview](prompt-preview.md)
- [Smart Context](smart-context.md)
- [Lorebooks](lorebooks.md)
- [Prompt Router](prompt-router.md)
- [Image Generation](images.md)
- [Benchmark Lab](benchmarks.md)
- [Context Pyramid blocks](context-pyramid-blocks.md)
- [Configuring the Context Pyramid layout](context-pyramid-layout.md)
