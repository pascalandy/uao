# B16 Remote access, backups, and updates

Status: shipped, at the snapshot ([Launcher](../../../extensions/launcher/README.md), [Projects](../../../extensions/projects/README.md), [Update](../../../extensions/update/README.md)). Source: upstream.

The user reaches a running Ultimate over Tailscale ([Tailscale](../../../extensions/tailscale/README.md)). Remotes in user settings locate other machines' instances without cloud backups (`lib/remote.ts`). Remote reads and one-way messages can select a machine ([Codemode](../../../extensions/codemode/README.md), [Messages](../../../extensions/messages/README.md)).

The viewers and presence extensions are dropped. Shared instances no longer provide per-login navigation or Presence (`3ddf9b8c`). Tailscale access still follows the owner's access list ([Tailscale](../../../extensions/tailscale/README.md)).

A project can back up to the user's backup Worker and restore on another machine ([D028](../decisions/D028-cloud-only-backs-up.md), [Cloud](../../../extensions/cloud/README.md)). The Worker lives in its own repository and is deployed from there ([Cloud](../../../extensions/cloud/README.md)). A satellite refuses every backup, including forced backups, to protect the owner's history (`extensions/cloud/server.ts`).

Update ships on by default and fast-forwards the clone from its active channel ([Update](../../../extensions/update/README.md)). The `stable` channel follows the newest CalVer release tag merged into the default branch. The `nightly` channel follows the default branch. CalVer uses `vYYYY.M.PATCH` tags. The snapshot is release `2026.12.3` (`f63ee10c`), the last standalone app update before `HazAT/ultimate`'s `main` switches to Ultimate for Pi Roam (`79a0e457`, `README.md`). After each fetch, `extensions/update/durable.ts` moves an installed clone from `origin/main` to `origin/durable` once `origin/main` holds another project, and refuses an unrelated `origin/main` (`426cf413`, [Update](../../../extensions/update/README.md)). The extension contract and message reference guides are `migrations/2026.12.2-extension-contracts.md` and `migrations/2026.12.3-message-reference.md` (`f7716f03`, `fc183e90`). `tailscale` runs the CLI with `TAILSCALE_BE_CLI=1` (`20679a94`). Update remains fast-forward only ([Update](../../../extensions/update/README.md)).

The user can choose the update channel in Settings or the update popover. Stable releases use CalVer tags, and nightly uses the branch head ([Update](../../../extensions/update/README.md)). The `pnpm release` script checks and tags a release. The GitHub workflow validates CalVer tags against `durable` and creates a GitHub Release ([Release script](../../../scripts/release.ts), [Release workflow](../../../.github/workflows/release.yml), `649b2448`, `44e12914`). The standalone npm CLI (`ultimate@1`, published with `--tag app`) installs the latest release from `durable` (or the default branch) and refuses a checkout without `bin/ultimate.ts` ([CLI](../../../cli/README.md), `300ebed5`, `0d0ee8d0`, `4e2ff7c6`, `96db5b93`).

The Launcher can start, wake, stop, and restart Ultimate instances on this machine or on a configured remote. Its rail, picker, and New project dialog support existing, new, and cloned projects ([Launcher](../../../extensions/launcher/README.md), `b7f76f6c`, `9b965386`). Remote lifecycle actions require opt-in on the destination ([Launcher](../../../extensions/launcher/README.md)).

The Projects rail lists running instances on this machine and on remote machines. It reads each remote machine's project list, not the cloud register ([Projects](../../../extensions/projects/README.md), `5e8abb3d`). A symlinked project home is listed once by comparing real home paths (`1cc13f40`, `28955758`, `server/project.ts`). When Launcher is enabled, it keeps the Projects rail visible with fewer than two running projects (`extensions/launcher/web.solid.tsx`, `extensions/projects/rail.solid.tsx`).

An owed restart stays visible when core files changed since process start ([B02](B02-self-change-while-running.md), [Update](../../../extensions/update/README.md)). The supervisor dashboard keeps the Tailscale URL above the local URL (`fc77dee5`).

A normal core restart drains active work. A forced restart can skip the drain (`server/drain.ts`). Automatic restart after an update is off by default. When enabled, it waits for a quiet window, then drains current work before the core swap ([Update](../../../extensions/update/README.md), `f2dbf674`, `973c1057`).

The Update panel can read status from other configured machines and request a fast-forward update there. It does not approve a migration on the remote machine ([Update](../../../extensions/update/README.md), `f2dbf674`).

When Update fails, the status answers without the clone (`72bb1a1b`). A macOS machine keeps its name when the network changes (`d9ff45c8`).

The server sends a `Content-Security-Policy` header with `frame-ancestors` for the UI itself, loopback pages, and registered HTTPS hostnames on any port (`d0d086f2`, `server/main.ts`). Tailscale reads the owner's login again while its status lacks it (`b8deef07`). `SECURITY.md` gives a security policy with Tailscale, project trust, and prompt injection in its scope (`c21f2d6d`, `29f3db4e`).

## Where it lives

- [Tailscale](../../../extensions/tailscale/README.md): remote access
- [Cloud](../../../extensions/cloud/README.md): backups
- `scripts/restore.ts`: the restore command
- [Launcher](../../../extensions/launcher/README.md): local and remote instances
- [Projects](../../../extensions/projects/README.md): the project rail and remote project lists
- [Update](../../../extensions/update/README.md): update channels, releases, and peer updates
- `lib/fast-forward.ts`: fetch and fast-forward
- `lib/remote.ts`: local instances and user remotes
- `cli/`: npm bootstrapper
- `scripts/release.ts` and `.github/workflows/release.yml`: release workflow

## Decisions

- [D028](../decisions/D028-cloud-only-backs-up.md) Use the cloud only for backups
- [D031](../decisions/D031-resource-built-ins-off.md) Disable by default the built-ins that need resources

## Evidence

- `a5adb0fc` adds owner-only Tailscale access
- `67caeb65` adds backups and `pnpm restore`
- `a8fba5e3` adds updates
- `8ede22bd` guards updates
- `d3178ff9` opens the backup and update actions to agents
- `68297d00` gives scratch servers separate Tailscale registrations and repairs a lost mapping
- `5c83c82f` keeps Tailscale teardown alive during a systemd stop
- `7849a479` prints the remote URL when Tailscale registers or removes it
- `ec0f235d` restarts after a landing's install when facets still fail
- `6187f056` leaves no `.part` file when a snapshot download fails at once
- `f5e963f1` adds the projects rail
- `3ddf9b8c` removes viewers and presence
- `b7f76f6c` adds the Launcher
- `9b965386` adds the launcher rail, picker, and New project dialog
- `5e8abb3d` reads projects through each remote machine
- `8c301069` switches updates to CalVer
- `649b2448` adds the release script and GitHub Release workflow
- `300ebed5` adds the npm CLI
- `f2dbf674` adds idle restarts and peer updates
- `973c1057` drains active work before restart
- `601de180` releases version 2026.12.1
- `448339b8` releases version 2026.12.2
- `426cf413` follows the app to `origin/durable` and refuses an unrelated `origin/main`
- `0d0ee8d0` updates `cli` 1.0.1 to follow `durable` and refuse non-app checkouts
- `44e12914` checks release tags against `durable`
- `f63ee10c` releases version 2026.12.3
