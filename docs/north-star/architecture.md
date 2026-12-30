# Architecture

This file says how Ultimate is built: its processes, its layers, where its state lives, and how a change goes live. The mechanics stay in `AGENTS.md` and `docs/`, and this file links to them.

## Processes

```mermaid
flowchart LR
  accTitle: Processes of Ultimate
  accDescr: A browser talks to one project supervisor and generation. Each project has one conversation database (e0ff0b7f, server/harness.ts). The launcher can start other project supervisors. A core swap prepares the next generation first.

  browser["Browser<br/>Solid web core and facets"]
  cli["npm CLI<br/>cli/"]
  sup["Supervisor<br/>bin/ultimate.ts"]
  gen["Generation<br/>server/main.ts, web bundle, facets, Pi Durable"]
  next["Next generation<br/>prepared on restart"]
  home[("Project home<br/>state.sqlite and trace.sqlite")]
  launcher["Launcher extension"]
  otherSup["Other project supervisor"]
  otherGen["Other project generation"]
  otherHome[("Other project home")]

  browser -- "HTTP and SSE" --> sup
  cli -. "bootstraps" .-> sup
  sup -- "forwards" --> gen
  gen --> home
  gen -. "loads" .-> launcher
  launcher -- "starts or manages" --> otherSup
  otherSup --> otherGen
  otherGen --> otherHome
  sup -. "swap" .-> next
```

- The supervisor, `bin/ultimate.ts`, is a long-lived process. It holds the public port and `ultimate.lock`. It forwards requests to one generation and restarts it after a crash (`docs/running.md`)
- A generation, `server/main.ts`, is one core process. It serves the web UI as a production bundle, loads the extensions, and opens the Pi Durable harness (`docs/running.md`). A short-lived child builds the bundle (`server/web-build.ts`)
- Each browser tab uses one `/api/events` connection for all subscriptions. The SDK manages this stream and sends actions to `server/api.ts` (`web/src/sdk/store.ts`)
- A preview runs `server/main.ts` on its own port and uses its own home. It has no supervisor, so it cannot restart (`docs/running.md`)
- The npm CLI is a separate bootstrapper. It installs a release clone and then starts `bin/ultimate.ts` (`cli/README.md`)
- Launcher is an extension in a generation. It starts, wakes, stops, and restarts local or configured remote project instances (`extensions/launcher/README.md`)
- Lander checks and previews run as child process groups (`lib/process-group.ts`, `extensions/workspaces/README.md`, `extensions/instance/README.md`)
- Automations wake their subscribers or show a prompt bar above the composer. Schedules, domain events, and context thresholds are their three trigger types (`extensions/automations/README.md`)
- When the host delegates a cgroup, each work group gets its own cgroup under `work/`. `work.memoryMax` caps all of `work/`, so the kernel can stop that work without stopping the core (`docs/settings.md`)
- Before a core swap, the host normally drains active work for up to 90 seconds. A recovery restart after a facet load error can skip the drain (`docs/running.md`, `extensions/update/README.md`)
- The supervisor stops restarting a core that crashed three times in a row, each within 60 seconds of ready (`8ca81954`)
- MCP servers use child processes for stdio or remote HTTP connections (`extensions/mcp/server.ts`)
- The supervisor shows the Tailscale URL above the local URL when Tailscale serves the host (`bin/ultimate.ts`)
- A small helper process starts the host's child processes, so a launch does not copy the host's memory map (`lib/spawn.ts`)

## Layers

The layers go from the foundation up. A layer depends only on the layers below it. `pnpm check` enforces the boundaries between extensions (`AGENTS.md`)

1. **Pi and Pi Durable.** Durable conversations, tasks, hooks, and providers. The packages are pinned, and `patches/` holds local patches (`docs/pi-upstream.md`)
2. **Core.** `server/` holds the harness, storage, HTTP API, and web bundle. Discovery and project setup live in `lib/` (`lib/discovery.ts`, `lib/project-setup.ts`). `shared/protocol.ts` holds the contracts between server and browser
3. **Web core.** `web/` holds the surface host, primitives, SDK, UI kit, transcript, composer, and palette. All of it is Solid ([D046](decisions/D046-solid-interface.md))
4. **Core tier.** These extensions are always on. Settings and the Inbox are in this tier. Each core-tier extension depends only on the core tier (`docs/extensions/core-tier.md`)
5. **Optional built-ins.** Other built-ins provide features such as compact transcript, branch diffs, threads, goals, and project launching (`extensions/compact-transcript/README.md`, `extensions/diff/README.md`, `extensions/threads/README.md`, `extensions/goal/README.md`, `extensions/launcher/README.md`)
6. **Personal and project extensions.** Folders in `~/.ultimate/extensions/` and in `<project>/.ultimate/extensions/` for a trusted project. A later folder with the same name replaces an earlier one (`docs/settings.md`)

