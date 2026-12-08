# Inventory

The built-in inventory tracks item names and quantities for the selected conversation, updates from story events, and lets you remove unwanted entries.

<a name="section-mechanics-inventory-purpose"></a>

## What the inventory stores

Each entry in Inventory consists of an item name and a number, which can be fractional if needed. For example, "copper coins" and "healing potion" create two separate lines. Built-in items do not have descriptions, weight, value, categories, or icons.

The counter in the header counts distinct item names: three potions and twelve coins appear as two entries. In Persona Switcher, the number next to the name appears when it is greater than 1 (rounded to three decimal places). If the quantity is 1 or less, the line confirms you have the item without a numeric suffix.

<a name="section-mechanics-inventory-open"></a>

## Where to view the inventory

1. Open the conversation you want and click Persona Switcher in the chat header.
2. Find the Inventory section to view all saved items for that conversation.
3. To inspect the inventory alongside other mechanics and exact balances, open Chat Settings → Systems → Mechanics Console.

If the list is empty, no items currently have a positive balance. When an expected item is missing, reopen Persona Switcher and compare recent System update cards with Mechanics Console.

> **Select a conversation**
>
> Inventory does not load without an open conversation. Open the chat first, then check the Inventory section.

<a name="section-mechanics-inventory-updates"></a>

## When quantities change

Dialogue mentioning a found chest or a promised reward does not add items. A balance changes only when a reply includes a recognized XML command for gaining or spending items.

| Event | Balance |
| --- | --- |
| Had 2 coins, gained 1 more | 3 |
| Spent 1 coin | 2 |
| Spent the last one | Line is removed from the list |

Each applied change adds a System update card below the message showing the Inventory section and the delta, such as +1 or −1. If spending exceeds the current balance, the balance drops to zero and the item is removed. Trying to spend an item not in the list is rejected without changing state or adding an event card.

<a name="section-mechanics-inventory-xml"></a>

## Item commands in XML runtime

To track items, the model uses the `<item>` tag with an exact item key, such as `gold`:

| Command in reply | Effect |
| --- | --- |
| `<item name="gold" add="3" />` | Adds 3 to the current coin count. |
| `<item name="gold" remove="1" />` | Deducts 1 coin. |

Use the same key name for a given item so new events update the same line. Additions and deductions apply relative to the current balance: adding `add="3"` to 2 coins gives 5. The Inventory panel has no fields for entering commands or editing numbers manually; the model emits commands based on your instructions.

You can check built-in command syntax in Gallery → Custom Mechanics → System → Inventory. Add rules for when the model should grant or spend items in your prompt; see [Where to write command formatting rules](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

<a name="section-mechanics-inventory-actions"></a>

## How to remove an item manually

1. Open Persona Switcher and find the entry in the Inventory section.
2. Click Remove next to the name.
3. Confirm that the line disappears and a success notification appears.

Removal in Persona Switcher takes effect immediately with no confirmation dialog, and affects only the selected item in the current chat. If the character gains the same item again later in the story, the entry is created again.

If removal fails, the entry stays in the list; refresh the panel or check the state in Mechanics Console.

> **Empty list on load failure**
>
> If the state snapshot fails to load, Persona Switcher may still display "No tracked items yet". When a general mechanics error appears nearby or expected items are missing, refresh the panel and compare Mechanics Console with recent System update cards.

<a name="section-mechanics-inventory-scope"></a>

## Conversations, personas, and reply variants

Inventory is tied to the conversation. Switching personas within the same chat does not reset the item list.

Different reply variants and branches calculate state independently. When you swipe to another variant or delete messages from the end of a chat, items are recalculated from the active history branch. When you fork a branch, the new chat inherits the inventory from the visible history up to the branch point, then updates separately.

<a name="section-mechanics-inventory-prompt"></a>

## Inventory in the model prompt

The model sees the current item list through the `{inventory_now_block}` anchor inside Mechanics state template (inserted via `{mechanics_state}`). If you remove this anchor from the template, items remain visible in the UI, but the model stops receiving them in the prompt.

<a name="section-mechanics-inventory-settings"></a>

## Built-in Inventory vs. custom Collection

| Built-in Inventory | Custom Collection |
| --- | --- |
| One shared item list for the conversation. | A separate definition with its own key and state. |
| Stores only a name and a number. | Entries also store a name and, when Allow quantities is enabled, a quantity. |
| Supports removal in Persona Switcher; adding or editing numbers manually is not available. | Configured in the Custom Mechanics library; reset or cleared by key in Mechanics Console. |
| Has no custom fields or settings toggle. | Supports Allow quantities and Maximum entry name length, plus shared Name, Tag key, and Type fields. |

The built-in Inventory works well for personal gear in a normal chat. If you need separate lists (such as party gear, clues, or shop stock), create a Collection; see [configuring a Collection](custom-mechanics-types.md#section-extra-custom-mechanics-collection-custom-mechanics-collection-fields) and [creating Custom Mechanics](mechanics-custom-authoring.md).

System limits such as the technical entry cap are enforced by the app and do not simulate carry weight or bag capacity. Describe rules for granting and spending items in your prompt; see [command instructions](mechanics-controls.md#section-extra-mechanics-presets-mechanics-presets-select).

## See also

- [Creating Custom Mechanics](mechanics-custom-authoring.md)
- [Custom Mechanics Types](custom-mechanics-types.md)
- [Enabling Mechanics](mechanics-controls.md)
- [Mechanics Console](mechanics-state-console.md)
