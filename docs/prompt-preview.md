# Prompt Preview

Prompt Preview reveals the assembled model request, active sources, and token usage.

<a name="section-what-is-prompt-preview"></a>

## What Prompt Preview is

Prompt Preview shows the exact request assembled for the model: instructions, chat history, memory entries, and attachments. It is your main inspection tool when a character's reply doesn't match what you expected.

For example, you expect a character to remember a fact from a Lorebook. The preview immediately shows one of two things: either the entry never entered the request (so you check links, keywords, and token budget), or it did enter and the model glossed over it (so you refine the wording).

Prompt Preview works even before sending a message to your provider. Preset editors preview the template output, chat shows the live request context, and Benchmark Lab stores the exact snapshot from a test case.

<a name="section-open"></a>

## Open the preview

Open Chat Settings for the conversation you want to inspect and expand **Prompt Preview**. Click Refresh after changing parameters, swiping variants, or editing history, and keep an eye on the freshness label.

Clicking Refresh again cleanly cancels an unfinished build without an error.

*Prompt Preview window in Full Edition: Prompt Cache summary (reusable prefix and First Break) and assembled prompt blocks with the Cache break marker.*

In the Demo, the request text area stays intentionally blank even though the model still receives the assembled context. See [Demo vs Full Edition](preview-edition.md) for details.

*In Demo, the prompt text stays hidden while Wire Tokens remains visible. The model still receives the assembled request.*

<a name="section-inspect"></a>

## What to check

- Whether character card instructions and your selected persona are included.
- Which Lorebook entries triggered.
- Which recent messages, chapter summaries, and recalled snippets entered memory.
- Which image attachments are actually sent with the model request.
- How the token budget was divided and how tokens were counted.

<a name="section-tokens"></a>

## Tokens and estimates

### Tokens and context estimates

Token-counting rules come from app configuration and local vocabularies; there is no tokenizer switcher in user settings. Open Prompt Preview to inspect the actual assembled context and its token breakdown.

Estimates are only comparable for the same model and request structure, because different providers, tool schemas, and message wrappers count tokens differently.

#### What the estimate means

Provider-native token counts and local estimates can differ. Treat the local number as an early gauge as you approach the model's context limit, and inspect the assembled request for exact details.

If a provider rejects a request for exceeding context limits, read the provider error message and trim context size in Smart Context or Chat Settings; you never need to edit internal config files by hand.

<a name="section-template-preview"></a>

## Template preview

Inside preset editors, the preview shows only the rendered template text: it never sends a chat message or runs paid API calls.

<a name="section-extra-shell-reading-what-it-is"></a>

## Preview, tokens, and model calls

Preparing a request has three stages: building the readable text in preview, counting its length in tokens, and sending it to the provider. The Ready status in Prompt Preview means the text is assembled for inspection; the model has not received it yet.

<a name="section-extra-shell-reading-rendered-preview"></a>

## Rendered Prompt Preview in editors

In supported Experimental editors, the preview displays text assembled from the current template, including unsaved edits. The panel is read-only; make edits in the source fields above it.

| Status | What it means |
| --- | --- |
| Waiting | Data for the preview is still pending. |
| Loading | The preview is currently assembling. |
| Ready | The request is ready to read. |
| Error | Assembly failed; see the error message for details. |

If the panel is collapsed, click its header to expand it. Loading the preview never sends a message in chat.

<a name="section-extra-shell-reading-tokens"></a>

## Exact counts and estimates

When a matching tokenizer is available for the model, the app displays an exact token count; otherwise it shows an estimate. Check the accuracy label next to the number.

The counter on the character card, the assembled context size, and the provider Usage line measure different stages, so those numbers can differ. Switching models also changes the token count for the same text.

<a name="section-extra-shell-reading-code-copy"></a>

## Copying a code block

The copy button on a code block in chat or an AI editor copies only that snippet. The Copy action in the message menu copies the entire message.

<a name="section-extra-shell-reading-waiting"></a>

## Long replies and timeout limits

Total wait time includes model reasoning, tool execution, and text streaming. A timeout caps how long the app waits: by default, up to 15 minutes are allowed per request and stream unless a specific connection or setting sets a shorter limit.

You can interrupt a reply with Stop or cancel the operation, though the provider may still bill for the portion already processed. If generation fails with an error, save the failure details before trying again.

See [chat actions](chat.md) and [collecting diagnostic details](diagnostics.md).

## See also

- [Smart Context](smart-context.md)
- [Instructions and presets](instructions.md)
- [Attachments and media](attachments.md)
