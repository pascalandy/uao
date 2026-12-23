# B01 Durable conversations

Status: shipped, at the snapshot (`server/harness.ts`). Source: upstream.

Every conversation, tool call, subagent, and document reaches SQLite before the UI shows it (`docs/durability.md`). Committed conversation state survives a restart or a crash (`docs/durability.md`). A run resumes from its last checkpoint (`docs/durability.md`). Every queued steer is delivered to the next turn (`316cc3e2`). An interrupted tool runs again only when it is marked replay-safe ([Durability](../../../docs/durability.md)). An effect outside the transaction is not rolled back ([Durability](../../../docs/durability.md), `extensions/codemode/README.md`). All other bricks depend on this brick ([bricks](README.md)). The agent can change its own code because its state is stored outside the process (`server/harness.ts`).

Pi is now 1.11.0 (`c065874c`). Each project has one state database, `<home>/state.sqlite`, and one trace database, `<home>/trace.sqlite` (`docs/durability.md`, `e0ff0b7f`). Chapters are removed (`e0ff0b7f`). `f608df1f` retires the one-off pre-v2 startup migration. It refuses pre-v2 homes and directs users to upgrade through `v2026.12.2` (`f608df1f`, `migrations/2026.12.0-v2.md`).

A top-level conversation can request self-compaction when its definition names the deferred tool `compact` (`extensions/lineage/server.ts`). `extensions/lineage/server.ts` holds the two wake-up paths: one for @ultimate and one for other top-level conversations. Subagents use automatic compaction, which continues their run without a separate wake-up (`4a6aab5`).

An effect outside the store, such as a post to another Ultimate or a push notification, is a durable effect task (`lib/effect.ts`). The commit that decides the effect also creates the task (`lib/effect.ts`). The task runs at least once, so the effect must accept a second run with the same key (`4dfe1142`, `47cfa17c`, [Durability](../../../docs/durability.md)). The lint rule `ultimate/no-unowned-work` refuses server work that a crash would lose (`24717b86`). An exception must give its reason in code with `rebuiltOnOpen` or `inProcess` (`24717b86`, `lib/errors.shared.ts`). A replay-safe tool also gives its reason in code (`e427cb99`, `lib/replay.ts`).

When a server closes, the cleanups that the extensions put on their `onOpen` stacks run first (`8cbec42f`). Then the Harness closes before the extensions go, so work that runs at shutdown stays pending and continues at the next open (`4f2845dc`, `90d062f3`).

A submission enters its target conversation in the commit that decides it. Thus, six tasks that only submitted after a commit are gone (`96414844`). A codemode script that a restart interrupts runs again from its recorded results ([D005](../decisions/D005-codemode-sandbox.md)).

## Where it lives

- `server/harness.ts`: opens Pi Durable on the project's state database
- `lib/project-paths.ts`: finds the home of each project
- `server/project.ts`: the manifests of the projects on this machine
- `extensions/lineage/server.ts`: self-compaction and wake-up tasks
- `patches/`: version-pinned patches to Pi packages
- `lib/effect.ts`: durable effect tasks
- `lib/errors.shared.ts` and `lib/replay.ts`: the named exceptions for unowned work and replay-safe tools

## Decisions

- [D002](../decisions/D002-pi-durable-sqlite.md) Build on Pi Durable over SQLite

## Evidence

- `692ca8f` opens the SQLite harness and tests a resume after SIGKILL
- `e3f76bb` keeps the ownership of storage through a swap and a crash
- `d3178ff` extends self-compaction beyond @ultimate
- `4a6aab5` commits self-compaction with its wake-up for top-level conversations other than @ultimate and refuses subagents
- `669df90a` and `0baa03e4` move Ultimate to Pi 1.5.0 and port the local Pi Durable patches
- `3d922572` chooses the compaction profile from the model's context window, not from the model name
- `3f11fcc2` moves Ultimate to Pi 1.5.2, `2f6ef78f` to Pi 1.6.0, and `9ffe8565` to Pi 1.7.0
- `c8f8b5c5` moves Ultimate to Pi 1.8.0 and reads chapter data across the v3 schema
- `e0ff0b7f` removes chapters and gives each project one state database
- `82dd1dfb` adds the automatic v2 startup migration and its backup
- `4dfe1142` adds durable effect tasks, and `24717b86` adds the lint rule `ultimate/no-unowned-work`
- `4f2845dc` and `90d062f3` close the Harness before the extensions at shutdown
- `96414844` admits a submission in the commit that decides it
