# Conversation branching

Fork starts a new independent chat from a chosen message without modifying the original conversation.

<a name="section-what-is-branch"></a>

## What is a conversation branch?

A branch creates an independent chat starting from a chosen message while leaving the original conversation in place. Variants compare a single reply, while a branch lets you take the entire story down another path.

For example, before a major turning point, keep the main chat for the first route and Fork a second one for the alternate route. Messages up to that point stay shared in both, while all new turns and world state proceed separately in each branch.

*Chats panel (Conversation Switcher): active branch The North Gate · branch @09:14, original conversation #1, and buttons to continue in a new volume, rename, or delete.*

In a long chat, creating a branch runs as a background job. Wait for it to finish before writing in the new conversation.

<a name="section-create"></a>

## Create a branch

### Conversation branches

1. Open the menu on the target message and choose **Fork from here**.
2. Review the suggested name and scope estimate in the confirmation dialog.
3. Confirm branch creation.

The new branch receives the conversation history up through the selected message, along with the active persona, world time, mechanics state, and attachments. All subsequent turns in it develop independently from the original chat.

#### Track creation progress

For long conversations, branch creation runs in the background: a dialog shows progress and a cancel button. When it finishes, open the new thread from the conversation switcher or check its status in the branch health panel.

If an integrity check fails, creation stops until resolved; avoid working in an incomplete branch without checking its status first.

#### Availability and difference from a new volume

Branching is enabled by default. On mobile, Fork from here opens from the message bottom menu.

> **Branches keep prior messages**
>
> Fork keeps the history up to the split point in the new chat, whereas a new volume starts a clean conversation with the previous arc archived.

<a name="section-state"></a>

## What happens next

The branch starts with the chapter summaries and Dynamic Chat Lorebook entries available at the fork point. It reuses compatible embeddings, and the remaining indexing can continue after the new chat opens. From there, the branch has its own clock, events and memory.

<a name="section-background"></a>

## Long conversations

In large chats, copying moves to a background task. Track the final status in the notification; closing the dialog does not stop the job.

<a name="section-health"></a>

## Checking and repairing

### Branch status

Open Conversation Tree from the conversation switcher and select any node to jump to that chat. The Lineage badge in a chat indicates that the conversation has related branches.

Each node in the tree opens an independent conversation: messages from one branch never cross into another.

#### Check Fork Health

If copying is interrupted and the notification offers **Open branch health**, open it and choose the recovery action shown. For support, copy the error text and code from the notification.

A warning in this panel does not erase an already-completed conversation. Copy the error text from the panel if you need to investigate why it failed.

#### Delete a branch with the tree in mind

Deleting a branch asks for confirmation and respects its position in the tree. A conversation that already has child branches cannot be deleted directly—select a leaf branch with no descendants first, or handle its child chats.

## See also

- [Response variants](variants.md)
- [Conversation Volumes](volumes.md)
- [Diagnostics](diagnostics.md)
