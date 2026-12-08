# Response variants

Variants live in the same turn slot of your conversation. The story continues from whichever variant is currently open.

<a name="section-what-is-variant"></a>

## What is a response variant?

Variants hold multiple assistant replies for the same conversation turn. You can compare different lines and tones without creating separate chat branches. The conversation continues from whichever variant is currently open.

For example, at a locked door, the model might suggest looking for a key in the first reply and negotiating with the guards in the second. If you just want to pick the best reply before continuing, variants are enough; if you want to play out both paths, create a branch.

Keep cost and speed in mind: Regenerate calls the model again and may be billed by your provider, whereas switching between existing variants is instant. Until a new reply is accepted, the world clock, thinking panel, and dice rolls stay bound to the currently open variant.

<a name="section-editing-versus-alternative"></a>

## Editing a message vs. generating an alternative

### Editing a message

Choose Edit from the message menu, adjust the text, and click Save (Cancel discards changes). On desktop, Enter saves the edit, Shift+Enter adds a newline, and Esc cancels; on mobile, save with the Save button.

Once saved, the new text appears immediately in the conversation.

#### Limits and side effects

A message that is already part of a summarized chapter may be locked from editing. When editing is allowed, the chapter summary does not recalculate automatically and may drift out of sync with the updated text.

> **If editing is locked**
>
> Save your revised text separately rather than trying to bypass the lock. To refresh summaries after an allowed edit, run context maintenance in Chat Settings.

<a name="section-regenerate"></a>

## Generate an alternative

### Variants and greetings

When a reply has multiple versions, use the switch arrows, counter, or dropdown list. On mobile you can swipe between replies, and on desktop you can click the switch zones. Switching is locked while loading or generating.

The selected variant becomes the active continuation at that point in history without sending a new request to the model.

#### Generate another version

The Regenerate button creates a new variant for the latest assistant reply. This sends a new request to your provider and may incur extra charges.

#### Choose a character greeting

Before the conversation starts, Greeting Selector shows the card's primary greeting followed by alternate greetings in their saved order. If a card has only one greeting, the selector is hidden; picking a starting greeting does not modify the character card.

<a name="section-select"></a>

## Switch variants

Step through replies with the arrows, dropdown list, or swipe gesture. If there is only one variant so far, the switcher is hidden; during loading, switching may be locked.

*Variant 2 of 3 is open on the reply. The arrows switch between adjacent variants.*

<a name="section-kept-until-accepted"></a>

## What stays until the new reply is accepted

The world clock and time-dependent resources stay with the current variant until the new reply finishes and is accepted. Cancelling generation, hitting an error, or getting an empty response does not advance time. An accepted variant recalculates the clock for itself, and switching back to an earlier variant restores its time and resources while keeping manual edits and confirmed commands.

Each variant keeps its own reasoning panel if the model returned one. Running Regenerate does not overwrite the reasoning saved on existing variants.

Dice rolls for that turn are rolled fresh when you intentionally click Regenerate. If you stop generation before the new reply is accepted, the previous rolls are restored. [How d20 checks work](dice.md).

<a name="section-context"></a>

## Active variant and context

Subsequent turns always build on whichever response variant is currently open.

The **Reasoning Continuity** slider in Chat Settings controls whether the selected variant's native reasoning is sent in the next request (Off, Last N, or All). The thinking panel shown in the UI is not copied into the prompt.

<a name="section-branch"></a>

## When to use a branch

If both replies are good and you want to develop both paths further, create a [conversation branch](branches.md).

## See also

- [Chat and messages](chat.md)
- [Conversation branching](branches.md)
- [Prompt Preview](prompt-preview.md)
- [Dice Checks](dice.md)
