# B03 Reloadable extensions and surfaces

Status: shipped, at the snapshot (`server/extensions.ts`, `extensions/settings/README.md`). Source: upstream.

Each feature that is not core infrastructure is an extension folder with server or web facets (`extensions/README.md`). A user or a project adds, replaces, or disables a feature with no change to the core (`docs/settings.md`). A surface lets an extension provide a full-screen app with the agent one keystroke away (`docs/extensions/surfaces.md`).

The snapshot adds `farewell` (`30849d25`, `extensions/farewell/README.md`), after the earlier additions of `open`, `speech`, `openai-voice`, and `gemini-voice`, and the return of `video` (`extensions/open/README.md`, `extensions/speech/README.md`, `extensions/openai-voice/README.md`, `extensions/gemini-voice/README.md`, `extensions/video/README.md`). Public modules import through `@ultimate/` (`c7616f96`). Discovery reports React-only web facets (`420ed2b9`). Open extensions reload in a batch (`cf204e48`). The migration guides list current extension contracts and breaking changes (`55394995`, `migrations/2026.12.2-extension-contracts.md`, `f7716f03`, `fc183e90`, `migrations/2026.12.3-message-reference.md`). UI kit wrappers evaluate `props.children` once (`37eb625b`, `web/src/components/ui/children.ts`).

The v2 cut drops these extensions:

- `acp` and `antigravity` (`0c6c0488`)
- `debug`, `health`, `info`, and `phase` (`a4574f48`)
- `dream` (`e0ff0b7f`)
- `notices` and `todos` (`77bbc673`)
- `questions` (`4095e3b3`)
- `page-agent` (`26c61f12`)
- `plan` (`c6b885b5`)
- `presence`, `share`, and `viewers` (`3ddf9b8c`)
- `reel`, `screen-recorder`, and `video` (`68e6a206`)
- `review` (`dd38a6d3`) and `sender` (`8baa7d25`)
- `side-chat` (`f9e335ee`)
- `splash` (`7ae0be64`)

The v2 cut adds `compact-transcript`, `diff`, `launcher`, `settings`, and `threads` (`12baad5c`, `e8175b5c`, `b7f76f6c`, `6baf783f`, `f9e335ee`). This project adds `.ultimate/extensions/diff-scan/` (`.ultimate/extensions/diff-scan/README.md`, `ddc8739a`).

`threads` replaces side-chat with exact forks of a conversation (`extensions/threads/README.md`). Questions, to-dos, notices, and failed runs now appear on the Inbox surface (`extensions/inbox/README.md`, `77bbc673`, `4095e3b3`).

Web facets can register code-block renderers by language (`61b25245`, `docs/extensions/renderers.md`). Linked user and project extensions keep their current code and Tailwind styles after a link changes (`4ddbece8`, `027057d3`).

Changes to imported files also reload a linked server facet (`c0c1197c`). Stable `data-ui` attributes let extensions style the app shell (`eb77a9aa`, `28eb9e9c`). Error cards can send an error report to @ultimate (`cf2315bf`).

A web facet goes live through a rebuild of the production bundle, about two seconds after a save (`47c08a50`, `AGENTS.md`). The bundle has source maps, so error reports show resolved stacks (`c5e469ab`). More hooks let extensions theme the shell and the transcript (`6fd731a3`, `1be263cf`). Web facets can fill a `transcript.top` slot (`14953598`) and render inline code spans (`c8cb825d`).

Each extension keeps its tests in `extensions/<name>/test/`. That folder is not part of the extension, so a save there reloads nothing (`c387c88b`, `961fd373`). `disable` can turn off an outside extension that claims the core tier (`0b4c4a0e`).

With `Rendered`, an extension can draw a part of the UI of another extension again ([Contracts](../../../docs/extensions/contracts.md), `8d09848d`).

Automations joined the core tier (`docs/extensions/core-tier.md`, `4601a36c`). The new core extension `entries` holds the entry kinds that extensions on both sides of a dependency read, so a reader does not import the writer ([Core tier](../../../docs/extensions/core-tier.md), `4601a36c`, `0e27be80`). The Settings page shows core-tier extensions in an Always on section without a switch (`1fb18e43`, `docs/settings.md`). A surface can show a badge after its title (`7b2c18d8`). The web SDK adds `ComposerPlaceholder` and `EmptyTranscript` (`f2f72298`, `8504f1e2`). The `diagrams` extension draws `mermaid` code blocks as Unicode box diagrams (`c23dd36a`). A streamed update no longer makes the app and the sidebar draw everything again (`fa11fd0c`).

Settings is one full-screen surface where extensions add collapsible configuration sections (`extensions/settings/README.md`, `docs/settings.md`, `6baf783f`). Tasks, Activity, and Automations use right-panel tabs (`453f6ee8`). Shortcuts and Memory use Settings sections (`453f6ee8`). The Diff tab shows a branch's changes (`extensions/diff/README.md`, `e8175b5c`).

