# D049 Use automations to wake or show prompt bars

Decided 2026-12-09, revised 2026-12-18 and 2026-12-22. Source: upstream. Status: active.

An automation fire wakes its subscribers unless it defines `prompt`. A defined `prompt` shows a bar above each subscriber composer and adds no transcript entry. When the user presses a button, the button text is submitted as normal user input (`86eb99b5`, `extensions/automations/README.md`, `extensions/automations/prompt-bar.solid.tsx`). The built-in compaction nudge is now a prompt bar. It watches only `@ultimate`'s current conversation (`86eb99b5`, `6ff4a3d9`, `extensions/automations/README.md`).

**Why.** The commit says automations now have three trigger types. It gives no further reason (`4e4e4ed6`).

**Rejected.** Script triggers, prompt runs, and `idleFor` waits were removed (`migrations/2026.12.0-v2.md`).

**Evidence.** `4e4e4ed6` rebuilds automations. `86eb99b5` adds prompt bars, and `6ff4a3d9` limits the compaction nudge to `@ultimate`. `migrations/2026.12.0-v2.md` lists the removed automation forms. `extensions/automations/README.md` holds the current mechanics.
