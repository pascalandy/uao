# D041 Use notes for updates and waking reports for finished work

Decided 2026-10-27, revised 2026-12-01. Source: upstream. Status: active.

One-way messages from a subagent to its parent or a branch to its starter are notes (`136d9c01`). Each subagent run reports once to its caller, including a stopped or failed run (`25a4bec6`). A branch report wakes its starter only when no work remains under way; otherwise it is a note (`b47f302e`). Answers to another conversation's questions return only to that conversation (`91618d16`).

Agent-to-agent messages have no reply path. A child returns its answer as a report. A peer can answer only with its own message. The primary agent uses a message to steer a branch; its final answer reaches no branch (`e8cf5ec3`, [Messages](../../../extensions/messages/README.md)).

**Why.** Work status decides whether a branch's final answer wakes its starter, instead of a model's interpretation of the text (`136d9c01`). The commit that removed the report judge gives no reason (`b47f302e`).

**Rejected.** Model triage of every upward message (`136d9c01`). A rule that only typed input from the user turns a report into a note (`121e739c`, `161901f2`). The report judge added by `161901f2` and removed by `b47f302e`. This rule extends [D021](D021-updates-are-notes.md).

**Evidence.** `136d9c01`, `104a5d4f`, `91618d16`, `25a4bec6`, `e8cf5ec3`, and `b47f302e`. [Messages](../../../extensions/messages/README.md) defines one-way messages and reports.
