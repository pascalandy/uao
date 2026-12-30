# Glossary

This file defines the names in uao. Each thing has one name, and each name has one meaning. Use these names in the north-star, in commits, and in prompts.

## Reading conventions

- Each entry starts with the name that the north-star uses
- "UI:" and "Code:" give the name in the UI or in code, tools, and stored data, when that name is different
- "Not:" names a thing that readers often confuse with the entry
- The path or SHA in parentheses is the source

## Names

- **Ultimate**: the product that runs. It is the `ultimate` command, the web UI, and the agent @ultimate. Daniel Griesser started it in `HazAT/ultimate` (`9b341af`)
- **uao**: the repository `pascalandy/uao`, which is Pascal's fork of Ultimate. The name means "Ultimate Agent Orchestrator" (`7698625`)
- **Upstream**: Daniel's repository, `HazAT/ultimate`. See [upstream.md](upstream.md)
- **Pi**: Earendil's minimal coding agent. Ultimate shares its logins, models, and settings in `~/.pi/agent` (`docs/running.md`)
- **Subscription login**: a provider login that Pi marks as a subscription, except `anthropic`. Ultimate treats `anthropic` as the pay-per-token Anthropic API, because Claude uses its subscription only through Claude Code. A conversation on a subscription login never falls back to a pay-per-token login (`extensions/models/fallback.ts`). Not: the retired automation terms Subscription or Script trigger
- **Pi Durable**: the library `@earendil-works/pi-durable`. It stores each conversation and its tasks, and it resumes them after a crash (`docs/durability.md`)
- **Model family**: a named model role with a model, a thinking level, and a color. Agent definitions and features use families (`741ec0da`, `lib/families.shared.ts`). Not: a group of related models from a provider
- **Model pin**: a model set directly in an agent definition or a feature setting. A model pin takes precedence over a family (`lib/agents.ts`, `extensions/conversations/summary-model.ts`)
- **Jev**: the TypeSafe model that gives typed judgments, through the optional `classify` extension (`extensions/classify/`)

## Work model

