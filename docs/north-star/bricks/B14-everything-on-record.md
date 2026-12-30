# B14 Everything on record

Status: shipped, at the snapshot ([System](../../../extensions/system/README.md), [Activity](../../../extensions/activity/README.md), [Context](../../../extensions/context/README.md)). Source: upstream.

Conversations stay on record, so Ultimate can study its behavior ([Durability](../../../docs/durability.md)). The user and agents can inspect tasks, events, traces, model context, and failures ([System](../../../extensions/system/README.md), [Activity](../../../extensions/activity/README.md), [Tasks](../../../extensions/tasks/README.md), [Context](../../../extensions/context/README.md)). Call traces are diagnostics. They keep at most seven days and 200,000 rows (`server/trace.ts`). “Everything on record” states the post's intent. Trace retention is limited, so this is not an unlimited-retention promise (inferred; [Explainer](../sources/explainer-page.md), `server/trace.ts`).

Hands-off goals keep goal decisions and attached screenshots in goal reports ([B12](B12-human-in-the-loop.md), [Goal](../../../extensions/goal/README.md)).

The System timeline can drag to zoom lanes and events (`50308818`). Trace rows record `responseModel` (`17930208`), the row cap uses `max(rowid)` (`d65a0909`), `server/trace.ts` accepts `errors: true` for failed calls (`36764aea`, `server/trace.ts`), and Codemode's trace reader rejects unknown query keys (`08c2ec3f`, `extensions/codemode/projects.ts`). MCP seals trace rows and redacts secrets (`70f87631`).

The status action gives dashboards a compact, read-only summary of one instance. It includes discovered extensions and their source, state, and load error ([Status](../../../extensions/status/README.md)).

The Wire tab and its storage of raw model requests were removed (`f54d8397`). Test runs keep up to 100 passing results and 200 Bash overrides in root documents ([Tester](../../../extensions/tester/README.md)).

The status action carries the generation that the host serves ([Status](../../../extensions/status/README.md)). The UI tab of the System surface shows `ui.changed` events: stored UI state changes, who made them, and the values before and after. The server records each event in the commit that writes it. It skips the app's own writes and `shell.*` keys. It keeps only flags, numbers, and null values, so it does not keep typed text ([UI](../../../extensions/ui/README.md), `server/events.ts`).

The System surface shows Agent Lanes and an event and call stream. Each lane shows when a conversation worked and what it waits on ([System](../../../extensions/system/README.md)). The System stream reads durable events and call traces together ([System](../../../extensions/system/README.md)). A trace can read forward from `since` and stop at `until` (`server/trace.ts`).

Activity and Tasks are tabs in the right panel. Activity lists recent project events. Tasks groups live and recent work by meaning ([Activity](../../../extensions/activity/README.md), [Tasks](../../../extensions/tasks/README.md), `453f6ee8`).

A pending compaction card appears at the end of the transcript while compaction runs. The finished card shows the context change, token sizes, rebuilt system prompt, skills, tools, and summary ([Context](../../../extensions/context/README.md), `a25de18d`, `2a700875`).

Subagent call cards show each run's provider, model, and thinking level (`09af7d42`, [Subagents](../../../extensions/subagents/README.md)).

The old Debug, Info, Phase, and Health extensions were removed (`a4574f48`). The System surface, Activity tab, and Tasks tab remain available ([System](../../../extensions/system/README.md), [Activity](../../../extensions/activity/README.md), [Tasks](../../../extensions/tasks/README.md)).

Rejected ideas use tombstones in project memory, replacing the graveyard folder (`63f87af5`).

## Where it lives

- `server/trace.ts`: the call trace
- [System](../../../extensions/system/README.md): Agent Lanes, events, and calls
- [Activity](../../../extensions/activity/README.md): the activity feed
- [Tasks](../../../extensions/tasks/README.md): the task graph
- [Context](../../../extensions/context/README.md): model context and compaction cards
- [Conversations](../../../extensions/conversations/README.md): server records of context use
- [Status](../../../extensions/status/README.md): the read-only dashboard summary
- [UI](../../../extensions/ui/README.md): the log of UI changes

## Evidence

- `2bf68793` adds the call trace
- `06cf3f3e` adds the System stream
- `b204c0ce` adds the activity feed
- `6a3f41a0` adds parked tasks
- `86cf6026` adds the context view
- `e3f355ce` keeps async failures visible
- `ed0bb8a5` publishes context use for the status line and automation triggers
- `001a193d` adds goal decisions and their evidence to the record
- `8402cb41` counts a tool's returned error result as a failed trace call
- `5edd9810` records a failed shell command's exit code and retained output in its trace row
- `d0afb3e1` uses SQLite NORMAL for trace commits, so recent diagnostics can be lost on power failure
- `9b8f1866` captures each model call for Wire
- `830a36c1` re-renders only the conversations that changed
- `f54d8397` removes Wire and the Claude Code exchange tap
- `a4574f48` removes Debug, Info, Phase, and Health
- `453f6ee8` restores Activity and Tasks as right-panel tabs
- `a25de18d` adds the pending compaction card
- `2a700875` shows how compaction changed the context
