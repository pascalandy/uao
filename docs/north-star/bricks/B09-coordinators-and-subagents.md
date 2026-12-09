# B09 Coordinators and subagents

Status: shipped, at the snapshot. Source: upstream.

A coordinator runs each branch. It assesses the request, plans, decides, and verifies. The coordinator delegates bounded work to subagents. Workers implement, scouts read, designers build UI from screenshots, and a reviewer leads a team of specialist reviewers. The post calls the coordinators "the real heroes of Ultimate".

A coordinator continues unfinished work unless it is blocked or a child, the lander, or a reply will wake it (`agents/coordinator.md`). The watchdog no longer notes idle branches. Instead, the sidebar shows what each branch waits on ([B11](B11-notes-and-messages.md), `b5818c41`, `extensions/watchdog/README.md`). The watchdog reports a failure that a tally owns to @ultimate (`df9719c9`). Workers and coordinators run the project's own checks (`8efec082`). When a parent stops a child during its report, the child keeps the status that it settled with (`569ccc43`).

A temporary provider failure gets up to four automatic continuations, over about 50 minutes, before the watchdog reports it (`0d0516d0`, [Subagents](../../../docs/subagents.md)). A run that a restart cut off gets a card and no retry, because its last step may have partly run (`e600a47f`). A coordinator asks the user directly when the user talks to it (`a7719a89`). A note before an input lists the running children, not a prompt section ([D026](../decisions/D026-stable-system-prompt.md), `a2215282`).

Each subagent run delivers one report to its caller, including a failed or stopped run. The parent's own `subagent stop` returns its tool result instead (`25a4bec6`, `extensions/subagents/README.md`).

Recovery sends each new child answer as one report. A stop withdraws only reports captured by that call (`40f9593b`, `a4b6b7fc`, `cca265e7`).

ACP runs appear under their caller as in-flight work (`9a58e0d8`, `extensions/acp/README.md`).

In this repository, the reviewer delegates a read-only review to Antigravity on its default model, then relays the verdict verbatim (`ba72adfa`, `0116377c`, `.ultimate/agents/reviewer.md`).

An overlay can give a coordinator deferred tools, even when its base inherits every tool (`lib/agents.ts`, `extensions/messages/branch.ts`).

Shipped agent definitions name model families instead of pinned models (`741ec0da`, `06399140`). The branch tool can set the coordinator's family (`0c176481`). A parent can start a subagent from a label, a family or a model, and instructions, with no definition file (`6b0fb859`). A branch sends decisions to @ultimate before it asks the user ([D044](../decisions/D044-branches-ask-the-user.md)).

In a new chapter, a standing agent can continue its prior conversation with a recap (`08394017`, `extensions/subagents/README.md`).

## Where it lives

- `agents/coordinator.md`: the coordinator
- `agents/worker.md`, `agents/scout.md`, and `agents/designer.md`: bounded roles
- `agents/reviewer.md` and `.ultimate/agents/`: the reviewer definition and this repository's reviewer overlay
- `extensions/subagents/`: delegation
- `extensions/messages/branch.ts`: the branch tool and the coordinator's model
- `lib/agents.ts`: tool inheritance and deferred tools
- `extensions/watchdog/`: failure reports and continuations
- `.ultimate/agents/reviewer.md`: the review instructions for this repository

## Decisions

- [D012](../decisions/D012-design-visible-results.md) Design each visible result
- [D020](../decisions/D020-size-the-work.md) Size the work to the change
- [D025](../decisions/D025-assess-first.md) Assess a feature before building it
- [D043](../decisions/D043-model-families.md) Run agents and features on model families
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `a300225` adds durable subagents
- `79cef07` routes review through one lead
- `7d29e8f` records divergence
- `25d180d` sizes the work to the change
- `f0d80a3` adds the assessment
- `fb51fea` reports failed runs
- `8ff34aa` applies the coordinator definition's model and clamps its thinking level
- `397c368` lets definitions disable automatic summaries
- `1c8a97e` tells agents to reuse passed tests on an unchanged tree
- `a7495cb` shortens the idle threshold and tells coordinators to continue unfinished work
- `d3178ff` passes deferred tools from overlays to coordinator branches
- `9291eab5` requires tests for core behavior and actual bugs, with other edge cases proved once
- `3b711c55` requires the source of each decision and conclusion of terminal branches
- `fa6830aa` keeps model fallback within confirmed logins ([D038](../decisions/D038-models-follow-logins.md))
- `6b0fb859` makes subagents on the fly
- `0c176481` adds an optional family to the branch tool
- `b5818c41` removes the idle-branch note of the watchdog
- `ba72adfa` delegates this repository's review to Antigravity, and `0116377c` relays its verdict verbatim