The CLI package lives beside these layers. `cli/` is the standalone npm bootstrapper, outside `pnpm-workspace.yaml`. The project publishes it manually when that package changes (`AGENTS.md`, `cli/README.md`)

Three folders also support the layers. `lib/` holds shared helpers and imports no extension (`AGENTS.md`). `agents/` and enabled extensions' `agents/` folders hold agent definitions (`lib/agents.ts`). `skills/` holds skills that the prompt lists and the agent reads on demand (`extensions/prompt/server.ts`, `server/skills.ts`)

## Where state lives

- **The project home**, under `~/.ultimate/projects/` unless `ULTIMATE_HOME` sets it (`docs/running.md`):
  - `state.sqlite`: the one conversation database for this project. It stores conversations, tasks, and documents (`e0ff0b7f`, `docs/durability.md`, `server/harness.ts`)
  - `trace.sqlite`: the call trace (`server/trace.ts`)
  - `ultimate.lock`, `storage.lock`, and `supervisor.log`: the supervisor and storage owner (`bin/ultimate.ts`)
  - `project.json` and `conversations.json`: the manifest that other projects read (`docs/durability.md`)
  - `lander/` and `worktrees/`: integration and conversation checkouts, unless project settings choose another path (`extensions/workspaces/README.md`)
  - `web/`: built web bundles; `attachments/`: uploaded files that expire after 30 days (`server/web.ts`, `extensions/attachments/README.md`)
- **The user layer**, `~/.ultimate/`: `settings.json`, `trust.json`, `secrets.json`, `AGENTS.md`, `skills/`, `agents/`, and `extensions/` (`docs/settings.md`, `extensions/secrets/README.md`). Model families live in `model-families.json` (`lib/families-settings.ts`)
- **Pi**, `~/.pi/agent/`: logins, models, and settings that Ultimate shares with Pi. Each machine logs in separately (`docs/running.md`)
- **The project setup**, `.ultimate/` in the repository: committed settings, extensions, agents, and skills (`docs/settings.md`)
- **The UI**: `ultimate.ui` stores durable UI state. `ultimate.ui-writers` keeps the newest write of each tab, so a late request cannot roll back a key. Drafts, images, and scroll positions stay in browser storage (`docs/durability.md`)

## How a change goes live

