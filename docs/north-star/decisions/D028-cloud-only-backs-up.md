# D028 Use the cloud only for backups

Decided 2026-10-21, revised 2026-12-11. Source: upstream. Status: active.

Conversations stay on the machine that runs the project. The `cloud` extension creates encrypted backups on the user's own backup Worker, and `pnpm restore` installs a backup on another machine (`extensions/cloud/README.md`). The launcher can start, wake, stop, and restart Ultimate on this machine or a configured remote (`b7f76f6c`, `extensions/launcher/README.md`). Remote projects are found through each remote machine's project list, not the cloud register (`5e8abb3d`, `docs/settings.md`).

**Why.** The commit gives no reason (`67caeb6`). The post states the aim: "I don't want to lose any conversation". A restore takes "a single command" (section "The Small Things"). The launcher commit gives no further reason for adding remote lifecycle controls (`b7f76f6c`).

**Rejected.** A Cloudflare copy of the conversations that served them while the machine was off (`8b5d5ac`, removed by `c9cc95e`). A writer lease, project moves, and the @sync agent (`d8f80cb`, `9d455ec`, removed by `67caeb6`).

**Evidence.** `c9cc95e`, `67caeb6`, `b7f76f6c`, and `5e8abb3d`. `extensions/cloud/README.md`, `extensions/launcher/README.md`, and `docs/settings.md` hold the mechanics.
