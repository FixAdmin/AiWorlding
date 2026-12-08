# Slash Commands

Type a forward slash to open the slash command list and run an action instead of sending an ordinary message.

<a name="section-slash-menu"></a>

## Find and run a command

Type `/` in the message box and start typing a name. The menu matches by name, alias, or keyword; select an item with your keyboard or mouse to run the action.

*System commands menu above the chat composer: selected /switcher command with /chats alias, matching command list, and keyboard hints at the bottom.*

To send text starting with a slash as an ordinary message, begin with two slashes `//`. Only commands supported in the current chat and edition appear in the menu; an unknown command will not run.

<a name="section-chat-input-actions"></a>

## Run a command, route, or skill from the input box

| Task | How to trigger | What happens |
| --- | --- | --- |
| Run a chat command | `/` followed by the command name, such as `/timeadd 2h`. | Runs the action according to the command table below. |
| Choose a Prompt Router route | `$` and the short route name, followed by your message text. | Sends the selected instruction along with your turn. [Manual route example](chat.md#section-send). |
| Use a persona skill | Hold Send, choose a skill, and send your message. | Attaches the skill's instruction to your next turn. [How to use a skill](mechanics.md#section-persona-skills). |

<a name="section-slash-catalog"></a>

## Command reference

| Command and aliases | Arguments | Action and conditions |
| --- | --- | --- |
| `/help` (`/commands`) | [command] | Without an argument, opens the Browse list; with a command name, shows quick help in the input box. |
| `/settings` (`/config`) | None | Opens the Chat Settings panel. |
| `/switcher` (`/chats`) | None | Opens the conversation list for this character. |
| `/newchat` (`/new`) | None | Starts a new conversation with the current character. |
| `/character` (`/char`) | None | Opens the current character's card. |
| `/imagen` (`/image`, `/img`) | `<image prompt>` | Requests an illustration for the latest completed assistant reply; requires a text description and a configured image source. |
| `/timeset` (`/time-set`, `/clockset`) | `<HH:MM>`, such as `9:05` | Advances the world clock to the next occurrence of that time (next day if that hour has already passed). Requires manual time control to be enabled. |
| `/timeadd` (`/time-add`, `/clockadd`) | Duration using `m`, `h`, `d`, such as `2h 30m` | Advances the world clock by the specified interval. Requires manual time control to be enabled. |
| `/diagnostics` (`/diag`) | None | Downloads diagnostics for the active chat when available in your build. |
| `/directivedone` (`/directive-done`, `/directivecomplete`, `/arcnext`) | None | Marks the active Narrative Director directive as fulfilled when directive controls are enabled. |
| `/directive` (`/directiveto`, `/directivejump`, `/arcdir`) | A positive number, such as `3` | Switches the active arc to the directive with that number when directive controls are enabled. |
| `/promptRouterCancel` (`/cancelPromptRouter`) | None | Stops an active Prompt Router run when Prompt Router cancellation is enabled. |
| `/speakcolorreset` (`/speakercolorreset`, `/speakercolors`) | None | Rebuilds speaker colors in the current chat when color reset is enabled. |
| `/speaktagswap` (`/tagswap`, `/speakertags`) | `paragraph` | Converts speaker tags in the current chat's history to XML paragraph format. Hidden from Browse; type it directly. |

Aliases work identically to the primary command names. If a command does not appear in suggestions, its feature is turned off in your build or in the current chat.

<a name="section-slash-image"></a>

## Request an image with /imagen

1. Connect an image source and wait for the current assistant reply to finish.
2. Open the chat and select the variant of the latest reply you want to illustrate.
3. Type `/imagen` (or the alias `/image` or `/img`) followed by a short visual description.
4. Send the command and follow the generation card under the assistant reply.

For example: `/imagen Stone bridge in rain, warm lantern light, view from the riverbank.` The command adds an image card to the latest completed reply. It does not add a message to chat history, and the image is not automatically attached to the next model request.

Manual generation works even when Image Guidance is off, as long as an image source is configured. Image Guidance only prompts the model to suggest illustrations on its own. See [Image Generation](images.md) for details on jobs and retries.

> **Check the active variant before running**
>
> Without a completed assistant reply or a text description, the command will not start generation.

## See also

- [Chat and messages](chat.md)
- [Image Generation](images.md)
- [Attachments and media](attachments.md)
