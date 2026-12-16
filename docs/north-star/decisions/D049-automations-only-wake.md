# D049 Use automations only to wake conversations

Decided 2026-12-09. Source: upstream. Status: active.

An automation fires on a schedule, an event, or a context condition. A fire only wakes its subscribers; the conversation runs its own work (`4e4e4ed6`, `extensions/automations/README.md`). The built-in compaction nudge is the one exception: it writes a line into the context of each eligible conversation and starts no run. A conversation is eligible when it has no owner, is not a thread, and offers `compact` (`5576435f`, `extensions/automations/triggers.ts`).

**Why.** The commit says automations now have three triggers that only wake. It gives no further reason (`4e4e4ed6`).

**Rejected.** Script triggers, prompt runs, and `idleFor` waits were removed (`migrations/2026.12.0-v2.md`).

**Evidence.** `4e4e4ed6` rebuilds automations. `migrations/2026.12.0-v2.md` lists the removed automation forms. `extensions/automations/README.md` holds the current mechanics.
