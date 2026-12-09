# B11 Notes and messages

Status: shipped, at the snapshot. Source: upstream.

Conversations exchange information without the user (`extensions/messages/README.md`). A note starts no turn (`extensions/lineage/README.md`). A message to another agent steers or queues work; it has no reply path (`e8cf5ec3`, `extensions/messages/README.md`).

One-way messages from a subagent to its parent or a branch to its starter become notes (`136d9c01`). A branch's final answer wakes its starter only when no work remains under way. Otherwise it is a note ([D041](../decisions/D041-state-based-waking.md), `b47f302e`).

When the user reopens a concluded branch, its answers to the user go as notes, but other inputs still report to the starter (`092e1ae6`, `extensions/messages/README.md`).

One project's @ultimate can tell another project's @ultimate what changed (`extensions/messages/remote.ts`). Remote reads and messages share instance discovery ([B16](B16-remote-backup-update.md), `lib/remote.ts`).

@ultimate's messages to the user can include images (`5962e1f8`). Its next question can answer the user's preceding reply and keep a new answer card (`96cad25f`, `a4110c8a`).

A helper's final answer reaches its caller. The primary agent uses a message to steer a branch; its final answer reaches no branch (`extensions/messages/README.md`). A routed answer folds into the transcript's update stretch (`f2d39af7`).

A stopped branch report with contiguous text also appears as a card in that branch's transcript (`30bc5d2a`, `5aaa6df8`).

Branches can ask the user directly after @ultimate weighs in ([D044](../decisions/D044-branches-ask-the-user.md)). Question pointers keep their summaries and outcomes outside the bounded message log (`ae0d4fc2`, `extensions/messages/send.ts`). When the message log trims to 300 messages, it keeps each open message (`cfccc89c`). A pointer shows an open question that scrolled out of the view of the transcript (`cbac5781`). A fork ignores the question pointers that it inherits (`9ce056f4`).

The sidebar derives each conversation's wait from work in progress, an open user question, or a subscribed timer (`900c96cc`, `lib/waits.web.ts`, `extensions/messages/README.md`). A remote `tell` is one-way. The other project can answer with its own `tell` (`e8cf5ec3`, `extensions/messages/README.md`). `tell` is a script-only tool, `tools.tell` (`3603c530`). It posts from a durable effect task. A crash no longer leaves a message `sent` with no post (`4dfe1142`), and Stop cancels a `tell` that has not finished (`424101e3`).

Any conversation except a subagent can ask the user in its own conversation ([D044](../decisions/D044-branches-ask-the-user.md), `3aed7ab8`, `8794f933`). A branch's question pointer and the user's answer go to the standing agent that started the branch, or to @ultimate (`52054fd9`). A served request follows one durable owner, so a lost owner settles it without a replay (`a28ff5c0`, `5fcda633`).

## Where it lives

- `extensions/messages/`: messages, replies, and steering
- `extensions/lineage/`: notes, notify, and overlap notes
- `lib/remote.ts`: the address of another project

## Decisions

- [D041](../decisions/D041-state-based-waking.md) Use notes for updates and waking reports for finished work
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `99c76b2` adds notes
- `304e47e` separates notes from requests
- `aa15369` limits subagents to their parent
- `3b95632` adds messages between projects
- `28d657a` renames Board to messages
- `b956232` makes a message answer the recipient's earlier request when the sender owes that answer
- `2941024` separates the branch tool, admission, delivery, triage, routing, and remote messages into modules
- `104a5d4f` counts pending reports, landings, and notifies as work under way
- `b9bb9113` finds waking tasks by status without a recent-task limit
- `91618d16` routes an answer only to the conversation that asked its question
- `71582661` sends a branch's result to the agent whose request it worked on
- `01d0a9ed` lets a conversation send a message after its workspace is gone
- `cfccc89c` keeps open messages when the message log trims
- `b015f0fa` sends @ultimate's final answer to each branch that its run read
- `900c96cc` derives what each conversation waits on
- `4dfe1142` posts `tell` from a durable effect task