- **Project**: the repository that Ultimate works on. It can be Ultimate's own clone or another repository (`docs/running.md`)
- **Clone**: the checkout of Ultimate's code that the host runs from. Code: `host.ultimateRoot` (`extensions/update/README.md`). Not: the project
- **npm CLI**: the `ultimate@1` package (`--tag app`) that bootstraps a release clone from `durable` or the default branch, installs it, and starts `bin/ultimate.ts` (`cli/README.md`, `0d0ee8d0`, `96db5b93`)
- **Home**: the folder that holds the state of one project, by default under `~/.ultimate/projects/` (`docs/running.md`)
- **Conversation**: one durable transcript with its agent, tools, and tasks (`docs/durability.md`)
- **Branch**: a conversation that @ultimate, another standing agent, or a thread starts for one feature, fix, or experiment. It starts with a fresh context and a handoff (`extensions/lineage/README.md`, `extensions/sidebar/README.md`, `extensions/threads/README.md`). Not: a subagent
- **Handoff**: the first input that carries a branch's task and context. The branch starts with this handoff and a fresh context (`extensions/lineage/README.md`, `extensions/messages/README.md`)
- **Thread**: a full-history fork of a conversation that lets the user explore an idea without interrupting its source (`extensions/threads/README.md`)
- **Project memory**: decisions, facts, and lessons that @ultimate keeps by slug (`extensions/lineage/README.md`)
- **Memory section**: the Settings page section that shows project memory (`extensions/settings/README.md`, `extensions/lineage/README.md`)
- **Recall**: an input hook that adds relevant project memories to @ultimate's context. It uses the optional `classify` extension (`48f2f2e6`)
- **Conclude**: to close a conversation when its work is done. A concluded conversation stays readable and can resume. The @ultimate conversation and other standing agents are never concluded (`AGENTS.md`)
- **Compaction**: a summary of old messages that replaces them in the model context. The old messages stay in storage ([Pi Durable](https://earendil.com/posts/pi-durable/), `docs/settings.md`)
- **Self-compaction**: a conversation's request to compact its own context. Code: `compact`, a deferred tool for top-level conversations (`extensions/lineage/server.ts`). Not: automatic compaction
- **Divergence**: how a result differs from the task as given. Each report and each submission states it, or says "None" (`AGENTS.md`)

## Agents

- **Agent definition**: a Markdown file with frontmatter for an agent's model, tools, and instructions. Built-ins live in `agents/` or an enabled extension's `agents/` folder (`ab959a36`). Early commits call it a "profile" (`703b104`)
- **Agent mark**: the icon and tint of a standing agent, set by `icon` and `tint` in its frontmatter (`17157665`, `lib/marks.shared.ts`)
- **Agents & model families**: the Settings section where the user edits agent definitions and family assignments (`6baf783f`, `extensions/subagents/README.md`). It replaced the Agents tab. Not: the Agent surface
- **Overlay**: an agent definition with the name of an earlier definition and an `addTools` key. It can change settings, add tools, and append text, but it keeps the earlier instructions (`docs/subagents.md`, `9d40a9b`)
- **Deferred tool**: a tool that loads when an agent definition names it, including through an overlay's `addTools` (`lib/agents.ts`, `d3178ff`)
- **Skill**: instructions that an agent reads for a task, stored in `SKILL.md`. A `/skill:name` command adds the named skill to user input (`server/skills.ts`)
- **Top-level agent**: an agent that is not a subagent, such as @ultimate or a coordinator (`docs/worktrees.md`). Only a top-level agent pushes. Not: a subagent
- **@ultimate**: the standing agent that the user talks to. It keeps project memory, starts branches from handoffs, and can start threads (`agents/ultimate.md`, `extensions/lineage/README.md`, `extensions/threads/README.md`). Code: definition ultimate
- **Standing agent**: an agent with one permanent conversation in a project. Nobody concludes it, so it keeps what it learned (`8a1c100`). Code: `resident: true`. Example: @ultimate (`agents/ultimate.md`). Not: the model-free lander (`cfd0e93b`)
- **Coordinator**: the agent that runs a branch. It plans, decides, and verifies. It delegates execution but not judgment (`agents/coordinator.md`). UI: `branch · coordinator`
- **Subagent**: a child conversation that a tool call starts for bounded work. The parent conversation owns the subagent (`extensions/subagents/README.md`). Not: a branch, which has no owner
- **Worker**: a subagent that does one bounded task in its own isolate and makes one focused commit (`agents/worker.md`)
- **Scout**: a read-only subagent for one code question (`agents/scout.md`)
- **Designer**: a subagent for front-end work (`agents/designer.md`)
- **Reviewer**: a read-only subagent that reviews one fixed commit range (`agents/reviewer.md`). A user can also send review comments through the Diff tab (`extensions/diff/README.md`)
- **Adversarial reviewer**: this repository no longer has one (`ba72adfa`)
- **Landing queue**: the durable queue of submissions. Its code lands them one at a time, in order ([D042](decisions/D042-model-free-landing.md))
- **Lander**: the code that processes the landing queue. Its conversation records the log, refuses input, and runs no model (`cfd0e93b`). UI: @lander

## Change and landing

- **Isolate**: a git worktree that belongs to one conversation (`extensions/subagents/README.md`). Code: the extension `workspaces` and the tool `workspace`
- **Submission**: a request to land the tip of an isolate, made with `workspace submit`. The landing queue takes submissions one at a time (`docs/worktrees.md`)
- **Landing**: a submission that passed its configured checks and reached the target branch (`extensions/workspaces/README.md`)
- **Affected tests**: the tests that a change reaches. `pnpm test:affected` runs them, and the lander runs that command (`1e9f8a23`)
- **Change unit**: the work of one conversation in Git. Its commits carry the trailer `Ultimate-Conversation: <n>`. Its isolate uses the Git branch `ultimate/<hash>-<n>` (`extensions/workspaces/workspaces.ts`). See [history.md](history.md#life-of-a-change-unit)
- **Work commit**: a commit that is not a merge ([history](history.md))
- **Trailer**: a `Key: value` line at the end of a commit message. The `bash` tool of Ultimate adds `Ultimate-Conversation: <n>` (`extensions/coding-tools/server.ts`)
- **Landing merge**: the merge commit that the queue makes when integration cannot fast-forward. Its message is `Merge <sha> from #<n> into main` (`extensions/workspaces/lander.ts`). Before `19f960d`, the message named `W<n>`. Not: a merge of `main` into a Git branch
- **Preview**: a separate Ultimate instance that runs one checkout on its own port. Code: the extension `instance` (`extensions/instance/README.md`). [D036](decisions/D036-previews-on-instance-model.md) records its model setting
- **Supervisor**: the small process in `bin/ultimate.ts` that holds the port and the lock, and starts each generation (`docs/running.md`)
- **Generation**: one core process that the supervisor starts. `ULTIMATE_GENERATION` labels it (`docs/running.md`)
- **Swap**: the change from one generation to the next. The supervisor prepares and type-checks the new generation first. If the new generation fails to boot, the supervisor keeps the old generation (`docs/running.md`)
- **Restart**: the tool that requests a swap after a change to `server/` or `shared/` (`AGENTS.md`). Not: a human restart with `pnpm start`, which only a change to `bin/` needs

## Extensions

- **Extension**: a folder that adds agent behavior, UI, or both. A later folder with the same name replaces an earlier one (`extensions/README.md`)
- **Built-in**: an extension in the `extensions/` folder of the clone (`docs/settings.md`)
- **Facet**: one side of an extension. `server.ts` holds agent behavior, and `web.solid.tsx` holds UI. Each facet loads and fails independently (`fff6d4b`, `256f9cee`)
- **Solid**: the UI framework of the web core and of every web facet. It replaced React ([D046](decisions/D046-solid-interface.md))
- **UI kit**: the Solid controls in `web/src/components/ui/` over `@ui-sdk/solid`. Each control reports its name and state to the agent bridge (`ae61fc9c`)
- **Agent bridge**: the one place on each page where the controls of the UI kit list their names and states for agents (`fa9a3b6e`)
- **UI step**: a step of the browser tool that operates a control by its name through the agent bridge (`0fd21054`)
- **Core tier**: the extensions that settings cannot turn off. A core-tier extension depends only on other core-tier extensions (`docs/extensions/core-tier.md`). Code: `tier = 'core'` in `api.ts`
- **Extension API**: a typed contract that one extension provides and another uses. The second extension uses `need` for a required contract or `want` for an optional contract (`docs/extensions/contracts.md`)
- **Point**: a contract that a lower extension declares and a higher extension fills, so that dependencies go one way (`docs/extensions/contracts.md`)
- **Durable event**: a typed fact that an extension appends in the same commit as its cause (`docs/extensions/events.md`)
- **Reactor**: a named handler that reads durable events in order, across crashes (`docs/extensions/events.md`)
- **Document**: typed JSON state that an extension stores with a conversation, in the same commit as the transcript (`docs/durability.md`)
- **Action**: a typed JSON call from the browser or from codemode to a server facet (`docs/extensions/actions.md`)
- **Slot**: a named place in the shell where a web facet adds UI, such as the sidebar or the status line (`docs/extensions/slots.md`)
- **Panel**: a tab in the right panel (`docs/extensions/slots.md`)
- **Surface**: a full-screen app that the user switches to. The Agent surface is the conversation. The agent is accessible with one keystroke on every surface (`790c34e`)
- **Codemode**: Pi Durable's code mode tool. It runs one JavaScript script in a QuickJS sandbox. The script can call tools and read Ultimate's state, and Pi Durable records each nested result (`3603c530`, `extensions/codemode/README.md`)
- **Script-only tool**: a tool that only a codemode script can call, such as `tools.action`, `tools.sql`, or `tools.setDoc` (`extensions/codemode/README.md`)
- **Entries extension**: the core extension that holds the entry kinds that extensions on the two sides of a dependency read (`4601a36c`, `extensions/entries/README.md`)
- **Projects rail**: the switcher at the left edge of the window. It lists each Ultimate that runs on this machine (`f5e963f1`, `extensions/projects/README.md`)
- **MCP**: Model Context Protocol. Ultimate connects external tool servers and exposes them through one `mcp` tool (`5eae312d`, `extensions/mcp/server.ts`)
- **Web bundle**: the production build of `web/` and the enabled web facets that the browser runs. A child process builds it, and open pages switch to a new bundle after a change (`47c08a50`, `server/web.ts`). Not: the Vite dev server, which the browser no longer uses
- **UI change log**: the UI tab of the System surface. It shows the `ui.changed` events: changes to stored UI state by a person or an agent, except `shell.*` keys, with values other than flags, numbers, and null redacted (`45b6719e`, `server/events.ts`)

## Messages and the user

- **Message**: a durable one-way delivery that steers or queues another agent's work. The `message` tool sends it. Agent-to-agent messages have no reply path (`extensions/messages/README.md`)
- **Quote**: a reference to a message that a user can insert into any chat (`64f8f910`)
- **Note**: a message that starts no turn. A recipient reads it with the next input (`extensions/messages/README.md`). Not: a note field in an answer card
- **Starter**: the conversation that called `branch`. Code: a branch's `board.started` document (`extensions/messages/branch.ts`)
- **Report**: the one final answer a helper sends to its caller. A branch report wakes its starter only when no work remains under way (`extensions/messages/README.md`)
- **Steer**: a message that enters a run in progress, after the current tool calls (`extensions/messages/README.md`)
- **Question**: a structured request for a user answer. The `ask` tool puts it in a message with an answer card. The Inbox lists open questions (`extensions/messages/README.md`, `extensions/inbox/README.md`)
- **Question pointer**: an attention note in the standing agent's conversation that links to a branch's open question (`extensions/messages/README.md`)
- **Inbox**: the surface that lists open questions, to-dos, notices, failures, and provided items that wait on the user, oldest first (`extensions/inbox/README.md`)
- **Settings page**: one full-screen surface with collapsible sections that extensions contribute (`extensions/settings/README.md`)
- **Launcher**: the extension that starts, wakes, stops, and restarts local or configured remote Ultimate instances (`extensions/launcher/README.md`)
- **Settle**: to answer or dismiss an open question through @ultimate from the user's words in its chat. Code: `messages.settle` (`7b09649d`)
- **Goal**: one ledger in a conversation for its target, criteria, tasks, and decisions. A goal with `handsOff` on @ultimate is a hands-off goal: it lets @ultimate decide for the user and write a report (`extensions/goal/README.md`)
- **Goal decision**: a choice that @ultimate records for the user during a hands-off goal, with its reason (`extensions/goal/README.md`). Not: a north-star decision
- **Goal report**: the card that records a goal's outcome, criteria, summary, and decisions (`extensions/goal/README.md`). UI: **Hands-off report**. Code: `goal.report`
- **To-do**: an open item for the user or for @ultimate in the Inbox (`extensions/inbox/README.md`)
- **Compact transcript**: the feature that folds background work into expandable runs (`extensions/compact-transcript/README.md`)
- **Work fold**: one expandable run of the compact transcript that holds an agent's tool calls, thinking, and background updates (`extensions/compact-transcript/README.md`, `6444c0bf`)
- **Fast mode**: the priority service tier for selected OpenAI models, families, or agents, chosen with a model, a family, or a definition (`extensions/fast/README.md`, `cf36912d`)
- **Tester**: the ShowMe agent that tries to reproduce a visible finding on a branch preview and records clips before and after a fix (`extensions/showme/README.md`, `930a2c10`). Not: the `tester` extension that runs test commands
- **Diff tab**: the right panel that shows a branch's changes and sends review comments (`extensions/diff/README.md`)
- **Prompt box**: the box that holds a draft, its attachments, and dictation. The composer is a layer around it, with steer, queue, and stop (`72db8020`)
- **Voice input**: microphone recording that becomes unsent text at the cursor of the prompt box. Code: the `dictation` extension (`a0608d3f`, `4533a515`)
- **Goal proposal**: a card from @ultimate that the user presses to start a hands-off goal (`1b9c842a`)
- **Read aloud**: a speaker button on agent messages that plays the whole answer and marks the part being spoken. It consumes the `speech` extension and its voice providers (`e78fefa8`, `3768e5b6`, `extensions/speech/README.md`). Not: the narrator
- **ShowMe**: the extension that records and replays a question walkthrough on a preview (`extensions/showme/README.md`)
- **Wait label**: the label that shows when a conversation has work in progress, an open user question, or a subscribed one-shot timer (`lib/waits.web.ts`, `extensions/messages/README.md`)
- **Narrator**: optional speech for questions, failures, landings, and new branches. It consumes the `speech` extension and its voice providers (`451ac392`, `3768e5b6`, `extensions/speech/README.md`)
- **Push notification**: a Web Push message from the optional `push` extension for a question, a landing, or a failed run of @ultimate. A question's notification can carry Reply and Approve (`ff44988c`, `extensions/push/README.md`)
- **Attachment**: a file that the user adds to a draft. An image goes inline. Another file uploads to the host, and the prompt names its path (`80016496`, `extensions/attachments/README.md`)
- **Installable web app**: the browser app installed on a device's home screen, with standalone display (`web/public/manifest.webmanifest`, `12fd115c`)
- **Project trust**: the user's choice to load a project's `.ultimate/` folder. Until the user chooses, Ultimate uses only the global setup. Code: decision `local` or `global` (`docs/settings.md`)
- **Speech provider**: an extension that supplies a voice to the `speech` extension (`3768e5b6`, `extensions/speech/README.md`)
- **Place link**: a link that opens a place through `#open-` (`21fbdfa1`, `extensions/open/README.md`)
- **Farewell card**: a one-time card above @ultimate's composer that announces the move to Pi Roam and how to stay on this app (`30849d25`, `extensions/farewell/README.md`)

## Background work and records

- **Task**: a unit of work that Pi Durable runs and checkpoints, such as a model request or a tool call ([Pi Durable](https://earendil.com/posts/pi-durable/)). Not: a task in a Goal (`extensions/goal/README.md`)
- **Test run**: one test command that the `test` tool runs as durable background work. The caller receives its result as a later input (`extensions/tester/README.md`)
- **Effect task**: a durable task for an effect outside the store, such as a post or a push. The commit that decides the effect creates it, and it runs at least once (`4dfe1142`, `lib/effect.ts`)
- **Background group**: a process group that `bash` starts with `background: true`. Ultimate records it and stops it after its conversation concludes (`5abd5a39`, `extensions/coding-tools/README.md`)
- **Work cgroup**: the cgroup of one group of work, such as a `bash` call or a preview, under `work/`. `work.memoryMax` caps `work/` as a whole (`f00dd1b6`, `lib/cgroup.ts`)
- **Replay-safe**: a tool that can run again after a crash with no harm. Pi Durable runs an interrupted tool again only when it has this mark (`docs/durability.md`)
- **Automation**: a durable rule that wakes subscribers or shows a prompt bar when its trigger fires. Code: the `automation` tool (`extensions/automations/README.md`)
- **Trigger**: the condition that fires an automation. It is one schedule, domain event, or context threshold (`extensions/automations/README.md`)
- **Pause**: a hold on new tasks for the whole host. Current work finishes, and Play releases the queue (`extensions/pause/README.md`). The user's **Play by itself** setting can release rate-limit pauses ([B12](bricks/B12-human-in-the-loop.md))
- **Trace**: the record of nested calls of services, actions, reactors, and tools, together with the parents of those calls (`docs/extensions/introspection.md`)
- **Summary model**: the small model for titles, summaries, and reply summaries. Code: `summaryModel` (`docs/settings.md`)
- **Compaction nudge**: a prompt bar above `@ultimate`'s composer. It watches only `@ultimate` (`86eb99b5`, `6ff4a3d9`, `extensions/automations/README.md`)
- **Prompt bar**: an automation prompt above a subscriber composer. Its button text is sent as the user (`86eb99b5`, `extensions/automations/README.md`)
- **Update channel**: the release stream that update follows. Stable follows CalVer release tags; nightly follows the default branch (`extensions/update/README.md`)
- **CalVer**: the release version form `vYYYY.M.PATCH`, such as `v2026.12.1` (`lib/calver.ts`, `649b2448`)
- **Keep warm**: optional cache pings for idle @ultimate on Claude Code. They renew an existing cache without transcript entries (`f9d91e85`, `extensions/keep-warm/README.md`)
- **Backup Worker**: the Cloudflare Worker that stores the backups of a user (`extensions/cloud/README.md`). Not: a worker subagent
- **Backup**: an encrypted copy of a project's database, on the user's own backup Worker. `pnpm restore` installs it on another machine (`extensions/cloud/README.md`)
- **Satellite**: a machine that runs a project but never uploads its backups. Code: `cloud.satellite` in user settings (`2bfc6b22`)
- **Remotes**: user settings that map machine and project names to running instance URLs. They permit remote reads and messages without cloud backups (`2a6d9e51`)
- **Tombstone**: a project memory that records a removed or rejected idea and its reason (`63f87af5`)

## North-star terms

- **Brick**: one capability of the system, with its status at the snapshot. See [bricks](bricks/README.md)
- **Decision**: one choice with lasting effect, with its reason and its evidence. See [decisions](decisions/README.md). Not: a goal decision
- **Snapshot**: the commit that the north-star describes. See [upstream.md](upstream.md#snapshot)
- **Era**: a span of days in the history of upstream with one main theme. See [history.md](history.md#eras)
- **Seam**: a place where new behavior attaches with no edit to an upstream file. See [evolution.md](evolution.md#seams)
- **Source**: the owner of an intent. `upstream` is Daniel's project, and `uao` is Pascal's direction ([upstream](upstream.md))

## Retired names

Do not use these names for current things:

- **Board**: the old name of the messages extension (`28d657a`) and of a feed surface that `eeae136` removed
- **Canvas**: a map surface that `deb65f8` removed. The upstream branch `park/canvas` keeps it
- **@sync**, **writer lease**, and **move**: parts of the cloud fleet that `67caeb6` removed
- **Machine home**: the home of @sync on each machine. `1708844` removed it
- **Faux mode**: a demo mode without tokens that `f23e291` removed. Tests still use Pi's faux provider
- **Exclusive commands**: an extension that `89676a2` removed
- **Subscription**: the former name for a script trigger. Automations later removed script triggers (`e099781`, `4e4e4ed6`). Not: a subscription login
- **Automation grant**: approval for an automation to take an action. The system removed grants and the `act` operation (`ef738270`)
- **Report judge**: the Jev choice that decided whether a branch report woke its starter or stayed a note. `b47f302e` removed it
- **Triage**: the model's former decision about whether an upward message should wake @ultimate. State-based rules replaced it (`136d9c01`)
- **Voice mode**: the former name for spoken Side chat. Threads later replaced Side chat (`4ac2d928`, `f9e335ee`)
- **Wire**: the former System tab for recent model requests and responses. `f54d8397` removed it
- **Catch-up**: the former note that told a resumed branch what its siblings did and which target commits were new. `607dd8ca` replaced it with the overlap note
- **Voice** and **GPT-Live**: the former standing agent for live voice and its audio model. Voice mode replaced them, then Side chat replaced voice mode, and Threads replaced Side chat (`1401d351`, `4ac2d928`, `f9e335ee`)
- **React facet**: a `web.tsx` facet. `256f9cee` removed the compat layer that ran it
- **Graveyard**: the short-lived folder for rejected ideas. `63f87af5` replaced it with tombstones in project memory
- **Emergency terminal agent**: the former server-independent recovery agent. `17d186bf` removed `pnpm cli` and `ultimate --cli`
- **Sketch**: a tool that asked a model to draw a small UI and forms. `e6909945` removed it and the `subagent: false` definition field
- **Feature thread**: the former side thread for a branch's traffic in @ultimate's transcript. `050141d2` added it, and `fe08571f` removed it
- **Root**: the former passive project conversation that held the tally and memory. The v2 cut removed the tally role. @ultimate manages the project memory, which stays on conversation 1 (`89780b1b`, `04d60384`). Internal root ids still group related conversations
- **Tally**: the former project record of branch intents, abstracts, notes, and landings. Removed when @ultimate took the project context (`89780b1b`)
- **History page**: the former read-only view of the tally. Removed with the tally (`89780b1b`)
- **Intent**: the former one-line branch label in the tally. Removed with the tally (`89780b1b`)
- **Abstract**: the former conversation summary stored in the tally. Removed with the tally (`89780b1b`)
- **Landing note**: the former tally entry for a landing. Removed with the tally (`89780b1b`)
- **Overlap note**: the former note that a resuming branch received when new target commits touched files it had changed. It named each commit with its trailer and paths (`607dd8ca`). Removed in the v2 cut (`89780b1b`)
- **Chapter**: a named conversation database in a project home. Chapters and chapter switching were removed in favor of one conversation database per project (`e0ff0b7f`)
- **Dream**: the former branch flow that studied a project and prepared a new chapter. Removed with chapters (`e0ff0b7f`)
- **Prepared chapter**: the chapter name and learned lines that Dream prepared. Removed with Dream (`e0ff0b7f`)
- **Side chat**: a temporary read-only fork that Threads replaced (`f9e335ee`)
- **Antigravity**: the former external agent tool and composer integration (`0c6c0488`)
- **Agent Client Protocol (ACP)**: the protocol extension that connected Antigravity to Ultimate. Removed with the Antigravity extension (`0c6c0488`)
- **Plan and Epic**: the former plan extension and its work record. Goals now hold the work ledger (`c6b885b5`)
- **Questions extension**: the former extension for question cards. Messages now stores questions, and the Inbox lists open ones (`4095e3b3`, `96059add`)
- **To-dos and Notices extensions**: the former separate extensions. Their items now appear in the Inbox (`77bbc673`, `96059add`)
- **Review extension**: the former review extension. Diff now shows branch changes and sends review comments (`dd38a6d3`, `extensions/diff/README.md`)
- **Script trigger**: the former trigger that ran a supervised script. Automations now support schedule, event, and context triggers that wake subscribers or show prompt bars (`4e4e4ed6`, `86eb99b5`)
- **Watcher**: the former agent that wrote and repaired a script trigger. Automations no longer run user scripts (`4e4e4ed6`)
- **Notify tool**: the former tool that waited for another conversation to finish. A one-shot automation on the `conversations.answered` event replaced it (`aac991c2`)
- **Reel**: the former slideshow of a branch's screenshots (`68e6a206`)
- **Video ask**: the former tool name. `watch_video` in the returning `video` extension now handles video questions through `gpt-6.3-astra` (`d8a65657`, `extensions/video/README.md`)
- **Viewer**: the former login with separate navigation in a shared instance (`3ddf9b8c`)
- **Presence**: the former view of other people in a shared instance (`3ddf9b8c`)
- **Sender**: the former extension that added writer details to model input (`8baa7d25`)
