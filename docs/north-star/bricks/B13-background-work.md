# B13 Background work

Status: shipped, at the snapshot ([Automations](../../../extensions/automations/README.md), [Keep warm](../../../extensions/keep-warm/README.md)). Source: upstream.

Work continues when no agent turn runs ([Automations](../../../extensions/automations/README.md)). Each automation has one trigger: a schedule, a domain event, or a context condition ([Automations](../../../extensions/automations/README.md)). A fire wakes its subscribers unless the automation defines `prompt`. When it defines `prompt`, the fire shows a prompt bar above each subscriber composer instead of waking it. The subscriber decides what to do in its own run ([Automations](../../../extensions/automations/README.md), `4e4e4ed6`).

The rebuild removed script triggers, prompt runs, and idle waits (`4e4e4ed6`). Automation grants and the `act` operation are removed (`ef738270`, [Automations](../../../extensions/automations/README.md)).

Event filters can name a standing agent. The name resolves to that agent's current conversation when the event arrives ([Automations](../../../extensions/automations/README.md)). The `conversations.answered` event can wake an agent after another conversation gives its final answer ([Automations](../../../extensions/automations/README.md)).

Automations are in the core tier, so settings cannot turn them off ([Core tier](../../../docs/extensions/core-tier.md), [Automations](../../../extensions/automations/README.md)).

Built-in automations include `Cleanup`, which wakes @ultimate every 14 days to offer archiving old conversations ([Automations](../../../extensions/automations/README.md), `agents/ultimate.md`). `Night watch` wakes @ultimate every 30 minutes and starts paused ([Automations](../../../extensions/automations/README.md)). A `compaction-nudge` shows a prompt bar above @ultimate's composer when context crosses 40 percent. It watches only @ultimate and starts no run (`86eb99b5`, `6ff4a3d9`, [Automations](../../../extensions/automations/README.md)). A new compaction-nudge percent applies from the next measurement (`155b730e`). A context condition re-arms as soon as context drops below its threshold, and changing its target or threshold re-arms and checks it at once while enabled (`d95c19e2`, `2e8723fc`, `55846085`, `extensions/automations/triggers.ts`, [Automations](../../../extensions/automations/README.md)).

The `goal` extension keeps a reminder automation while a hands-off goal runs ([Goal](../../../extensions/goal/README.md), [Automations](../../../extensions/automations/README.md)).

Custom prompt automations survive restarts (`0c5c518c`). Unreadable schedules name every accepted form (`5aff618c`). Keep warm renews after terminating tools and prices one-hour writes at 2x (`e5d3223b`). Process-group run markers persist for crash recovery (`7596bdb1`). Keep warm renews @ultimate's prompt cache while the user is away on Claude Code or Anthropic with long cache retention ([Keep warm](../../../extensions/keep-warm/README.md), `0dc0655c`). It is on by default. Each ping uses no transcript entry and appears in Activity ([Keep warm](../../../extensions/keep-warm/README.md), [Activity](../../../extensions/activity/README.md)).

## Where it lives

- [Automations](../../../extensions/automations/README.md): triggers, actions, ledger, and UI
- [Goal](../../../extensions/goal/README.md): goal reminders
- [Keep warm](../../../extensions/keep-warm/README.md): cache pings
- `agents/ultimate.md`: Cleanup and Night watch instructions
- `lib/process-group.ts`: process groups

## Decisions

- [D049](../decisions/D049-automations-only-wake.md) Use automations to wake or show prompt bars

## Evidence

- `3ad26d37` adds automations
- `656db80c` adds subscriptions
- `8cc313c8` adds project subscriptions
- `9b55a581` supervises process groups
- `e0997819` folds subscriptions into automations and replaces the subscription agent with the watcher
- `9dd221c1` gives schedules and scripts one UI
- `a7f32b5a` adds event and context triggers
- `d6c96285` adds user grants for named actions
- `ab10dee0` exposes triggers and grants in the UI
- `6c1c6bcf` resolves standing-agent names in event filters
- `096ac794` requires every fire to reach someone and escalates scripts that remain stuck
- `6d96d892` keys nested tool receipts by call so each codemode call acts
- `903ce43e` keeps every subscriber delivery failure
- `db1d8d12` gives a later chapter its own script folders in `<project>@<chapter>/<id>`
- `bf6830af` and `42ab5da0` signal a process group only for an integer pid above 1, because `kill(-1)` reaches every process of the user (`lib/process-group.ts`)
- `4601a36c` moves automations into the core tier
- `bc938b06` stops counting skipped fires toward the hourly cap
- `4e4e4ed6` rebuilds automations with three trigger types
- `5576435f` adds the compaction nudge
- `4c2810b2` keeps the built-in Cleanup record by key
- `0dc0655c` adds Keep warm
- `86eb99b5` and `6ff4a3d9` put the compaction nudge in a prompt bar above @ultimate's composer
- `0c5c518c` preserves custom prompt automations across restarts
- `5aff618c` names every accepted schedule form in errors
- `e5d3223b` renews Keep warm after terminating tools and prices one-hour writes at 2x
- `7596bdb1` persists process-group run markers for crash recovery
- `d95c19e2` and `2e8723fc` re-arm context conditions on compaction, threshold change, and as soon as context drops below the threshold
- `ef738270` removes automation grants ([D039](../decisions/D039-remove-automation-grants.md), replaced by D049)
