# Evolution

This file says where uao can change next, and the risk of each kind of change. [history.md](history.md) says how the code got here. Each count is for upstream at `62e250ce`.

## Change map

A change goes live in the instance that runs its checkout (`extensions/prompt/server.ts`). Work in an isolate reaches the host when it lands ([D042](decisions/D042-model-free-landing.md)). A preview shows the isolate first (`extensions/instance/README.md`).

Each row is one kind of change. The columns have these meanings:

- **Layer**: a number from [Layers](architecture.md#layers). "Beside" means next to the layers. "None" means outside them
- **Goes live**: short for the [layer table](../../AGENTS.md#layers-and-how-they-reload) and [Discovery and settings](../settings.md)
- **Checks**: "Base" is `pnpm check` and the tests that cover the change ([Conventions](../../AGENTS.md#conventions)). After a submission, the landing queue runs the checks of `.ultimate/settings.json`: `pnpm check`, then `pnpm test:affected`, with timeouts of 120 and 900 seconds (`.ultimate/settings.json`, [B10](bricks/B10-isolates-previews-lander.md)). `pnpm check` covers only the repository (`extensions/README.md`)
- **Merge risk**: upstream commits that touch the path, from `git log --no-merges --oneline 62e250ce -- '<path>' | wc -l`. Quote a path that contains `*`. High is 100 or more, medium is 20 to 99, and low is 1 to 19. "None" means outside the repository. Frequent upstream edits to a path increase the risk of merge conflicts when uao also edits it (inferred)

For a facet count, use `extensions/*/server.ts` or `extensions/*/api.ts` as the quoted path. For web facets, pass both `extensions/*/web.tsx` and `extensions/*/web.solid.tsx`, because the move to Solid renamed each file ([D046](decisions/D046-solid-interface.md)). For a row with two paths, pass both paths to one `git log`, so a commit counts once.

The runtime risk follows the layer, not the count. A broken web facet shows an error card. A core change goes live only after a checked swap. Only a human restart applies a change to the supervisor ([the layer table](../../AGENTS.md#layers-and-how-they-reload)).

| Change              | Place                             | Layer  | Goes live              | Checks                 | Merge risk         |
| ------------------- | --------------------------------- | ------ | ---------------------- | ---------------------- | ------------------ |
| Web facet           | `extensions/<name>/web.solid.tsx` | 4 or 5 | Rebuild, page switches | Base                   | High, 838          |
| Server facet        | `extensions/<name>/server.ts`     | 4 or 5 | Reinstall on save      | Base                   | High, 1,527        |
| Extension contract  | `extensions/<name>/api.ts`        | 4 or 5 | With its importers     | Base, `pnpm deps`      | High, 213          |
| New built-in        | A new folder in `extensions/`     | 5      | Like its facets        | Base                   | Low, note 1        |
| Project extension   | `.ultimate/extensions/<name>/`    | 6      | Note 2                 | Base                   | Medium, 44         |
| Personal extension  | `~/.ultimate/extensions/<name>/`  | 6      | Like its facets        | None                   | None               |
| Helper              | `lib/`                            | Beside | With its importers     | Base                   | High, 309          |
| Web core            | `web/`                            | 3      | Rebuild, page switches | Base                   | High, 810          |
| Core                | `server/`, `shared/`              | 2      | The `restart` tool     | Base                   | High, 380          |
| Supervisor          | `bin/`                            | None   | `pnpm start` only      | Base                   | Medium, 46         |
| Built-in definition | `agents/<name>.md`                | Beside | Note 3                 | Base                   | High, 225          |
| Project definition  | A new file in `.ultimate/agents/` | Beside | At its next start      | Base                   | Medium, 74         |
| Project setting     | `.ultimate/settings.json`         | Beside | Live, `port` at start  | Base                   | Medium, 44         |
| Personal setting    | `~/.ultimate/settings.json`       | Beside | Live                   | None                   | None               |
| Project skill       | `.ultimate/skills/<name>/`        | Beside | Note 3                 | Base                   | Medium, 91         |
| Pi patch            | `patches/`, `pnpm-workspace.yaml` | 1      | Note 5                 | Base, note 5           | Medium, 86, note 5 |
| Rule                | `AGENTS.md`                       | None   | Note 3                 | Base                   | High, 177          |
| North-star          | `docs/north-star/`                | None   | When an agent reads it | Base, `check_links.py` | None, 0            |

Notes:

1. A new folder has no upstream history. Only a later upstream folder with the same name can conflict (inferred). A built-in that needs a resource ships off through `defaultOff` (`shared/extension-api.ts`, [D031](decisions/D031-resource-built-ins-off.md)). A user turns an extension on or off with the `enable` and `disable` lists of the settings ([Discovery and settings](../settings.md)). The guide requires a README (`extensions/README.md`). Browser-only TypeScript files use `.web.ts`; shared files use `.shared.ts` (`e1ac9209`).
2. A project extension loads after the user trusts the project ([D009](decisions/D009-trust-before-project-setup.md)). Its code requires a coordinator branch ([D027](decisions/D027-project-code-through-branches.md)). Then it goes live like a built-in's facets (`extensions/README.md`)
3. A new conversation reads the new text. At its next input, @ultimate gets a note that names changed definition and instruction files (`extensions/prompt/server.ts`). Running agents keep their instructions until their next input. Each standing agent reads its edited definition at that input (`cad9aa80`). An unparseable edit leaves its last valid instructions in place (`5f7fc291`). The system prompt lists skills (`extensions/prompt/server.ts`). A `/skill:name` command expands one skill into the user input (`server/skills.ts`)
4. An overlay extends a built-in definition, not its copy ([Subagents](../subagents.md)). Settings → **Agents & model families** preserves that overlay ([B06](bricks/B06-project-specialization.md)). A new file has no upstream history. An edit to an upstream file in `.ultimate/agents/` meets 74 upstream commits (the command for merge risk)
5. A Pi patch goes live after `pnpm install` and a restart (inferred from `8b87d6f`). After a landing, loads wait for that install (`1441b930`). `scripts/pi-upstream.ts` checks the list in [Borrowed from Pi](../pi-upstream.md) as part of `pnpm check` (`770b0243`). Upstream upgraded Pi twelve times (`8d5dc26`, `e93d930`, `f7f0863`, `d7dd683`, `669df90a`, `3f11fcc2`, `2f6ef78f`, `9ffe8565`, `c8f8b5c5`, `46f3577d`, `a7b6688d`, `c065874c`). Each upgrade renamed the Pi Durable patch file with the new version

## Stable parts and parts that change often

The conversation lifecycle and the web app have many historical edits. Recent work added live thinking summaries and message quotes, and added speech providers and video uploads and questions (inferred from the table below and [Areas in motion at the snapshot](#areas-in-motion-at-the-snapshot)). Since `c387c88b`, each extension's tests live in its own folder, so the count of an extension folder includes its tests from that commit on. `git log --no-merges --format=%ad --date=short 62e250ce -- <path>` gives each count. "Last 3 days" counts 2026-12-19 to 2026-12-21. Filter that output with `rg '2026-12-19|2026-12-20|2026-12-21' | wc -l` for the recent count.

| Path                            | Commits | Last 3 days | Reading                                       |
| ------------------------------- | ------: | ----------: | --------------------------------------------- |
| `test/`                         |   1,773 |          14 | Changes with most features                    |
| `web/src/sdk`                   |     466 |           8 | The Solid SDK and the stream of reads         |
| `web/src/app`                   |     466 |          13 | The Solid shell and the work fold             |
| `extensions/messages`           |     424 |           6 | Messages, reports, and question cards         |
| `extensions/subagents`          |     357 |           2 | Changes often                                 |
| `extensions/workspaces`         |     346 |           1 | Changes often                                 |
| `extensions/lineage`            |     320 |           0 | Changes often                                 |
| `extensions/conversations`      |     300 |           1 | Changes often                                 |
| `lib/`                          |     309 |           4 | Formatters, secrets, and agent discovery      |
| `extensions/automations`        |     280 |           0 | Three triggers that wake or show a prompt bar |
| `agents/`                       |     225 |           0 | Agent tools and instructions                  |
| `AGENTS.md`                     |     177 |           0 | Project rules and test paths                  |
| `extensions/self`               |      86 |           0 | Few recent changes                            |
| `shared/protocol.ts`            |      74 |           0 | Few recent changes                            |
| `bin/`                          |      46 |           0 | Few recent changes                            |
| `extensions/threads`            |      47 |           2 | Note below                                    |
| `shared/extension-api.ts`       |      30 |           1 | Eight built-ins ship off by default           |
| `server/supervisor-protocol.ts` |      15 |           0 | Few recent changes                            |

A count covers 83 days. A low count can mean a new path rather than a stable one. A rename starts a new count, and a reused name joins two counts. `extensions/threads` holds 11 commits of the feature threads of 2026-10-29 and 2026-10-30, and 36 commits of the threads that replace side chat since 2026-12-09 (`050141d2`, `fe08571f`, `f9e335ee`). The side chat folder has 144 commits, including `f9e335ee`, which removed it (`git log --no-merges --oneline 62e250ce -- extensions/side-chat | wc -l`). `extensions/messages` has 424 commits (the command above). The command gives 102 for the Board folder. 94 of them, including the rename `28d657a`, are from the Board extension before it became `extensions/messages`. The other 8 come from the v2 board of 2026-12-09, which `96059add` renamed to the Inbox (`git log --no-merges --oneline 62e250ce -- extensions/board | wc -l`).

Thirty-seven extension folders are absent from `extensions/` at snapshot `62e250ce`. Seventeen were absent at `0634e2ec`. The name `threads` came back with `f9e335ee`, so sixteen of those are still absent. The December 16 sync removed twenty-two more: `acp`, `antigravity`, `debug`, `dream`, `health`, `info`, `notices`, `page-agent`, `phase`, `plan`, `presence`, `questions`, `reel`, `review`, `screen-recorder`, `sender`, `share`, `side-chat`, `splash`, `todos`, `video`, and `viewers` (`e0ff0b7f`, `68e6a206`, `3ddf9b8c`, `8baa7d25`, `a4574f48`, `7ae0be64`, `c6b885b5`, `77bbc673`, `4095e3b3`, `dd38a6d3`, `26c61f12`, `f9e335ee`, `0c6c0488`). `showme` also went and came back (`68e6a206`, `181cbdd7`). Before that sync, thirteen folders were deleted, including the minimap, feature threads, Sketch, and the redraws extension (`6dfcf451`, `fe08571f`, `e6909945`, `b4de946d`). Four folders moved into other folders: the Board folder became `extensions/messages` (`28d657a`), the voice folder became `extensions/dictation` (`4533a515`), the live voice folder became the side chat folder (`d9d02fd3`), and the join files of the sync folder moved into `extensions/cloud` when `67caeb65` retired @sync. This command counts folders that appear in history but are absent at the snapshot:

```sh
comm -23 \
	<(git log --format= --name-only 62e250ce -- extensions | awk -F/ 'NF > 2 { print $2 }' | sort -u) \
	<(git ls-tree -d --name-only 62e250ce:extensions | sort) | wc -l
```

Output: `37`. The `video` folder returned in the December 23 sync (`d8a65657`), so 21 of the 22 folders removed on December 16 remain absent. The sync created `gemini-voice` and `openai-voice` (`3768e5b6`), `open` (`21fbdfa1`), and `speech` (`3768e5b6`), and `video` (`d8a65657`). The `extensions/video` folder has 30 work commits. The December 16 sync added `compact-transcript`, `diff`, `launcher`, `settings`, and `threads` (`12baad5c`, `e8175b5c`, `b7f76f6c`, `6baf783f`, `f9e335ee`). The redraws extension came and went in the November 25 sync, on 2026-11-22 (`d4a349a9`, `b4de946d`). The December 9 sync added `sender`, `shortcuts`, and `showme` (`7d5affb3`, `3a30e891`, `773cdf7a`). The December 2 sync added `acp`, `dictation`, `limits`, `manager`, `page-agent`, `presence`, `tester`, and `viewers` (`fe1c9caa`, `4533a515`, `28555d41`, `1fb577c1`, `a8bd21a4`, `d0e7237a`, `cf59b966`, `585db442`). The November 25 sync added `antigravity`, `reel`, `screen-recorder`, `ui`, and `video` (`76280bf9`, `3abdf324`, `9538d3e2`, `bd5246de`, `604927c2`). The November 18 sync added `diagrams`, `entries`, `projects`, and `read-aloud` (`c23dd36a`, `4601a36c`, `f5e963f1`, `e78fefa8`). The November 11 sync added `inbox` (`995c52d4`). The November 9 sync added `attachments`, `push`, `share`, and `wire` (`80016496`, `ff44988c`, `9b8f1866`). [history.md](history.md#eras) lists the main removals by era.

### Areas that change together

Some paths change together. `comm -12 <(git log --no-merges --format=%h 62e250ce -- <a> | sort) <(git log --no-merges --format=%h 62e250ce -- <b> | sort) | wc -l` counts commits that touch both paths:

- `web/src/app` and `web/src/sdk`: 224 commits. A change to the app often changes the SDK (inferred)
- `extensions/conversations` paired with `extensions/workspaces`, `extensions/lineage`, or `extensions/subagents`: 103, 96, and 95 commits, respectively. Branches, isolates, and conversations change as one lifecycle (inferred)
- `AGENTS.md` and `extensions/subagents`: 43 commits. A change to delegation changes the rules too (inferred)
- `server/extensions.ts` and `shared/protocol.ts`: 36 commits
- `package.json` and `pnpm-lock.yaml`: 55 commits

## Seams

A seam permits new behavior without edits to upstream files. Each seam below is an additive place in the [sync rule](upstream.md#sync-rule):

- **A new extension folder** in `.ultimate/extensions/<name>/` or `~/.ultimate/extensions/<name>/`. Discovery finds the extension. It is on by default (`extensions/README.md`). A folder named after a built-in replaces that whole built-in. Thus, the copy no longer follows upstream (inferred)
- **Extension APIs and points.** A new extension uses an upstream contract through `host.need` or `host.want`. Alternatively, it fills a core-tier point ([Contracts](../extensions/contracts.md), [Core tier](../extensions/core-tier.md))
- **Durable events.** A reactor reads the events of upstream extensions in order, across crashes ([Durable events](../extensions/events.md#durable-events))
- **Web contributions.** A web facet adds slots, panels, surfaces, renderers, and commands. It can also wrap the composer, put a badge on a panel tab, and draw a part of the UI of another extension again (`a99235ce`, `8d09848d`, [Contracts](../extensions/contracts.md), [Slots and panels](../extensions/slots.md), [Renderers](../extensions/renderers.md))
- **Hooks.** A server facet adds a hook such as `beforeInput` (`extensions/messages/server.ts`). The transactional form of `beforeInput` comes from a local Pi patch ([Borrowed from Pi](../pi-upstream.md))
- **Agent definitions.** A new definition or an overlay in `.ultimate/agents/` or `~/.ultimate/agents/` ([Subagents](../subagents.md))
- **MCP servers.** `mcpServers` in user or trusted project settings adds external tools through one tool ([MCP](../../extensions/mcp/README.md))
- **Personal setup** in `~/.ultimate/`: `settings.json`, `skills/`, and `AGENTS.md` ([Discovery and settings](../settings.md))
- **Automations.** The `automation` tool adds a schedule, an event, or a context trigger that wakes a conversation or shows a prompt bar. An automation lives in the session ledger, not in the repository. Script triggers and project manifests are gone (`4e4e4ed6`, `extensions/automations/README.md`)

Two limits apply. Lander checks, the push target, and the preview family assignment live in upstream file `.ultimate/settings.json`. The project setting wins over the user setting. A change to those project choices requires an edit of that file (inferred from `d6f3657a`, [D036](decisions/D036-previews-on-instance-model.md)). Personal places are outside the repository, so uao cannot keep them under version control (inferred).

## Areas in motion at the snapshot

These areas changed on 2026-12-19, 2026-12-20, and 2026-12-21, the last three full days of work at the snapshot. Upstream made 47 work commits in those days (`git log --no-merges --format=%ad --date=short 62e250ce | rg '2026-12-19|2026-12-20|2026-12-21' | wc -l`). Each row uses the same command with `-- <path>`.

| Area               | Path                             | Commits | Change and evidence                                                                                                                   |
| ------------------ | -------------------------------- | ------: | ------------------------------------------------------------------------------------------------------------------------------------- |
| Tests              | `test/`                          |      14 | Tests cover live thinking, speech disable-each, and chunked video uploads (`ac52c4bd`, `80150ad7`, `d03ba8d2`)                        |
| Web app            | `web/src/app/`                   |      13 | The work fold and composer changed (`455182ca`, `9ff0c5b2`, `4aada2be`)                                                               |
| SDK                | `web/src/sdk/`                   |       8 | The SDK carries message and thinking summaries (`889e3bb9`, `ac52c4bd`, `9e91d5c6`)                                                   |
| Messages           | `extensions/messages/`           |       6 | Message quotes and reopened branches (`63a2ed88`, `889e3bb9`)                                                                         |
| Compact transcript | `extensions/compact-transcript/` |       5 | Live thinking summaries roll into the work fold (`48badf37`, `9e91d5c6`, `d115e4de`)                                                  |
| Docs               | `docs/`                          |       5 | Docs cover video in settings and message quotes and the reference picker (`d8a65657`, `64f8f910`, `889e3bb9`, `a0b0726b`, `d22dd8e4`) |
| Speech             | `extensions/speech/`             |       4 | Shared speech providers shipped (`3768e5b6`, `4a49b573`, `9236e1ca`)                                                                  |
| Read aloud         | `extensions/read-aloud/`         |       4 | Read aloud consumes the shared providers (`455182ca`, `3768e5b6`, `4a49b573`)                                                         |
| Helpers            | `lib/`                           |       4 | Shared helpers changed with the new providers (`061940f5`, `97cf6b3f`, `3768e5b6`)                                                    |
| Project setup      | `.ultimate/`                     |       4 | Project prompts and definitions changed (`f86d3f03`, `363747f9`, `9ce1d12d`)                                                          |

The v2 cut touches most folders from 2026-12-08 to 2026-12-11, before these three days ([Era 15](history.md#era-15-distilled)). This table counts author dates, including contributions merged later.

A uao edit in a frequently changed area has more opportunities to conflict at the next merge (inferred from the counts).