Web facets are Solid files, `web.solid.tsx`, and they import the web SDK as `@/sdk/solid` ([D046](../decisions/D046-solid-interface.md)). A leftover `web.tsx` loads as an error card that asks for the move (`256f9cee`). The UI kit wraps the controls of `@ui-sdk/solid`, so agents see each control by its name ([B05](B05-agent-tools.md), `ae61fc9c`). Lint requires the kit's Button in a Solid file (`3ef4bcc4`). Markdown has its own streaming Solid renderer (`5d8adac1`). The user drags an edge to resize the sidebar or the right panel (`0a9d0d60`).

Browser-only TypeScript files use `.web.ts`. Files that run on both sides use `.shared.ts` (`e1ac9209`, `2fd30102`).

Lint now enforces more rules on extension code: no comments except contract documentation ([D045](../decisions/D045-code-explains-itself.md)), timers only through `lib/timers.shared.ts` (`b4f0474f`), and a case for each member of a union in a switch (`5d652bb5`). The rules and their checks are in a table in `AGENTS.md` (`b4f0474f`).

## Where it lives

- `extensions/`: the built-ins, each with a README
- `extensions/compact-transcript/README.md`: folds live work
- `extensions/diff/README.md`: shows branch changes in the right panel
- `extensions/farewell/README.md`: one-time farewell card for the move to Pi Roam
- `extensions/launcher/README.md`: manages local and remote instances
- `extensions/settings/README.md`: adds Settings sections
- `extensions/threads/README.md`: adds conversation forks
- `.ultimate/extensions/diff-scan/README.md`: this project's diff-scan extension
- `shared/extension-api.ts`: API tokens, the core-tier reader, and `defaultOff`
- `lib/discovery.ts` and `server/extensions.ts`: find and load server facets
- `server/web.ts` and `server/web-build.ts`: build and serve the web bundle
- `server/vite-extensions.ts` and `web/src/extensions.ts`: map and load each web facet
- `web/src/sdk/`: the SDK that web facets import as `@/sdk/solid`
- `web/src/components/ui/`: the UI kit
- `skills/solid-ui/SKILL.md`: the rules for Solid code
- `lint/ultimate.ts` and `scripts/deps.ts`: enforce the boundaries
- `extensions/entries/`: entry kinds that core extensions share
- `extensions/settings/`: the Settings surface and its section API

## Decisions

- [D004](../decisions/D004-ui-from-extensions.md) Build the UI from extensions
- [D007](../decisions/D007-surfaces.md) Make apps surfaces beside the agent
- [D024](../decisions/D024-typed-contracts-core-tier.md) Connect extensions through typed contracts
- [D031](../decisions/D031-resource-built-ins-off.md) Disable by default the built-ins that need resources
- [D045](../decisions/D045-code-explains-itself.md) Let product code explain itself
- [D046](../decisions/D046-solid-interface.md) Build the interface on Solid

## Evidence

- `fff6d4b` adds web facets
- `790c34e` adds surfaces
- `f466038` adds typed APIs
- `7463db5` adds durable events
- `0edd691` adds the core tier
- `5323967` disables by default the built-ins that need resources
- `0104d7a` replaces repeated cards and time helpers with shared SDK exports
- `faed7909` refuses duplicate tool names from extensions in the same layer
- `27e615d0` and `70f56ce5` carry a tab's event subscriptions on one connection
- `6e9cd78d` removes the untyped service API and the supervisor's service report
- `506cfe15` keeps attention cards visible outside folded activity
- `7b6f7177` moves tablet panel controls into the Agent extension
- `47c08a50` replaces Vite hot reload in the browser with a rebuilt production bundle
- `c387c88b` moves each extension's tests into its own folder
- `a67802e1` and `9c1cbdda` share `useAction` reads and key them by conversation
- `a99235ce` adds `panelBadges`, `8a812e0e` removes it, and `8d09848d` adds `Rendered`
- `96de0d29` removes the record of a dangling extension link
- `4601a36c` moves automations into the core tier and adds `extensions/entries`
- `b4f0474f` adds the timer helpers, the lint rule `ultimate/no-raw-timer`, and the rule table
- `1fb18e43` puts core-tier extensions in an Always on section
- `f06ad003` adds the Solid toolchain, `0dea5af2` makes the shell Solid, and `256f9cee` removes React facets
- `12baad5c` folds live work across conversations
- `e8175b5c` adds the Diff tab to the right panel
- `b7f76f6c` adds the launcher
- `6baf783f` replaces configuration panels with the Settings page
- `453f6ee8` moves live views into the right panel and Shortcuts and Memory into Settings
- `f9e335ee` replaces side-chat with threads
- `ddc8739a` adds this project's diff-scan extension
- `30849d25` adds the `farewell` extension
- `f7716f03` and `fc183e90` document the `2026.12.3` contract changes (`Release`, `v2Migration`, and `WorkNarratorInput`)
