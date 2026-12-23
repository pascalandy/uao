# B11 Notes and messages

Status: shipped, at the snapshot (`extensions/messages/README.md`, `extensions/inbox/README.md`). Source: upstream.

The `message` tool replaces `tell` and `note`. A one-shot automation on `conversations.answered` replaces `notify` (`aac991c2`, `extensions/automations/README.md`). A message steers or queues another agent and has no reply path (`aac991c2`, `extensions/messages/README.md`). A message with `wake: false` is a note. A branch can send `wake: true` to wake its starter (`ece70956`, `extensions/messages/README.md`).

A branch's final answer wakes its starter only when no work remains under way. Otherwise, it arrives as a note ([D041](../decisions/D041-state-based-waking.md), `extensions/messages/README.md`). A message result names the recipient's `#id` and title (`f15b5e2a`). A reopened branch's answer to its question card wakes its starter when no work remains under way (`63a2ed88`, `extensions/messages/README.md`). Direct typed replies remain notes, and pending work prevents a wake-up. A thread's first request shares the source's full prompt prefix (`04208325`).

The `ask` tool asks the user with an answer card in the asker's conversation. Questions are messages, and the Inbox lists open questions until the user answers, dismisses, replaces, or closes them (`4095e3b3`, `extensions/messages/README.md`, `extensions/inbox/README.md`). The `ask` tool remains separate from the agent-to-agent `message` tool (`extensions/messages/README.md`).

A one-shot automation on `conversations.answered` can wake an agent when another conversation finishes. Automations use schedule, event, or context triggers. A fire wakes its subscribers unless the automation defines `prompt`; then it shows a prompt bar above each subscriber composer instead of waking it (`extensions/automations/README.md`).

Threads can ask the user and start branches. A thread's branch reports reach the thread while it is open; after it closes, they reach its source (`extensions/threads/README.md`). A message between projects reaches only the other project's @ultimate and is one-way (`extensions/messages/README.md`).

## Where it lives

- `extensions/messages/`: messages, notes, reports, questions, and answer cards
- `extensions/inbox/`: open questions, to-dos, notices, and failures that wait on the user
- `extensions/automations/`: schedules, events, and context triggers that wake subscribers or show prompt bars
- `extensions/threads/`: thread messages and reports

## Decisions

- [D041](../decisions/D041-state-based-waking.md) Use messages to steer and wake by state
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `aac991c2` replaces the `tell` and `note` tools with `message`, and `notify` with a one-shot automation
- `ece70956` lets a branch wake its starter with `message wake: true`
- `4095e3b3` moves question cards, answers, and dismissal into messages
- `96059add` renames the Board surface to Inbox
