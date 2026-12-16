# B07 Conversation tree and project memory

Status: shipped, at the snapshot (`extensions/lineage/README.md`, `extensions/threads/README.md`). Source: upstream.

@ultimate is the project's ongoing conversation and owns the project memory (`extensions/lineage/README.md`). The sidebar shows its branches as a tree (`extensions/sidebar/README.md`). A branch forks its source at the `branch` call, but a reset starts its model context at the handoff prompt. It can read earlier source history when it needs it (`2f391dcc`, `extensions/lineage/server.ts`). The Handoff card shows the branch's first prompt and what its first model request received ([Handoff card](../../../extensions/messages/README.md#handoff-card)).

Project memory stays on conversation 1. @ultimate reads and writes it with `memory` and `remember`; branches can read it on demand (`extensions/lineage/README.md`). Settings → Memory shows the entries and lets the user forget one (`extensions/lineage/README.md`). Recall adds relevant memories to @ultimate only when `classify` provides its search point (`extensions/recall/README.md`).

A thread is a full-history fork that lets a conversation follow one question or idea without interrupting its source (`f9e335ee`, `extensions/threads/README.md`). Branches start from a handoff; threads keep the source's full history (`extensions/lineage/README.md`, `extensions/threads/README.md`).

A hover on a branch row in the sidebar shows the branch's summary history (`870a0217`, `extensions/sidebar/README.md`). Each conversation keeps one goal ledger: what done means, the work toward it, and the decisions on the way. While a goal is open, a hidden goal note goes before the input of a run, so the system prompt stays unchanged. A branch starts without its parent's goal (`c6b885b5`, `extensions/goal/README.md`).

## Where it lives

- `extensions/lineage/`: branches, compaction, and project memory
- `extensions/messages/`: the branch tool and Handoff card
- `extensions/threads/`: full-history threads
- `extensions/sidebar/`: the branch tree
- `extensions/recall/`: optional memory recall
- `extensions/goal/`: the goal ledger of each conversation

## Decisions

- [D013](../decisions/D013-branch-is-not-subagent.md) Keep branches apart from subagents
- [D050](../decisions/D050-ultimate-is-project-context.md) Make @ultimate the project's context
- [D051](../decisions/D051-branches-start-from-handoff.md) Start coordinator branches from a handoff

## Evidence

- `99c76b2` adds branches and notes
- `00cdf3a` makes roots tallies, and `4c1b652` adds project memory
- `870a0217` adds the summary history of a branch
- `cd77dc1e` makes memory come only from judgment
- `89780b1b` removes roots, tally, abstracts, the branch-start brief, catch-up, and rewind
- `04d60384` keeps the project memory on conversation 1, so @ultimate manages it there
- `2f391dcc` starts a branch's model context at its handoff prompt
- `f9e335ee` replaces side chat with full-history threads
- `c6b885b5` replaces the plan and the goal with one goal ledger
