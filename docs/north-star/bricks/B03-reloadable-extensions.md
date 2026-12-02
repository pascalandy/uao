# B03 Reloadable extensions and surfaces

Status: shipped, at the snapshot. Source: upstream.

Each feature that is not core infrastructure is an extension folder, with a server facet for agent behavior and a web facet for UI (`README.md`). A user or a project adds, replaces, or disables a feature with no change to the core. A surface lets an extension be a full-screen app, with the agent one keystroke away.

Web facets can register code-block renderers by language (`61b25245`). Linked user and project extensions keep their current code and Tailwind styles after a link changes (`4ddbece8`, `027057d3`).

Changes to imported files also reload a linked server facet (`c0c1197c`). Stable `data-ui` attributes let extensions style the app shell (`eb77a9aa`, `28eb9e9c`). Error cards can send an error report to @ultimate (`cf2315bf`).

A web facet goes live through a rebuild of the production bundle, about two seconds after a save (`47c08a50`, `AGENTS.md`). The bundle has source maps, so error reports show resolved stacks (`c5e469ab`). More hooks let extensions theme the shell and the transcript (`6fd731a3`, `1be263cf`). Web facets can fill a `transcript.top` slot (`14953598`) and render inline code spans (`c8cb825d`).

Each extension keeps its tests in `extensions/<name>/test/`. That folder is not part of the extension, so a save there reloads nothing (`c387c88b`, `961fd373`). `disable` can turn off an outside extension that claims the core tier (`0b4c4a0e`).

A web facet can put a badge on any right-panel tab with `panelBadges` (`a99235ce`). With `Rendered`, an extension can draw a part of the UI of another extension again ([Contracts](../../../docs/extensions/contracts.md), `8d09848d`).

Automations joined the core tier. The new core extension `entries` holds the entry kinds that extensions on the two sides of a dependency read, so a reader does not import the writer ([Core tier](../../../docs/extensions/core-tier.md), `4601a36c`, `0e27be80`). The Extensions panel shows core-tier extensions in an Always on section without a switch (`1fb18e43`). A surface can show a badge after its title (`7b2c18d8`). The web SDK adds `ComposerPlaceholder` and `EmptyTranscript` (`f2f72298`, `8504f1e2`). The `diagrams` extension draws `mermaid` code blocks as Unicode box diagrams (`c23dd36a`). A streamed update no longer makes the app and the sidebar draw everything again (`fa11fd0c`).

Web facets are Solid files, `web.solid.tsx`, and they import the web SDK as `@/sdk/solid` ([D046](../decisions/D046-solid-interface.md)). A leftover `web.tsx` loads as an error card that asks for the move (`256f9cee`). The UI kit wraps the controls of `@ui-sdk/solid`, so agents see each control by its name ([B05](B05-agent-tools.md), `ae61fc9c`). Lint requires the kit's Button in a Solid file (`3ef4bcc4`). Markdown has its own streaming Solid renderer (`5d8adac1`). The user drags an edge to resize the sidebar or the right panel (`0a9d0d60`).

Browser-only TypeScript files use `.web.ts`. Files that run on both sides use `.shared.ts` (`e1ac9209`, `2fd30102`).

Lint now enforces more rules on extension code: no comments except contract documentation ([D045](../decisions/D045-code-explains-itself.md)), timers only through `lib/timers.shared.ts` (`b4f0474f`), and a case for each member of a union in a switch (`5d652bb5`). The rules and their checks are in a table in `AGENTS.md` (`b4f0474f`).

## Where it lives

- `extensions/`: the built-ins, each with a README
- `shared/extension-api.ts`: API tokens, the core-tier reader, and `defaultOff`
- `lib/discovery.ts` and `server/extensions.ts`: find and load server facets
- `server/web.ts` and `server/web-build.ts`: build and serve the web bundle
- `server/vite-extensions.ts` and `web/src/extensions.ts`: map and load each web facet
- `web/src/sdk/`: the SDK that web facets import as `@/sdk/solid`
- `web/src/components/ui/`: the UI kit
- `skills/solid-ui/SKILL.md`: the rules for Solid code
- `lint/ultimate.ts` and `scripts/deps.ts`: enforce the boundaries
- `extensions/entries/`: entry kinds that core extensions share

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
- `a99235ce` adds `panelBadges`, and `8d09848d` adds `Rendered`
- `96de0d29` removes the record of a dangling extension link
- `4601a36c` moves automations into the core tier and adds `extensions/entries`
- `b4f0474f` adds the timer helpers, the lint rule `ultimate/no-raw-timer`, and the rule table
- `1fb18e43` puts core-tier extensions in an Always on section
- `f06ad003` adds the Solid toolchain, `0dea5af2` makes the shell Solid, and `256f9cee` removes React facets
