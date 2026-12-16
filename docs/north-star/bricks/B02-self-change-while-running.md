# B02 Self-change while running

Status: shipped, at the snapshot (`server/supervisor-protocol.ts`, `extensions/self/server.ts`). Source: upstream.

Ultimate edits its own code while the conversation that edits the code continues (`extensions/self/README.md`). A change to the UI or to an extension goes live at once (`server/web.ts`, `server/extensions.ts`). A change to the core goes live through a checked swap (`docs/running.md`). This capability is the premise of the [first prompt](../sources/first-prompt.md): "we built ultimate with ultimate".

Update reports an owed restart when `server/` or `shared/` differs from the build at process start (`fe5907cd`). It tracks stable release tags or the nightly branch (`extensions/update/README.md`). It offers **Upgrade with @ultimate** when an update has a migration guide (`extensions/update/README.md`, `014d87cb`). **Update now** applies an update, and **Restart now** starts the core swap when it is owed (`extensions/update/README.md`, `extensions/update/chip.solid.tsx`). An agent can request a restart with the `restart` tool (`agents/ultimate.md`). A landing into the running clone restarts the host when core files or installed packages change (`docs/running.md`, `b6528b56`).

The user can enable automatic idle restarts in Settings (`extensions/update/README.md`). They start only when no previews or background servers are running, and they drain active work for up to 60 seconds (`extensions/update/README.md`, `extensions/update/server.ts`, `f2dbf674`). A manual restart drains active work for up to 90 seconds (`server/drain.ts`, `extensions/self/README.md`). The status line shows the work and offers **Restart anyway** to skip the wait (`extensions/self/README.md`, `e90d0a48`).

The browser runs a production bundle, not the Vite dev server (`47c08a50`). A change to `web/` or a web facet rebuilds the bundle in a short-lived child process, and open pages switch to it with their view and drafts (`AGENTS.md`, `server/web.ts`). Reloads and restarts wait for the checkout and its packages after a landing (`1441b930`). When a facet fails to load against an old core, Update restarts the host through the checked swap without draining active work (`f20cc792`, `ec0f235d`, `extensions/update/README.md`).

A supervised core ignores SIGINT and SIGTERM and logs a warning, because only the supervisor stops it (`4f2845dc`, `e402524f`, [Running the server](../../../docs/running.md)). Such a signal comes from a stop of the whole service, or from an agent that killed a process by port or name (`4f2845dc`, `e402524f`). Queued extension reloads stop when the server closes (`8030aac9`). On macOS, the supervisor opens the installed Chrome app of the origin, when there is one (`0cb60feb`). A crash within 60 seconds of `ready` counts as a failed boot (`8ca81954`). After three failures in a row, the supervisor shows its diagnostics page and does not restart again until a file changes (`8ca81954`, [Running the server](../../../docs/running.md)). A project registers only after it takes the storage lock (`aac6681b`).

Before storage opens, the swapped-in core backs up the project's state database ([Running](../../running.md), `server/swap-backup.ts`).

## Where it lives

- `bin/ultimate.ts`: the supervisor
- `server/supervisor-protocol.ts`: messages between the supervisor and a generation
- `server/build.ts`: the build identity of each section
- `server/web.ts` and `server/web-build.ts`: the production bundle of the web UI
- `extensions/self/`: the restart tool, its status, and the hot-reload toast
- `extensions/prompt/`: the Reloaded divider
- `docs/running.md`: supervisor diagnostics and recovery after failed boots

## Decisions

- [D001](../decisions/D001-reload-by-layer.md) Reload each layer without ending the conversation
- [D003](../decisions/D003-supervisor-swap.md) Swap core generations through a supervisor

## Evidence

- `9b341af` seeds the layer table
- `e3f76bb` adds the swap and crash recovery
- `083fd2a` reverts a failed swap
- `8233269` adds the build identity
- `56b0e1c` adds the emergency terminal agent. `17d186bf` removes it because it was unused
- `b535e02` names landed features in the Reloaded divider and the hot-reload toast
- `6dd1aa58` verifies core process identity before a stale storage lock is taken
- `91f1fde4` passes the core start time explicitly to the lock check
- `eade452f` lets the supervisor coordinate a systemd shutdown
- `47c08a50` serves the web UI as a production bundle that a child process builds
- `f20cc792` restarts the host when a facet fails to load against an old core
- `1441b930` makes loads wait for the checkout and its packages after a landing
- `973c1057` drains active work before a restart
- `94c6526e` drains work before extension-triggered swaps
- `e90d0a48` shows restart progress and the **Restart anyway** action
- `f2dbf674` adds opt-in automatic idle restarts after updates
- `014d87cb` adds stable and nightly update channels and migration handoff
- `b6528b56` restarts the host after a landing that changes core files or installs packages
- `4f2845dc` keeps the supervised core alive on outside signals
- `0cb60feb` opens the installed Chrome app of the origin on macOS
- `8ca81954` stops a crash loop soon after `ready`
