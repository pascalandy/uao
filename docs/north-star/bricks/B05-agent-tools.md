# B05 Agent tools

Status: shipped, at the snapshot (`extensions/codemode/README.md`, `extensions/browser/README.md`). Source: upstream.

The agent has Pi's default coding tools: read, write, edit, and bash (`extensions/coding-tools/README.md`). Codemode composes tools and reads Ultimate's state (`extensions/codemode/README.md`). A browser tool opens fresh Chromium pages and views or controls web pages (`extensions/browser/README.md`). The `test` tool runs tests as durable background work and sends the result as a later input (`extensions/tester/README.md`).

Codemode can call every extension action through `tools.action` (`agents/ultimate.md`). Its script-only tools `tools.action`, `tools.sql`, and `tools.setDoc` are replay-unsafe (`extensions/codemode/README.md`). SQL runs on the harness connection in one transaction (`extensions/codemode/README.md`).

The browser's UI steps operate named controls through each page's agent bridge (`extensions/browser/README.md`). A step on a control marked `data-agent-confirm` fails with "Needs a person" (`extensions/browser/README.md`). An automated browser does not move the user's tabs (`0040f365`).

The Antigravity tool and ACP bridge are dropped (`0c6c0488`). The `video` extension returned as a default-off built-in with `watch_video`. It takes a sparse first look within about 60 seconds by default; `full: true`, `start`, and `end` adjust capture, and windowed quick looks skim only the requested range. It needs a ChatGPT or Codex login, or `OPENAI_API_KEY` (`d8a65657`, `083d17c2`, `eef5c342`, `f7515f43`, `77a6bd7d`, `extensions/video/README.md`). Browser never falls back to installed Google Chrome and groups repeated errors (`ca6e7e35`, `639bea30`). MCP exposes `McpApi` and checks required arguments before it calls a server (`7f2311c6`, `b29a834f`). `coding-tools` refuses to kill PIDs from process lookup (`a2290a5c`). `codemode` bounds conversation listings, rejects unknown read and trace option keys, keeps the host answering during a history search, and refuses a project option on local-only reads (`96430a37`, `ab81d33a`, `f56d6a5e`, `0ec8d349`, `08c2ec3f`). Sketch and the `subagent: false` definition field are also dropped (`e6909945`).

MCP servers expose their tools through one `mcp` tool (`5eae312d`). Configuration merges user servers with trusted project servers (`extensions/mcp/server.ts`). Transport failures reconnect without resending the failed call (`16a71d81`). Interrupted calls do not replay (`extensions/mcp/README.md`). Configured secret placeholders appear in Settings → Secrets (`90fa141d`). [MCP mechanics](../../../extensions/mcp/README.md) lists the transports and limits, including no OAuth or legacy SSE support.

The browser tool runs Chromium with its sandbox on by default (`dbe9bb50`). It kills a browser that drops its connection and prefers Playwright's Chromium (`3fb5c2fc`). Codemode search filters by kind and returns compact hits by default (`1cc67661`).

`bash` with `background: true` starts a command in its own process group and returns the command that stops it (`5abd5a39`, `extensions/coding-tools/README.md`). When a conversation concludes, a durable effect stops the groups it started (`115c86e9`, `a9c6efb6`). `CodingToolsApi.stopBackground` lets `subagent stop` stop only the named child's background groups, including across a restart (`c595724b`, `e612682a`, `6fae412f`, `extensions/coding-tools/README.md`). `tester` runs commands with `bash` from `PATH` instead of `/bin/bash` (`fa93dd70`). The Git attribution hooks of `bash` apply only to their first worktree (`fe47d47f`). `ultimate.entries` in codemode returns a compact view, and `full: true` returns the stored records (`c9c1bb26`).

The browser tool waits for a render before a screenshot (`b9cc436c`). A short `timeoutMs` no longer fails the launch (`d029734b`). A failed call names its error before the console errors (`1974900a`). A selector without a scope fails when it matches more than one element (`aa4f4917`, `bdbdac57`). The user can add a secret under a name of their choice from Settings → Secrets (`29f05387`). A notice about a missing secret goes away when the user saves the secret (`a1abfdb3`). The browser tool takes a viewport width and height (`64dc9d81`), and it names each match of an ambiguous selector (`29432615`). MCP refuses a call without its required arguments and shows the input schema (`0986250e`). It sends a rate-limited call once more after 5 s (`680befed`). Agent shells start without the host's `NODE_ENV` (`cfc41b52`).

When the service runs with a delegated cgroup, `bash`, previews, and lander checks run in their own cgroups under `work/`. `work.memoryMax` caps all of `work/` together, 70% of RAM by default. When that work uses too much memory, the kernel stops the work, not the core (`f00dd1b6`, [Discovery and settings](../../../docs/settings.md)).

## Where it lives

- `extensions/coding-tools/`: read, write, edit, and bash
- `extensions/codemode/`: the script sandbox
- `extensions/browser/`: screenshots and page control
- `extensions/parallel/`: web search and fetch
- `extensions/secrets/`: user-global secrets
- `extensions/mcp/`: MCP connections, secret declarations, and the single tool
- `extensions/tester/`: durable test runs and their results
- `extensions/video/`: video upload and `watch_video`
- `web/src/sdk/test-hook.ts`: state-based waits for driven pages

## Decisions

- [D005](../decisions/D005-codemode-sandbox.md) Compose tools in a codemode sandbox

## Evidence

- `fbfe98ce` streams write and edit calls while their arguments arrive
- `8eebfa32` shrinks images to the selected model's limits when the agent reads them
- `692ca8f` adds the local coding tools
- `1a0453c` adds codemode
- `930605c` adds the browser and test instances
- `ef3591a` adds the commit trailer
- `56c1a31` adds secrets and web tools
- `b2b46f1c` finds Playwright's Chromium in the macOS cache
- `cf4b7b1b` keeps browser waits active through a page reload
- `df00cf20` preserves existing commit attribution when a commit is rewritten
- `e6909945` removes Sketch
- `4b314408` starts child processes from a small helper process, so a launch does not stall the host
- `6cc90767` limits `images: "latest"` to the current turn
- `0c6c0488` removes ACP and Antigravity
- `2699ef7d` opens every extension action and adds `ultimate.sql` and `ultimate.setDoc`
- `437353eb` makes `action`, `sql`, and `setDoc` replay-unsafe
- `68e6a206` removes the video extension
- `5abd5a39` adds background process groups to `bash`, and `115c86e9` stops them after a conclusion
- `fe47d47f` limits the Git attribution hooks to their first worktree
- `0fd21054` adds UI steps that operate controls by name
- `3603c530` moves codemode onto Pi Durable's code mode tool
- `f00dd1b6` puts branch work in capped cgroups