[The layer table](../../AGENTS.md#layers-and-how-they-reload) and [Running the server](../running.md) say how a change to each folder goes live.

## Flows

These flows connect the parts at the snapshot. The linked files hold the mechanics.

- **A user message.** The composer sends input to `conversation.submit` in `server/api.ts`. Pi Durable accepts it, and a second commit records the event. The browser gets each committed change from `/api/events` (`server/api.ts`, `web/src/sdk/store.ts`)
- **A change goes live.** The loader loads each server facet through Vite (`server/extensions.ts`). A change to a web facet or `web/` rebuilds the production bundle, and open pages switch to it (`server/web.ts`). A change to `server/` or `shared/` uses a checked generation swap (`docs/running.md`). The host normally drains work before the swap (`docs/running.md`)
- **A feature lands.** [Life of a change unit](history.md#life-of-a-change-unit) gives the steps from @ultimate to main
- **A crash.** The supervisor starts a new generation (`bin/ultimate.ts`). The generation opens the project's `state.sqlite`, and the harness resumes (`server/harness.ts`). A reactor commits its writes and cursor in one transaction (`server/events.ts`). Messages and the lander keep receipts and checkpoints (`extensions/messages/send.ts`, `extensions/workspaces/lander.ts`). [Durability](../durability.md) holds the rules
- **A question and the Inbox.** A branch asks with the `ask` tool, and Messages stores the question and its answer card. The Inbox lists open questions, to-dos, notices, and failures (`extensions/messages/README.md`, `extensions/inbox/README.md`). A hands-off goal lets @ultimate decide what it would otherwise ask the user (`extensions/goal/README.md`)
- **Steering a branch.** The agent sends a message to wake or steer the branch. The message tool can also leave a note for the next input (`extensions/messages/README.md`)
- **A compaction.** The `compact` tool commits a compaction. Automatic compaction continues the current run. The built-in compaction nudge shows a prompt bar above `@ultimate`'s composer. It watches only `@ultimate` (`86eb99b5`, `6ff4a3d9`, `extensions/automations/README.md`). Compact transcript folds background work into expandable runs (`extensions/lineage/server.ts`, `extensions/automations/README.md`, `extensions/compact-transcript/README.md`)
- **A goal.** Each conversation can keep one goal ledger. A hands-off goal gives @ultimate permission to record decisions while the user is away (`extensions/goal/README.md`)
- **A thread.** A thread forks a conversation with full history and leaves its source unchanged (`extensions/threads/README.md`)
- **A launcher action.** Launcher starts, wakes, stops, or restarts a project instance on this machine or a configured remote (`extensions/launcher/README.md`)
- **Settings.** One Settings page holds collapsible sections contributed by extensions (`extensions/settings/README.md`)
- **Branch changes.** Diff shows the branch's changes, and it can send review comments to that branch (`extensions/diff/README.md`)
- **Another instance.** Codemode reads another project, and the message tool sends a one-way message to its @ultimate (`extensions/codemode/README.md`, `extensions/messages/README.md`)
- **An MCP call.** One tool lists or calls an external server's tools. Trusted settings select servers, and secrets replace named placeholders (`extensions/mcp/README.md`)

## Code map

| Path                              | Role                                                                              | Read first                                                              |
| --------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `bin/`                            | The supervisor and the terminal dashboard                                         | [Running the server](../running.md)                                     |
| `server/main.ts`                  | Starts a generation: HTTP, the web bundle, extensions, and the harness            | [Running the server](../running.md)                                     |
| `server/web.ts`                   | Builds, serves, and switches the production web bundle                            | [Running the server](../running.md)                                     |
| `server/harness.ts`               | Opens Pi Durable on this project's `state.sqlite`                                 | [Durability](../durability.md)                                          |
| `server/api.ts`                   | HTTP routes, extension actions, UI writes, and the event stream                   | [Running the server](../running.md)                                     |
| `lib/discovery.ts`                | Finds built-in, user, and project resources, in order                             | [Discovery and settings](../settings.md)                                |
| `server/extensions.ts`            | Loads server facets with their tools, hooks, and actions                          | [Server facets](../extensions/server.md)                                |
| `server/trace.ts`                 | The call trace                                                                    | [Tracing](../extensions/introspection.md#tracing)                       |
| `shared/protocol.ts`              | Typed contracts between server and browser                                        | `AGENTS.md`                                                             |
| `shared/extension-api.ts`         | Extension API tokens, the core-tier reader, and `defaultOff`                      | [Contracts](../extensions/contracts.md)                                 |
| `lib/`                            | Shared helpers for exec, Git, JSON files, settings, secrets, and project identity | `AGENTS.md`                                                             |
| `lib/agents.ts`                   | Agent definitions, overlay saves, and deferred tools                              | [Subagents](../subagents.md)                                            |
| `lib/format.shared.ts`            | The time and duration formatters that server code and the web SDK share           | `cac7fcda`                                                              |
| `lib/effect.ts`                   | Durable effect tasks for effects outside the store                                | [Durability](../durability.md)                                          |
| `lib/timers.shared.ts`            | The named timer helpers that lint requires                                        | `b4f0474f`                                                              |
| `web/src/`                        | The app shell, the surface host, and the extension registry                       | [Writing extensions](../../extensions/README.md)                        |
| `web/src/sdk/`                    | The SDK that web facets import as `@/sdk/solid`, including `Card`                 | [SDK](../extensions/sdk.md)                                             |
| `web/src/components/ui/`          | The UI kit over `@ui-sdk/solid`, whose controls agents operate by name            | `skills/solid-ui/SKILL.md`                                              |
| `extensions/`                     | The built-ins, each with a README                                                 | [Writing extensions](../../extensions/README.md)                        |
| `cli/`                            | Standalone npm bootstrapper package                                               | [CLI](../../cli/README.md)                                              |
| `extensions/automations/`         | Schedule, event, and context triggers that wake subscribers or show prompt bars   | [Automations](../../extensions/automations/README.md)                   |
| `extensions/compact-transcript/`  | Folds background work into expandable transcript runs                             | [Compact transcript](../../extensions/compact-transcript/README.md)     |
| `extensions/diff/`                | Branch changes and review comments                                                | [Diff](../../extensions/diff/README.md)                                 |
| `extensions/inbox/`               | Open questions and other items that wait on the user                              | [Inbox](../../extensions/inbox/README.md)                               |
| `extensions/launcher/`            | Starts and manages local or remote project instances                              | [Launcher](../../extensions/launcher/README.md)                         |
| `extensions/manager/`             | The Extensions section of the Settings page                                       | [Manager](../../extensions/manager/README.md)                           |
| `extensions/settings/`            | One Settings page with sections contributed by extensions                         | [Settings page](../../extensions/settings/README.md)                    |
| `extensions/threads/`             | Full-history forks that do not interrupt their source                             | [Threads](../../extensions/threads/README.md)                           |
| `extensions/update/`              | CalVer releases, update channels, and `durable` branch tracking                   | [Update](../../extensions/update/README.md)                             |
| `extensions/farewell/`            | One-time farewell card for the move to Pi Roam                                    | [Farewell](../../extensions/farewell/README.md)                         |
| `.ultimate/extensions/diff-scan/` | Project extension that finds diff findings                                        | [`.ultimate` diff-scan](../../.ultimate/extensions/diff-scan/README.md) |
| `agents/`                         | Built-in agent definitions                                                        | [Subagents](../subagents.md)                                            |
| `skills/`                         | Built-in skills for setup, walkthroughs, extensions, and UI checks                | [Discovery and settings](../settings.md)                                |
| `server/skills.ts`                | Skill discovery, scopes, diagnostics, and `/skill:name` expansion                 | [Discovery and settings](../settings.md)                                |
| `extensions/messages/`            | The message tool, questions, reports, and branch tool                             | [Messages](../../extensions/messages/README.md)                         |
| `lib/families.shared.ts`          | Family defaults, model pins, and assignment rules                                 | [Model families](../../extensions/models/README.md#model-families)      |
| `lib/families-settings.ts`        | Family storage and trusted project settings                                       | [Model families](../../extensions/models/README.md#model-families)      |
| `extensions/mcp/`                 | External tool servers and configured secret declarations                          | [MCP](../../extensions/mcp/README.md)                                   |
| `extensions/sounds/`              | Notification tones, activity music, and narration                                 | [Sounds](../../extensions/sounds/README.md)                             |
| `extensions/push/`                | Web Push notifications for questions, landings, and failed runs                   | [Push](../../extensions/push/README.md)                                 |
| `extensions/goal/`                | Goal ledgers, goal decisions, and hands-off reports                               | [Goals](../../extensions/goal/README.md)                                |
| `extensions/keep-warm/`           | Idle cache pings from a sleeping `keep-warm.renew` task                           | [Keep warm](../../extensions/keep-warm/README.md)                       |
| `extensions/status/`              | Read-only instance summary for dashboards                                         | [Status](../../extensions/status/README.md)                             |
| `extensions/entries/`             | Entry kinds that core extensions on both sides of a dependency read               | [Entries](../../extensions/entries/README.md)                           |
| `extensions/projects/`            | The projects rail for each Ultimate on this machine                               | [Projects](../../extensions/projects/README.md)                         |
| `extensions/open/`                | Place links                                                                       | [Open](../../extensions/open/README.md)                                 |
| `extensions/speech/`              | Voice registry and selected voice                                                 | [Speech](../../extensions/speech/README.md)                             |
| `extensions/openai-voice/`        | OpenAI speech provider                                                            | [OpenAI voice](../../extensions/openai-voice/README.md)                 |
| `extensions/gemini-voice/`        | Gemini speech provider                                                            | [Gemini voice](../../extensions/gemini-voice/README.md)                 |
| `extensions/video/`               | Video upload and questions                                                        | [Video](../../extensions/video/README.md)                               |
| `extensions/read-aloud/`          | Spoken agent answers                                                              | [Read aloud](../../extensions/read-aloud/README.md)                     |
| `extensions/ui/`                  | The log of changes to stored UI state                                             | [UI](../../extensions/ui/README.md)                                     |
| `.ultimate/`                      | This project's settings, checks, push target, and extensions                      | [.ultimate/README.md](../../.ultimate/README.md)                        |
| `scripts/`                        | Dependency graph check, reset, restore, and machine setup                         | `package.json`                                                          |
| `lint/`                           | Custom lint rules for boundaries, durability, timers, comments, and fast tests    | [Review quality](../../AGENTS.md#review-quality)                        |
| `test/`                           | Core tests, tests across extensions, and shared helpers                           | [Tests](../../extensions/README.md#tests)                               |
| `extensions/<name>/test/`         | One extension's tests, with browser tests and e2e tests in subfolders             | [Tests](../../extensions/README.md#tests)                               |
| `patches/`                        | Pinned patches to Pi packages                                                     | [Borrowed from Pi](../pi-upstream.md)                                   |
| `docs/`                           | Mechanics for agents that change the code                                         | `AGENTS.md`                                                             |
| `docs/north-star/`                | This map                                                                          | [North star](../../AGENTS.md#north-star)                                |
