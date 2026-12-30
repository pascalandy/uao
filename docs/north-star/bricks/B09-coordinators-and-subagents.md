# B09 Coordinators and subagents

Status: shipped, at the snapshot (`agents/coordinator.md`, `extensions/subagents/README.md`). Source: upstream.

A coordinator owns the problem, plan, decisions, and final verdict. The subagents extension retires renamed or deleted standing agents without a restart (`6712ff31`), warns when a definition falls back to the parent model (`cdfeaba6`), and states the rule when it refuses a config path (`de0bb569`). The coordinator delegates execution and reconnaissance, never judgment (`agents/coordinator.md`). Workers implement, scouts read, and designers build UI (`agents/worker.md`, `agents/scout.md`, `agents/designer.md`). Review is optional. The coordinator verifies the work itself by default and starts one reviewer when risk warrants it (`agents/coordinator.md`, `f8da56a5`).

A coordinator continues unfinished work unless it is blocked or a child, the lander, or a reply will wake it (`agents/coordinator.md`). The watchdog no longer notes idle branches. The sidebar shows what each branch waits on ([B11](B11-notes-and-messages.md), `b5818c41`, `extensions/watchdog/README.md`). The watchdog reports failed runs to the subagent owner or @ultimate (`extensions/watchdog/README.md`). Workers and coordinators run the project's own checks (`agents/worker.md`, `agents/coordinator.md`). When a parent stops a child during its report, the child keeps the status that it settled with (`569ccc43`).

A temporary provider failure gets up to four automatic continuations, over about 50 minutes, before the watchdog reports it (`0d0516d0`, [Subagents](../../../docs/subagents.md)). A run that a restart cut off gets a card and no retry, because its last step may have partly run (`e600a47f`). A coordinator asks the user directly when the user talks to it (`a7719a89`). A note before an input lists the running children, not a prompt section ([D026](../decisions/D026-stable-system-prompt.md), `a2215282`).

Each subagent answer reaches its caller through the messages report path, once per answer. Failed and stopped runs also report. The parent's own `subagent stop` returns its tool result instead (`5c605761`, `extensions/messages/README.md`, `extensions/subagents/README.md`). Stopping a subagent stops only that child's background commands, including across a restart (`c595724b`, `e612682a`, `6fae412f`, `extensions/coding-tools/README.md`). Landing on a new Ultimate conversation runs once, so a phone's sidebar stays open (`9e9411a8`). Recovery sends each new child answer as one report. A stop withdraws only reports captured by that call (`40f9593b`, `a4b6b7fc`, `cca265e7`).

A subagent's start card shows its live work while it runs and a one-line summary when it finishes (`30457738`, `2fa72341`, `extensions/subagents/call.solid.tsx`).

The shipped reviewer reads a fixed commit range and gives concrete findings (`agents/reviewer.md`). This repository extends it with `diff_scan` through a project overlay ([B06](B06-project-specialization.md), `.ultimate/agents/reviewer.md`).

This repository enables ShowMe in its project settings (`.ultimate/settings.json`). When a preview runs, the coordinator sends each visible finding to ShowMe's `tester` before code changes (`agents/coordinator.md`). The tester records clips at the target width and nearby widths, then records a verdict. After a fix, it reruns the route (`extensions/showme/agents/tester.md`, `32bbf40c`).

An overlay can give a coordinator deferred tools, even when its base inherits every tool (`lib/agents.ts`, `extensions/messages/branch.ts`). Shipped agent definitions name model families instead of pinned models (`741ec0da`, `06399140`). The branch tool can set the coordinator's family (`0c176481`). A parent can start a subagent from a label, a family or a model, and instructions, with no definition file (`6b0fb859`). A branch sends decisions to @ultimate before it asks the user ([D044](../decisions/D044-branches-ask-the-user.md)).

Chapter-specific conversations are dropped. Each project now has one database (`e0ff0b7f`, `docs/durability.md`).

## Where it lives

- `agents/coordinator.md`: the coordinator
- `agents/worker.md`, `agents/scout.md`, and `agents/designer.md`: bounded roles
- `agents/reviewer.md`: the optional read-only reviewer
- `.ultimate/agents/reviewer.md`: this repository's reviewer overlay
- `extensions/subagents/`: delegation and live child cards
- `extensions/messages/`: report routing
- `extensions/watchdog/`: failure reports and continuations
- `extensions/showme/agents/tester.md`: visible-finding checks on recorded clips
- `extensions/messages/branch.ts`: the branch tool and the coordinator's model
- `lib/agents.ts`: tool inheritance and deferred tools

## Decisions

- [D012](../decisions/D012-design-visible-results.md) Design each visible result
- [D020](../decisions/D020-size-the-work.md) Size the work to the change
- [D025](../decisions/D025-assess-first.md) Assess a feature before building it
- [D043](../decisions/D043-model-families.md) Run agents and features on model families
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `a300225` adds durable subagents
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
- `fa6830aa` keeps model fallback within confirmed logins
- `6b0fb859` makes subagents on the fly
- `0c176481` adds an optional family to the branch tool
- `b5818c41` removes the idle-branch note of the watchdog
- `f8da56a5` makes review optional and removes the review team
- `5c605761` routes subagent reports through messages
- `30457738` adds live subagent cards
- `2fa72341` adds a one-line summary when a child finishes
- `ddc8739a` adds the project review tool and reviewer overlay
- `32bbf40c` makes the ShowMe tester prove and recheck findings with clips
- `e0ff0b7f` removes chapters
