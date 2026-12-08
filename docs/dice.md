# Dice Checks

Dice roll from a persona setting or a formula in text. The result appears under your message and is passed to the model.

<a name="section-what-is-dice-check"></a>

## Why roll dice in a story

A d20 check gives a turn a fixed numeric outcome: the rolled number plus success or failure. The app computes the roll, and the model receives the finished result to play out in the scene.

There are two ways to trigger a roll. Turn on automatic checks in a persona profile for that persona's general turns, or write a one-off bracketed formula in Post History, a suggested reply, or a previous reply to check a specific skill and difficulty.

If a turn has no formula, the chat runs as usual. You can hide the die badge under your message with Show Dice Rolls: the visible marker disappears, while the calculated result still goes to the model.

<a name="section-two-sources"></a>

## Two ways to roll

The **Enable D20 checks** toggle in a persona profile turns on automatic rolls for that participant. Mode selects a normal roll (Single) or an advantage roll (Advantage), and Modifier sets a numeric adjustment. While checks are off, these fields are disabled.

A bracketed formula sets a check for one specific turn: skill, difficulty, advantage, or disadvantage. When a formula runs on a turn, the persona's automatic roll is skipped; text without an active formula leaves the persona roll active.

<a name="section-write-check"></a>

## How to write a formula

Write formulas inside square brackets. The skill name is optional, and any language works.

| Formula | What happens |
| --- | --- |
| `[trade 1d20+5]` | Rolls a d20 and adds 5. Without a difficulty, the result is not split into success or failure. |
| `[trade 1d20+2 dc=15]` | Rolls against difficulty 15. A total of 15 or higher counts as success. |
| `[Deception 1d20+1 dc=12 adv]` | Rolls two dice and takes the higher result. `adv` also works after `dc`. |
| `[stealth 1d20+3 dc=15 dis]` | Rolls two dice and takes the lower result. |

Both the final total and the difficulty cap at 20. A natural 1 on the die is a critical failure with a value of 1, and a natural 20 is a critical success with a value of 20 (reaching 20 through modifiers does not count as critical). With advantage or disadvantage, critical status is checked on the kept die.

Templates with words instead of numbers, text inside a code block, and already computed result lines do not roll again and stay plain text.

<a name="section-where-it-runs"></a>

## Where formulas run

A formula on a character card runs if its section is placed after chat history in the request (usually Post History). The same entry in System Prompt, Description, or Scenario stays plain text.

In Suggested Replies, the formula is hidden from the button label: when a difficulty is set, a color-coded success chance from red to green appears next to the skill name; without a difficulty, a die icon appears instead. A green + marks advantage, and a red − marks disadvantage. The roll happens the moment you send that reply.

A formula in the character's previous reply runs on your next send (no die badge appears under the bubble, though the model receives the result). A formula in the greeting is consumed on your first turn; simply reading the card or chat history does not trigger rolls.

<a name="section-what-you-see"></a>

## What appears in chat

The **Show Dice Rolls** switch under Interface is on by default. It displays a die badge in the footer of your message for persona rolls and chosen suggested replies; multiple rolls on one message line up side by side and wrap across rows. Turning it off hides the badge on screen while keeping the resolved result in the model request.

*A trade check against difficulty 15. The message shows a d20 roll of 17: success.*

Success is highlighted in green and failure in red, and the color stays when you reopen the chat. The internal result line in your message stays hidden from view while going to the model. Rolls from the character card or the character's reply text do not appear in the footer.

<a name="section-again"></a>

## Regenerating, cancelling, and past turns

Using **Regenerate** rerolls that turn's checks. If you stop generation or hit an error before accepting a reply, the previous dice return. Switching between existing variants displays their saved outcomes without rolling again.

Reading through chat history never recalculates past rolls. A branch created after a turn with a roll keeps that roll's outcome; a branch started earlier does not contain it.

## See also

- [Personas](personas.md)
- [Chat and messages](chat.md)
- [Response variants](variants.md)
