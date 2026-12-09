# B16 Remote access, backups, and updates

Status: shipped, at the snapshot. Source: upstream.

The user reaches a running Ultimate over Tailscale (`extensions/tailscale/README.md`). Remotes in user settings locate other machines' instances without cloud backups (`2a6d9e51`). Remote reads and `tell` can select a machine (`197a3e3f`, `extensions/codemode/README.md`).

With `viewers` on, each allowed Tailscale login gets its own navigation in a shared instance (`585db442`, `extensions/viewers/README.md`).

A project can back up to the user's backup Worker and restore on another machine ([D028](../decisions/D028-cloud-only-backs-up.md)). The Worker lives in its own repository and is deployed from there (`extensions/cloud/README.md`, `65b15d79`). A satellite refuses every backup, including forced backups, to protect the owner's history (`2bfc6b22`).

Update ships on by default and follows the clone's origin (`7f011b47`). Its direct update remains fast-forward only (`extensions/update/README.md`). When clone and project are the same repository, the user can ask @ultimate to merge a diverged origin through a coordinator branch (`7f011b47`, `extensions/update/README.md`).

Agents can start backups and clone updates through actions (`extensions/cloud/server.ts`, `extensions/update/server.ts`). The cloud join action remains user-only (`extensions/cloud/server.ts`).

An owed restart stays visible when core files changed since process start ([B02](B02-self-change-while-running.md), `fe5907cd`). The supervisor dashboard keeps the Tailscale URL above the local URL (`fc77dee5`).

The projects rail at the left edge of the window lists each Ultimate that runs on this machine, so the user can switch projects with one click (`f5e963f1`, `extensions/projects/README.md`). The rail shows only while two or more projects run. Each project has its own color (`55da7426`, `extensions/projects/README.md`). On a page opened over the tailnet, the rail links use the Tailscale port (`5015bf60`). When Update fails, the status answers without the clone (`72bb1a1b`). A macOS machine keeps its name when the network changes (`d9ff45c8`).

The server sends a `Content-Security-Policy` header with `frame-ancestors` for the UI itself, loopback pages, and registered HTTPS hostnames on any port (`d0d086f2`, `server/main.ts`). Tailscale reads the owner's login again while its status lacks it (`b8deef07`). `SECURITY.md` gives a security policy, with Tailscale, project trust, and prompt injection in its scope (`c21f2d6d`, `29f3db4e`).

## Where it lives

- `extensions/tailscale/`: remote access
- `extensions/cloud/`: backups
- `scripts/restore.ts`: the restore command
- `extensions/update/`: updates
- `lib/fast-forward.ts`: fetch and fast-forward
- `lib/remote.ts`: local instances, user remotes, then the optional cloud register
- `extensions/projects/`: the projects rail

## Decisions

- [D028](../decisions/D028-cloud-only-backs-up.md) Use the cloud only for backups
- [D031](../decisions/D031-resource-built-ins-off.md) Disable by default the built-ins that need resources

## Evidence

- `a5adb0f` adds owner-only Tailscale access
- `67caeb6` adds backups and `pnpm restore`
- `a8fba5e` adds updates
- `8ede22b` guards updates
- `d3178ff` opens the backup and update actions to agents
- `68297d00` gives scratch servers separate Tailscale registrations and repairs a lost mapping
- `5c83c82f` keeps Tailscale teardown alive during a systemd stop
- `7849a479` prints the remote URL when Tailscale registers or removes it
- `ec0f235d` restarts after a landing's install when facets still fail
- `6187f056` leaves no `.part` file when a snapshot download fails at once
- `f5e963f1` adds the projects rail
