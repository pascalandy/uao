# History

This file says how upstream reached the [snapshot](upstream.md#snapshot): its eras, the life of a change unit, and how the rules and the team changed. [upstream.md](upstream.md#differences) records uao's additions since the fork. The [bricks](bricks/README.md) say what each part does, and the [decisions](decisions/README.md) say why.

Each date is an author date, as `git log --date=short` shows it. Each count is for upstream at `f63ee10c`.

## Summary

- Upstream has 5,966 commits from 2026-10-01 to 2026-12-28 (`git rev-list --count f63ee10c`). Of these commits, 1,552 are merges (`git rev-list --count --merges f63ee10c`). The other 4,414 are work commits (`git rev-list --count --no-merges f63ee10c`)
- The 104 author identities include Daniel Griesser (5,495 commits), Maros (42), Juliano Julio Costa (39), Juan (37), James Groat (23), TyronXBL (20), Tobi Lütke (17), Yasuhito Takamiya (14), manueldarveau (13), `Ultimate` (12), Dave Rose (10), and lucian (10) (`git shortlog -sne f63ee10c`)
- The other 92 author identities have one to nine commits each. They include the agent identity `CI` (1) (`git shortlog -sne f63ee10c`)
- 3,863 work commits carry Ultimate's conversation trailer (`git log --no-merges --format='%(trailers:key=Ultimate-Conversation,valueonly)' f63ee10c | rg -c .`). Thus, Ultimate's agents made most of the work (inferred)
- A change unit is the work of one conversation. The trailers name 1,670 change units, and 986 have one commit (`git log --no-merges --format='%(trailers:key=Ultimate-Conversation,valueonly)' f63ee10c | sed '/^$/d' | sort | uniq -c`)

## Eras

Upstream went through seventeen eras. An era is a span of days with one main theme. `git log --format=%ad --date=short f63ee10c | sort | uniq -c` gives the commits of each day. A landing merge puts a change unit on `main` ([Life of a change unit](#life-of-a-change-unit)). A change unit counts in the era of its first work commit. `git log --no-merges --format='%ad %(trailers:key=Ultimate-Conversation,valueonly)' --date=short f63ee10c` gives each unit and its dates. Commits before 2026-10-14 have no trailer, so the table counts no change unit for them. `git log --merges --format='%ad %s' --date=short f63ee10c` gives the dates of the landing shapes defined below.

| Era                                      | Dates (2026)   | Commits | Landing merges | Change units | Decisions              |
| ---------------------------------------- | -------------- | ------: | -------------: | -----------: | ---------------------- |
| 1 Foundation                             | 10-01 to 10-02 |      89 |              0 |            0 | D001 to D009           |
| 2 Parallel work                          | 10-03 to 10-11 |      63 |              0 |            0 | none                   |
| 3 Delivery path                          | 10-12 to 10-13 |     189 |             11 |            0 | D010 to D012           |
| 4 Conversation tree                      | 10-14 to 10-16 |     217 |             11 |           76 | D013 to D015           |
| 5 One front door                         | 10-17 to 10-18 |     289 |             21 |          121 | D016 to D024           |
| 6 Boundaries                             | 10-19          |     168 |             14 |           44 | D025, D026             |
| 7 Memory and backups                     | 10-20 to 10-21 |     172 |             15 |           53 | D027 to D029           |
| 8 Recoverable work                       | 10-22 to 10-24 |     398 |             56 |          130 | D030, D031, D036, D037 |
| 9 Ordinary work                          | 10-25 to 11-01 |     465 |             77 |          184 | D038 to D044           |
| 10 Outside contributions                 | 11-02 to 11-13 |     417 |             83 |          174 | none                   |
| 11 Enforced rules                        | 11-14 to 11-18 |     366 |             42 |           92 | D045                   |
| 12 Solid interface                       | 11-19 to 11-27 |   1,445 |            127 |          326 | D046                   |
| 13 One-way messages                      | 11-28 to 12-01 |     494 |             82 |          130 | D031, D041 revised     |
| 14 Visible agent work                    | 12-02 to 12-07 |     306 |             40 |           69 | D031 revised           |
| 15 Distilled                             | 12-08 to 12-15 |     545 |             42 |          177 | D047 to D051           |
| 16 Release 2026.12.2 and extensions      | 12-16 to 12-24 |     244 |             52 |           75 | D031, D049 revised     |
| 17 Move to Pi Roam and release 2026.12.3 | 12-25 to 12-28 |      99 |             26 |           19 | D016 revised           |

The sync of 2026-11-09 adds 177 work commits and 105 merges (`git rev-list --count --no-merges d0a2e17b..32e45c95`, `git rev-list --count --merges d0a2e17b..32e45c95`). Its commits dated up to 2026-11-01 go to era 9. Some author dates precede the old snapshot date because those commits reached upstream later (`8db6c877`, `01d0a9ed`, `db1d8d12`). Era 10 starts on 2026-11-02, when outside pull requests began to land in large numbers ([Outside contributions in the November 9 sync](#outside-contributions-in-the-november-9-sync)).

The sync of 2026-11-11 adds 32 work commits and 17 merges (`git rev-list --count --no-merges 32e45c95..11c89136`, `git rev-list --count --merges 32e45c95..11c89136`). All 49 commits are dated 2026-11-09 or 2026-11-10, so they go to era 10 (`git log --format=%ad --date=short 32e45c95..11c89136 | sort | uniq -c`).

The sync of 2026-11-18 adds 270 work commits and 156 merges (`git rev-list --count --no-merges 11c89136..6b6d88b6`, `git rev-list --count --merges 11c89136..6b6d88b6`). Its commits dated up to 2026-11-13 go to era 10, and the later ones start era 11 (`git log --format=%ad --date=short 11c89136..6b6d88b6 | sort | uniq -c`). Four of them have author dates of 2026-11-10 or earlier, because their pull requests landed later (`1ccebc60`, `bc938b06`, `e4a143e3`, `e59a9873`). Era 11 starts on 2026-11-14, when upstream put its rules for code into lint and a rule table ([Era 11](#era-11-enforced-rules)).

The sync of 2026-11-25 adds 936 work commits and 225 merges (`git rev-list --count --no-merges 6b6d88b6..e8abe7f1`, `git rev-list --count --merges 6b6d88b6..e8abe7f1`). Its 67 commits dated 2026-11-16 to 2026-11-18 go to era 11, and the later ones start era 12 (`git log --format=%ad --date=short 6b6d88b6..e8abe7f1 | sort | uniq -c`). Era 12 starts on 2026-11-19, when upstream began to move its interface from React to Solid ([Era 12](#era-12-solid-interface)).

The sync of 2026-12-02 adds 623 work commits and 213 merges (`git rev-list --count --no-merges e8abe7f1..d872c7e0`, `git rev-list --count --merges e8abe7f1..d872c7e0`). Its 347 commits dated 2026-11-24 to 2026-11-27 continue era 12. The other 489 commits, dated 2026-11-28 to 2026-12-01, start era 13 (`git log --format=%ad --date=short e8abe7f1..d872c7e0 | sort | uniq -c`). Era 13 starts with the one-way message model (`e8fc99c6`, [D041](decisions/D041-state-based-waking.md)).

The sync of 2026-12-09 adds 226 work commits and 87 merges (`git rev-list --count --no-merges d872c7e0..0634e2ec`, `git rev-list --count --merges d872c7e0..0634e2ec`). Four commits dated 2026-11-26 continue era 12, and five dated 2026-12-01 continue era 13. The other 304 commits are dated 2026-12-02 to 2026-12-09 (`git log --format=%ad --date=short d872c7e0..0634e2ec | sort | uniq -c`). Of these, 298 start era 14. The six commits dated 2026-12-08 and 2026-12-09, such as `ba72adfa` and `0116377c`, count in era 15 since the December 16 sync defined it. Era 14 makes agent work more visible through preview walkthroughs, ACP delegation, and subagent call records (`773cdf7a`, `c464a645`, `e06d046a`).

The sync of 2026-12-16 adds 362 work commits and 145 merges (`git rev-list --count --no-merges 0634e2ec..601de180`, `git rev-list --count --merges 0634e2ec..601de180`). Its seven commits dated 2026-12-07 continue era 14. The other 500 commits are dated 2026-12-08 to 2026-12-15 and go to era 15 (`git log --format=%ad --date=short 0634e2ec..601de180 | sort | uniq -c`). Era 15 starts on 2026-12-08 with the first step of the v2 plan, whose theme is to delete code (`f8da56a5`, [Era 15](#era-15-distilled)).

The sync of 2026-12-23 adds 157 work commits and 102 merges (`git rev-list --count --no-merges 601de180..62e250ce`, `git rev-list --count --merges 601de180..62e250ce`). One commit dated 2026-12-06 continues era 14, 37 commits dated 2026-12-11 to 2026-12-15 continue era 15, and the other 221 commits dated 2026-12-16 to 2026-12-22 start era 16 (`git log --format=%ad --date=short 601de180..62e250ce | sort | uniq -c`).

The sync of 2026-12-30 adds 70 work commits and 54 merges (`git rev-list --count --no-merges 62e250ce..f63ee10c`, `git rev-list --count --merges 62e250ce..f63ee10c`). Two commits dated 2026-12-08 and 2026-12-11 continue era 15, 23 commits dated 2026-12-19 to 2026-12-24 continue era 16, and the other 99 commits dated 2026-12-25 to 2026-12-28 start era 17 (`git log --format=%ad --date=short 62e250ce..f63ee10c | sort | uniq -c`). Era 17 starts on 2026-12-25 when upstream points Pi Roam users to the `roam` branch (`c7b111c3`, [Era 17](#era-17-move-to-pi-roam-and-release-2026123)).

### Era 1: Foundation

Daniel builds a durable host that edits its own code. Extensions form its UI.

- Added:
  - layer table (`9b341af`, [D001](decisions/D001-reload-by-layer.md))
  - Pi Durable host (`692ca8f`, [B01](bricks/B01-durable-conversations.md))
  - supervisor swap (`e3f76bb`, [B02](bricks/B02-self-change-while-running.md))
  - web facets and surfaces (`fff6d4b`, `790c34e`, [B03](bricks/B03-reloadable-extensions.md))
  - codemode (`1a0453c`, [B05](bricks/B05-agent-tools.md))
  - subagents in isolates (`a300225`, `1c10440`, [B09](bricks/B09-coordinators-and-subagents.md))
  - project setups only after trust (`1135742`, `a5fe6b8`, [B06](bricks/B06-project-specialization.md))
- Reworked: commands, agent definitions, and model login move from the core into extensions (`98a9f64`, `1b48020`, `ecc5a3d`)
- Removed: `bouncy-ball`, a reload test extension (`844198e`)

### Era 2: Parallel work

Conversations run in parallel in one project. Each boundary has an owner.

- Added:
  - top-level conversations aware of each other (`59f065b`)
  - automations (`3ad26d3`, [B13](bricks/B13-background-work.md))
  - owner-only Tailscale access (`a5adb0f`, [B16](bricks/B16-remote-backup-update.md))
  - `integrate-ultimate` skill (`248b25f`)
- Reworked:
  - durable tasks for isolate land and discard (`7ed6c04`)
  - project settings wait for the trust choice (`024ff05`, [D009](decisions/D009-trust-before-project-setup.md))
- Removed: the native Claude Code provider moves to Git branch `feature/claude-code` (`52f6b52`)

### Era 3: Delivery path

The work of an isolate gets a path to `main` through checks and a push.

- Added:
  - isolates for any conversation (`ce5839e`, [B10](bricks/B10-isolates-previews-lander.md))
  - push permission (`219dad1`, [D010](decisions/D010-push-without-asking.md))
  - landing queue (`5c36dcd`, [D011](decisions/D011-lander-queue.md))
  - commit trailer (`ef3591a`)
  - fixed review team (`1772c50`)
  - Canvas (`9c129ad`)
  - Claude Code CLI provider (`787b454`, [B04](bricks/B04-models-and-providers.md))
- Reworked:
  - isolates move into the workspaces extension (`a8acb1b`)
  - visible results get cards (`67d1b54`, [D012](decisions/D012-design-visible-results.md))
- Removed: Claude Code reviewers. Native reviewers replace them (`a7a47e8`)

### Era 4: Conversation tree

A project's conversations form a tree that its root records.

- Added:
  - branches and notes (`99c76b2`, [B07](bricks/B07-conversation-tree.md), [D013](decisions/D013-branch-is-not-subagent.md))
  - standing lander (`ef88374`)
  - landing notes and catch-up (`2166faa`, `04e5be3`)
  - abstracts (`fc99691`)
  - divergence (`7d29e8f`)
  - one review lead (`79cef07`)
- Reworked:
  - one root becomes several roots (`bbb0e3e`), and then the roots become tallies that run no turns (`00cdf3a`, [D015](decisions/D015-root-is-a-tally.md))
  - tests split into fast and browser runs (`d48d30a`)
  - the lander checks drop the tests for a time, and then run them again in one parallel group (`58250b7`, `c09e551`)
- Removed: Canvas (`deb65f8`, [D014](decisions/D014-remove-canvas.md)), exclusive commands (`89676a2`), and scout and researcher definitions (`638ccf9`)

### Era 5: One front door

The user talks to @ultimate. Standing agents and messages do the rest.

- Added:
  - standing agents (`8a1c100`, [B08](bricks/B08-ultimate-and-standing-agents.md), [D019](decisions/D019-standing-agents.md))
  - durable messages (`986ca6c`, [B11](bricks/B11-notes-and-messages.md))
  - personal layer (`ec5dfad`, [D018](decisions/D018-own-personal-layer.md))
  - extension APIs and durable events (`f466038`, `7463db5`, [D024](decisions/D024-typed-contracts-core-tier.md))
  - call trace (`2bf6879`, [B14](bricks/B14-everything-on-record.md))
  - `lib/` (`2a79f3b`)
- Reworked:
  - questions get proposals (`bf94a30`, [D017](decisions/D017-questions-get-proposals.md))
  - work fits its size (`25d180d`, [D020](decisions/D020-size-the-work.md))
  - updates become notes (`304e47e`, [D021](decisions/D021-updates-are-notes.md))
  - only @ultimate messages the user (`4d3605e`, [D022](decisions/D022-route-through-ultimate.md))
  - tally named "context" in the UI (`b99106e`, [D023](decisions/D023-context-and-tally.md))
  - the cloud copies conversations (`8b5d5ac`), then adds a writer lease and project moves between machines (`d8f80cb`)
  - Ultimate becomes a personal project (`e445117`, [D016](decisions/D016-personal-project.md))
- Removed: Board surface (`eeae136`) and manual conversation creation (`64f3bc4`)

### Era 6: Boundaries

Extensions get enforced boundaries. The work of the agents goes on record.

- Added:
  - core tier (`0edd691`)
  - System stream, a paged list of events and calls (`06cf3f3`)
  - assessment (`f0d80a3`, [D025](decisions/D025-assess-first.md))
  - Review (`f074882`, [B12](bricks/B12-human-in-the-loop.md))
  - emergency terminal agent (`56b0e1c`)
- Reworked:
  - stable system prompt (`803cbee`, [D026](decisions/D026-stable-system-prompt.md))
  - the transcript opens on recent content. It loads older pages when the reader scrolls (`70646c7`)
  - the cloud no longer serves conversations (`c9cc95e`)
- Removed: the single-process event bus (`afa5377`)

### Era 7: Memory and backups

Branches start from project memory. The cloud keeps only backups.

- Added:
  - pause and rewind (`3aa830b`, `4603cb9`)
  - project memory (`4c1b652`, [D029](decisions/D029-branches-start-from-memory.md))
  - to-dos (`0328cac`)
  - clone updates (`a8fba5e`)
  - subscriptions (`656db80`)
- Reworked:
  - project code needs a coordinator branch (`6dfc9e8`, [D027](decisions/D027-project-code-through-branches.md))
  - overlays extend built-in definitions (`9d40a9b`)
  - the cloud keeps only backups (`67caeb6`, [D028](decisions/D028-cloud-only-backs-up.md))
- Removed: model evaluations (`d9ae72d`), @sync, the writer lease, and project moves (`67caeb6`)
- Also removed: a home's standby state (`0146ec6`) and machine home (`1708844`)

### Era 8: Recoverable work

Background work gets supervision and recovery. The history of a home gets chapters.

- Added:
  - supervised process groups (`9b55a58`)
  - parked tasks (`6a3f41a`)
  - watchdog for failed runs (`fb51fea`)
  - project subscriptions (`8cc313c`)
  - side chats (`34c3633`)
  - dreams and chapters (`34c001a`, `4c94093`, [B15](bricks/B15-dreams-and-chapters.md))
  - structured questions on messages, including a comment field on each answer card (`de87bde`, [B12](bricks/B12-human-in-the-loop.md))
  - built-in skills for extensions, UI previews, and UI verification (`bc3a786`, [B06](bricks/B06-project-specialization.md))
  - event and context triggers for automations (`a7f32b5`, [B13](bricks/B13-background-work.md))
  - user grants for dreams, compaction, and chapter switches (`d6c9628`, [B13](bricks/B13-background-work.md), [B15](bricks/B15-dreams-and-chapters.md))
  - server records of context use (`ed0bb8a`, [B14](bricks/B14-everything-on-record.md))
  - hands-off goals with goal decisions and a goal report (`001a193d`, `65a251f`, `a1b3c01`, [B12](bricks/B12-human-in-the-loop.md), [D037](decisions/D037-goals-delegate-approvals.md))
  - dreams after @ultimate's compaction, with checked chapter changes and continuation of its work (`6c1c6bc`, `4195ad4`, [B15](bricks/B15-dreams-and-chapters.md))
  - agent calls for backups and clone updates (`d3178ff`, [B16](bricks/B16-remote-backup-update.md))
  - self-compaction beyond @ultimate, with a wake-up for each request (`d3178ff`, `4a6aab5`, [B01](bricks/B01-durable-conversations.md))
- Reworked:
  - Pi moves to 1.4.0 (`d7dd683`)
  - Board extension becomes `messages` (`28d657a`)
  - a project keeps one root (`86ed900`)
  - eight built-ins are off by default (`5323967`, [D031](decisions/D031-resource-built-ins-off.md))
  - subscriptions become script triggers in automations, under one ledger and UI (`e099781`, `9dd221c`, [B13](bricks/B13-background-work.md))
  - the branch tool applies the coordinator definition's model and thinking level (`8ff34aa`, [B09](bricks/B09-coordinators-and-subagents.md))
  - previews use the `instance.model` setting (`a4843af`, [D036](decisions/D036-previews-on-instance-model.md))
  - agents avoid repeated tests on an unchanged tree (`1c8a97e`, [B09](bricks/B09-coordinators-and-subagents.md))
  - messages become separate modules, and a message to an agent can answer its earlier request (`2941024`, `b956232`, [B11](bricks/B11-notes-and-messages.md))
  - retryable rate limits pause the host (`a63e2fb`, `787fa1a`, [B12](bricks/B12-human-in-the-loop.md))
  - Play by itself releases rate-limit pauses (`d3178ff`, `4a6aab5`, [B12](bricks/B12-human-in-the-loop.md))
  - the **Agents tab** saves overlays and keeps their `addTools` (`d3c39fd`, `ba7984e`, [B06](bricks/B06-project-specialization.md))
  - coordinator branches receive deferred tools from overlays (`d3178ff`, [B09](bricks/B09-coordinators-and-subagents.md))
  - the watchdog reports idle branches sooner, and coordinators stop only for completion, a block, or a promised wake-up (`a7495cb`, [B09](bricks/B09-coordinators-and-subagents.md))
  - repeated cards and relative-time helpers use SDK exports (`0104d7a`, [B03](bricks/B03-reloadable-extensions.md))
  - the answer card's Undo countdown works on phones (`93dbff1`, [B12](bricks/B12-human-in-the-loop.md))
  - the title bar and conversation transitions change (`09d1ae5`, `7113b4f`)
- Removed:
  - root tools `new_root`, `seed_tally`, and `compact_tally` (`86ed900`)
  - faux mode (`f23e291`, [D030](decisions/D030-previews-on-real-models.md))
  - the separate subscriptions extension and agent definition (`e099781`, [B13](bricks/B13-background-work.md))
  - question extraction by the summary model (`de87bde`, [B12](bricks/B12-human-in-the-loop.md))

Additional work on October 24 completes era 8:

- Added: satellites (`2bfc6b22`), the installable web app (`12fd115c`), cache warming (`f9d91e85`), and voice input (`a0608d3f`)
- Added: the onboarding walkthrough (`79107fdd`, [B08](bricks/B08-ultimate-and-standing-agents.md))
- Reworked: dreams start before compaction (`09008b66`), at 70% context by default (`1353fb6b`)
- Reworked: Update ships on and offers a coordinator merge for a diverged clone (`7f011b47`, [B16](bricks/B16-remote-backup-update.md))
- Reworked: write and edit calls stream their arguments (`fbfe98ce`), and later Claude Code tools preserve the cached prefix (`dec99d5e`)

### Era 9: Ordinary work

New input and remote access join the existing workflow. Dreams, messages, and landings use fewer special agent roles (inferred from `be1608a7`, `136d9c01`, and `cfd0e93b`).

- Added:
  - live voice through the standing Voice agent (`f3b257b6`, [B12](bricks/B12-human-in-the-loop.md))
  - recall of relevant project memories (`48f2f2e6`, [B07](bricks/B07-conversation-tree.md))
  - read-only status for dashboards (`ca5dec4c`, `6b44de7b`, [B14](bricks/B14-everything-on-record.md))
  - remotes without cloud backups and machine selection (`2a6d9e51`, `197a3e3f`)
  - configurable worktree layout and commands (`2affc7ad`, `3b71cca5`)
  - the goal reminder (`64f94443`) and the idle dream trigger (`6c37a236`)
  - extension-owned agent definitions (`ab959a36`) and setup adaptation (`710be091`, [B06](bricks/B06-project-specialization.md))
  - declared secrets and provider-auth coverage (`457c5a53`, `07172eed`)
- Reworked:
  - model selection follows confirmed logins and protects subscription logins (`21ff1b3f`, `fa6830aa`, [D038](decisions/D038-models-follow-logins.md))
  - the contribution policy permits selected core improvements and keeps feature PRs as references (`465cf344`, [D016](decisions/D016-personal-project.md))
  - dreams become ordinary branch work, with only preparation and chapter changes in code (`be1608a7`, [D040](decisions/D040-dream-as-ordinary-work.md))
  - upward updates become notes; finished branches send waking reports (`136d9c01`, [D041](decisions/D041-state-based-waking.md))
  - a model-free lander concludes landed branches unless work remains under way; a concluded branch wakes its starter and frees its eligible checkout (`cfd0e93b`, [D042](decisions/D042-model-free-landing.md))
  - History and Memory become separate reading views (`76eaa574`, `21669aa1`)
  - task groups name work and deliveries (`b3462787`, `03d967f4`)
  - draft images survive reloads (`4eb6a626`), and transcript stretches fold intermediate steps (`ebb71f13`)
  - sounds follow agent actions and landings (`06a706bb`, `76ea0ae7`, `09befdd5`)
  - browser tabs share one event stream (`27e615d0`, `70f56ce5`)
  - final rate-limit failures no longer pause the host again (`9e3164f5`)
- Removed:
  - automation grants and `act` (`ef738270`, [D039](decisions/D039-remove-automation-grants.md))
  - the lineage branch action, leaving the messages tool as the agent entry point (`dbb79677`)
  - the minimap and its graveyard folder, replaced by project-memory tombstones (`6dfcf451`, `63f87af5`)
  - lander agent definitions, `workspace land`, and the deploy handoff (`cfd0e93b`)
  - the unused emergency terminal agent (`17d186bf`, [B02](bricks/B02-self-change-while-running.md))

The November 1 snapshot extends this era:

- Added:
  - model families and one Agents panel for their assignments (`741ec0da`, `490f88b2`, [D043](decisions/D043-model-families.md))
  - MCP servers through one tool, transport recovery, and configured secret declarations (`5eae312d`, `16a71d81`, `90fa141d`, [B05](bricks/B05-agent-tools.md))
  - Sketch UI and forms, then a separate Sketch model definition (`a7ab9797`, `b2f7043f`, [B05](bricks/B05-agent-tools.md))
  - narration for questions, failures, landings, and new branches (`451ac392`, [B12](bricks/B12-human-in-the-loop.md))
  - standing agent icons and tints in frontmatter (`17157665`, [B06](bricks/B06-project-specialization.md))
  - stable shell attributes for theme extensions and error reports to @ultimate (`eb77a9aa`, `cf2315bf`, [B03](bricks/B03-reloadable-extensions.md))
  - image drops in the composer (`3fa3753c`, [B12](bricks/B12-human-in-the-loop.md))
- Reworked:
  - branches ask the user after @ultimate weighs in; @ultimate sees pointers and answer notes (`5014cc55`, [D044](decisions/D044-branches-ask-the-user.md))
  - @ultimate's final answers return to all eligible reporting branches in the run (`dce7b5cf`, `aaa55768`, [D041](decisions/D041-state-based-waking.md))
  - @ultimate can settle open cards from the user's words in its chat (`7b09649d`, [B12](bricks/B12-human-in-the-loop.md))
  - new conversations preserve configured defaults without a login (`4497cb74`, [D038](decisions/D038-models-follow-logins.md))
  - previews use private copies of user configuration and a family assignment (`1efbcb19`, `d6f3657a`, [B10](bricks/B10-isolates-previews-lander.md))
  - project and agent-model facts come from current manifests and definitions, not memory (`08d193b3`, [B08](bricks/B08-ultimate-and-standing-agents.md))
  - the Plan panel shows epics without plan tasks by their criteria (`34624b5d`, [B07](bricks/B07-conversation-tree.md))
  - Update reports an owed core restart after a landing or clone change (`fe5907cd`, [B02](bricks/B02-self-change-while-running.md))
  - linked server facets reload after imported file changes (`c0c1197c`), and browser waits survive reloads (`cf4b7b1b`)
  - memory extraction gets a larger output budget (`5b4de93a`), and trace rows name shell exit codes (`5edd9810`)
  - PRs are welcome as shared ideas; core merges remain exceptions (`5524835f`, [D016](decisions/D016-personal-project.md))
- Removed:
  - per-model concurrency caps, added with families and removed before the snapshot (`741ec0da`, `a0b75c9e`)
  - feature threads, added and removed within this range (`050141d2`, `fe08571f`)
  - untyped service registration and the supervisor's service report (`6e9cd78d`)
  - unused transcript grouping and intro contributions (`49456b0c`, `7194ccfa`)

The November 9 sync adds 41 commits to this era, 38 of them dated 2026-11-01 (`git log --format=%ad --date=short d0a2e17b..32e45c95 | rg -c 2026-11-01`). These are the main changes:

- Added:
  - a pinned header with the current prompt and its changes since the last dismissal (`507b378f`, [B12](bricks/B12-human-in-the-loop.md))
  - the summary history of a branch on a sidebar hover (`870a0217`, [B07](bricks/B07-conversation-tree.md))
  - subagents made on the fly from a label, a family or a model, and instructions (`6b0fb859`, [B09](bricks/B09-coordinators-and-subagents.md))
  - a `transcript.top` slot for extensions (`14953598`, [B03](bricks/B03-reloadable-extensions.md))
- Reworked:
  - a small helper process starts child processes, and git and transcript streams stop blocking the host (`4b314408`, `5c610524`)
  - the conversation list re-renders only the conversations that changed (`830a36c1`, [B14](bricks/B14-everything-on-record.md))
  - automated browsers never steer the user's tabs (`0040f365`, [B05](bricks/B05-agent-tools.md))
  - `images: "latest"` covers only the current turn (`6cc90767`)
- Removed: Sketch and the `subagent: false` definition field (`e6909945`, [B05](bricks/B05-agent-tools.md))

Tobi Lütke's `d3c39fd` reached `main` through [HazAT/ultimate#2](https://github.com/HazAT/ultimate/pull/2). Its merge commit `1b62f6b` has a GitHub subject, not a landing-queue subject, and carries trailer `360463` (an Ultimate conversation).

### Outside contributions in the November 1 sync

These merged PRs are core fixes or extension improvements, consistent with the exception in D016 (inferred from the changes below). A merge can include a later adjustment:

| PR                                               | Change at the snapshot                                                                                                                  | Work commit and merge                                      |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [#35](https://github.com/HazAT/ultimate/pull/35) | macOS process groups, storage-lock identity, Git diagnostics, and portable fixtures. The harness later passes the start time explicitly | `f3ba79d3`, `6dd1aa58`, `e0d3f822`, `ba62f6c6`, `91f1fde4` |
| [#36](https://github.com/HazAT/ultimate/pull/36) | Preserve existing commit attribution when a commit is rewritten                                                                         | `df00cf20`, `546cb645`                                     |
| [#37](https://github.com/HazAT/ultimate/pull/37) | Prompt-level decision-card instruction merged, then removed in favor of each agent's instructions                                       | `247df3a8`, `194b556a`, `ec027220`                         |
| [#38](https://github.com/HazAT/ultimate/pull/38) | Keep the Tailscale URL above the local URL in the dashboard                                                                             | `fc77dee5`, `f5429d76`                                     |
| [#40](https://github.com/HazAT/ultimate/pull/40) | Larger memory output budget and shared limits. A later commit removes repeated limits                                                   | `5b4de93a`, `56b7fb6e`, `aa2f79da`                         |
| [#41](https://github.com/HazAT/ultimate/pull/41) | Send a held answer when the page is left during Undo                                                                                    | `46d0054d`, `2cc2b696`                                     |
| [#42](https://github.com/HazAT/ultimate/pull/42) | Recover released checkouts and preserve live descendants. The additional lander conclusion guard was removed                            | `27f9d781`, `43385153`, `1a0541ee`                         |
| [#43](https://github.com/HazAT/ultimate/pull/43) | A stale test-folder sweep failure no longer fails the test run                                                                          | `2789f8b8`, `af3d3996`                                     |
| [#48](https://github.com/HazAT/ultimate/pull/48) | Stable `data-ui` attributes for theme extensions                                                                                        | `eb77a9aa`, `28eb9e9c`, `f05016b6`                         |

No merged PR numbered 39 or 44 to 47 is present in that sync's history. `git log --merges --format='%h %s' 17d186b..d0a2e17b` lists the merges, including `pr-*` subjects.

### Era 10: Outside contributions

Outside pull requests land almost every day. The web UI becomes a production bundle, and the host gets safer defaults. The November 9 sync merges 44 outside pull requests, against nine in the November 1 sync. All but #49 land in this era ([table below](#outside-contributions-in-the-november-9-sync)). The November 11 sync merges four more ([table](#outside-contributions-in-the-november-11-sync)). The November 18 sync merges 60 more, in eras 10 and 11 ([table](#outside-contributions-in-the-november-18-sync)).

- Added:
  - Pi 1.5.0, with Pi's `pi-schema` for tool schemas (`669df90a`, `0bb05358`, [B01](bricks/B01-durable-conversations.md))
  - a production web bundle that a child process builds, in place of the Vite dev server (`47c08a50`, [B02](bricks/B02-self-change-while-running.md), [D001](decisions/D001-reload-by-layer.md))
  - attachments of any file, and image resize in the browser (`80016496`, `6bae2586`, [B12](bricks/B12-human-in-the-loop.md))
  - Web Push notifications, off by default, and a share target, always on (`ff44988c`, `extensions/push/README.md`, [B12](bricks/B12-human-in-the-loop.md))
  - Wire, the raw record of model calls, off by default (`9b8f1866`, `c16450c9`, [B14](bricks/B14-everything-on-record.md))
  - prompt-cache rebuilds in the transcript (`c30582af`, [B14](bricks/B14-everything-on-record.md))
  - a security policy (`c21f2d6d`, [B16](bricks/B16-remote-backup-update.md))
  - Claude Code model discovery (`983ad978`, [B04](bricks/B04-models-and-providers.md)) and an optional family in the branch tool (`0c176481`, [B09](bricks/B09-coordinators-and-subagents.md))
  - token weight on landing cards and `pnpm weigh` (`f7ba0607`, [B10](bricks/B10-isolates-previews-lander.md))
- Reworked:
  - previews get their own `HOME`, land on their own branch, and never push (`8f67613f`, `d1fe28fb`, [B10](bricks/B10-isolates-previews-lander.md))
  - Chromium runs with its sandbox, and other sites cannot frame the UI (`dbe9bb50`, `751b5e44`, `dcd6d4b8`, [B05](bricks/B05-agent-tools.md), [B16](bricks/B16-remote-backup-update.md))
  - Update restarts the host when facets fail against an old core, and loads wait for installs (`f20cc792`, `1441b930`, [B02](bricks/B02-self-change-while-running.md))
  - a branch's result reaches the agent whose request it worked on (`71582661`, [B11](bricks/B11-notes-and-messages.md))
  - the catch-up reads the target's first-parent history, and each landing merge carries its trailer (`29b5223d`, `9a79b7f9`, [B07](bricks/B07-conversation-tree.md))
  - the phone layout runs rows edge to edge, with the composer as a sheet (`1be263cf`, [B12](bricks/B12-human-in-the-loop.md))
  - ten built-ins ship off by default (`ff44988c`, `c16450c9`, [D031](decisions/D031-resource-built-ins-off.md))
  - a person's own family choices apply over the project's team settings (`885ee383`, [B04](bricks/B04-models-and-providers.md))
  - each extension's tests move into `extensions/<name>/test/` (`c387c88b`, [B03](bricks/B03-reloadable-extensions.md))
  - the extension guide splits into topic files under `docs/extensions/` (`729f493c`)
- Removed:
  - the architecture diagrams and the unused `review/ui.tsx` (`a1a53d4e`)
  - the Pi coupling check from the e2e suite, which `pnpm check` now runs (`770b0243`)

### Outside contributions in the November 9 sync

Each row is a merged outside pull request. `git log --merges --format='%h %s' d0a2e17b..32e45c95` lists the merges. Most land through a `Merge branch 'pr-<n>'` merge into a coordinator's Git branch, or through a `Merge PR #<n>` merge. A coordinator can adjust the change before it lands (inferred from `dcd6d4b8` and `7b7c58af`):

| PR                                                 | Change                                                              | Work commit and merge  |
| -------------------------------------------------- | ------------------------------------------------------------------- | ---------------------- |
| [#49](https://github.com/HazAT/ultimate/pull/49)   | Keep `/bin` on the Tailscale fixture's `PATH` on macOS              | `8db6c877`, `e02d43d4` |
| [#54](https://github.com/HazAT/ultimate/pull/54)   | Send on Cmd or Ctrl and Enter on touch devices                      | `b5bf77b1`, `7ed415ab` |
| [#55](https://github.com/HazAT/ultimate/pull/55)   | A larger Send button on touch devices                               | `db9f1a8a`, `02025706` |
| [#56](https://github.com/HazAT/ultimate/pull/56)   | Clarify configured landing checks and push                          | `ce3f14f9`, `98e03e95` |
| [#57](https://github.com/HazAT/ultimate/pull/57)   | Let the supervisor coordinate a systemd shutdown                    | `eade452f`, `38cbbfa1` |
| [#58](https://github.com/HazAT/ultimate/pull/58)   | The pinned prompt asks only after its conversation is known         | `61f6f7c2`, `3b85ec12` |
| [#59](https://github.com/HazAT/ultimate/pull/59)   | Find Google Chrome and older Playwright Chromium on macOS           | `cb5d3d69`, `679139b1` |
| [#60](https://github.com/HazAT/ultimate/pull/60)   | Name the OS in the prompt's environment section                     | `4cfb00c9`, `94a1bd01` |
| [#61](https://github.com/HazAT/ultimate/pull/61)   | Compact by context window, not model name                           | `3d922572`, `ee46cf01` |
| [#62](https://github.com/HazAT/ultimate/pull/62)   | Let compaction summaries use the model's output limit               | `596530bf`, `3d043ec5` |
| [#63](https://github.com/HazAT/ultimate/pull/63)   | Show a notice when a background compaction fails                    | `c3d5a2ea`, `fd470822` |
| [#65](https://github.com/HazAT/ultimate/pull/65)   | Disable Claude Code CLI auto-memory by default                      | `0ac012e7`, `876d94b8` |
| [#69](https://github.com/HazAT/ultimate/pull/69)   | Let `disable` turn off outside extensions that claim the core tier  | `0b4c4a0e`, `d562c935` |
| [#70](https://github.com/HazAT/ultimate/pull/70)   | Fix the extension docs' commit watcher and host field list          | `a8fe54d2`, `89bcf4d5` |
| [#71](https://github.com/HazAT/ultimate/pull/71)   | Answer brings the question card to the top of the view              | `4f38f2ed`, `8ec0ace8` |
| [#72](https://github.com/HazAT/ultimate/pull/72)   | A question link opens at the question                               | `323c3987`, `aefd922e` |
| [#73](https://github.com/HazAT/ultimate/pull/73)   | Enable Chromium's sandbox by default                                | `dbe9bb50`, `b2dc3ad8` |
| [#74](https://github.com/HazAT/ultimate/pull/74)   | Refuse cross-site frames. `dcd6d4b8` keeps only `frame-ancestors`   | `751b5e44`, `34965f1e` |
| [#75](https://github.com/HazAT/ultimate/pull/75)   | Review checks a branch spec in the checkout that the diff runs in   | `755e0322`, `1fe2a2ab` |
| [#77](https://github.com/HazAT/ultimate/pull/77)   | Kill a disconnected browser, and prefer Playwright's Chromium       | `3fb5c2fc`, `590d8c85` |
| [#78](https://github.com/HazAT/ultimate/pull/78)   | A definition title names a standing agent in the UI                 | `b9fb3b92`, `86caab3b` |
| [#79](https://github.com/HazAT/ultimate/pull/79)   | Type tool enums explicitly for provider compatibility               | `657d4bf8`, `fcf7585d` |
| [#81](https://github.com/HazAT/ultimate/pull/81)   | The previews switcher becomes its own title-bar chip                | `c52bd430`, `5e13ceb5` |
| [#82](https://github.com/HazAT/ultimate/pull/82)   | `data-status`, `data-final`, and transcript theming hooks           | `6fd731a3`, `72228b8f` |
| [#86](https://github.com/HazAT/ultimate/pull/86)   | Add a security policy                                               | `c21f2d6d`, `14f33b52` |
| [#89](https://github.com/HazAT/ultimate/pull/89)   | Source frames fetch only the server's own bundle assets             | `93ba229b`, `8fe9f220` |
| [#90](https://github.com/HazAT/ultimate/pull/90)   | Keep the composer while standing agents load                        | `a34cd2e2`, `42944abd` |
| [#96](https://github.com/HazAT/ultimate/pull/96)   | An unset composer redirect keeps an outer one                       | `2e95cf67`, `8c475419` |
| [#97](https://github.com/HazAT/ultimate/pull/97)   | Explain context reminder thresholds. `7b7c58af` drops one paragraph | `0ce6d5e3`, `a69ff865` |
| [#98](https://github.com/HazAT/ultimate/pull/98)   | A temporary folder still being written does not fail a landing      | `c99fc625`, `e1174f0d` |
| [#99](https://github.com/HazAT/ultimate/pull/99)   | Explain why Fall asleep waits. `9310a6c0` drops its copy test       | `018698fd`, `afab39bf` |
| [#100](https://github.com/HazAT/ultimate/pull/100) | Keep warm honors long retention on the Anthropic API                | `526412e5`, `656d94a0` |
| [#102](https://github.com/HazAT/ultimate/pull/102) | Catch up on the target's first-parent history                       | `29b5223d`, `8a837f2d` |
| [#103](https://github.com/HazAT/ultimate/pull/103) | A side chat whose ending faulted can be injected or discarded again | `f46c0050`, `f3b77382` |
| [#104](https://github.com/HazAT/ultimate/pull/104) | Raise the dual-stack connection timeout at startup                  | `630b6940`, `3c3be6f2` |
| [#106](https://github.com/HazAT/ultimate/pull/106) | The README uses `pnpm add -g .`                                     | `baeece3d`, `e96060a4` |
| [#108](https://github.com/HazAT/ultimate/pull/108) | A later chapter keeps its scripts in its own folder                 | `db1d8d12`, `9d77dced` |
| [#109](https://github.com/HazAT/ultimate/pull/109) | A conversation can send a message after its workspace is gone       | `01d0a9ed`, `42a7887b` |
| [#111](https://github.com/HazAT/ultimate/pull/111) | A user's answer names the card that it answers                      | `8e944092`, `f4114394` |
| [#113](https://github.com/HazAT/ultimate/pull/113) | Retry a Claude Code turn relay request that fails in transport      | `dd691fc1`, `af2ec01a` |
| [#114](https://github.com/HazAT/ultimate/pull/114) | Read the reading column's width from `--reading-width`              | `ed78db68`, `96a46517` |
| [#115](https://github.com/HazAT/ultimate/pull/115) | Show "awaiting @ultimate" apart from "waits on you"                 | `d61b2757`, `5a724fde` |
| [#116](https://github.com/HazAT/ultimate/pull/116) | A person's own families apply over the project's team settings      | `885ee383`, `a57641c6` |
| [#117](https://github.com/HazAT/ultimate/pull/117) | Inline code renderers for Markdown                                  | `c8cb825d`, `d3909db6` |

Other numbers from #49 to #117 have no merge in the November 9 sync's history.

### The November 11 sync

The November 11 sync adds 49 commits to this era. Upstream wrote all of them on 2026-11-09 and 2026-11-10. These are the main changes:

- Added:
  - the Inbox, a surface that lists each item that waits on the user, oldest first, with its answer card in place (`995c52d4`, [B12](bricks/B12-human-in-the-loop.md))
  - `panelBadges` and `Rendered` in the web SDK. An extension can put a badge on any panel tab and draw a part of the UI of another extension again (`a99235ce`, `8d09848d`, [B03](bricks/B03-reloadable-extensions.md))
  - `TodosApi.add` and an optional idempotency key on `todos/add` (`a9d47b01`, [B12](bricks/B12-human-in-the-loop.md))
- Reworked:
  - the model that the user selects in Get ready becomes the model of the default family, so new conversations and branches start on it (`fa9670c8`, [B04](bricks/B04-models-and-providers.md))
  - one default gives both the model and the thinking level. A provider that is not registered is not evidence of a missing login (`ba854f0e`, [D038](decisions/D038-models-follow-logins.md))
  - a conversation shows the family that it started on, not the first family with the same model (`f81d842b`, [B04](bricks/B04-models-and-providers.md))
  - a Pi Durable patch appends a new or returning prompt section. Before, Pi Durable sent the full system prompt again (`a5dea087`, [D026](decisions/D026-stable-system-prompt.md))
  - an open question to the user ranks above work in progress on the sidebar rows and on the phone button (`59136892`, `8bce83ea`, [B12](bricks/B12-human-in-the-loop.md))
  - the host signals a process group only for a pid that names a group, and pid files refuse pid 1 (`bf6830af`, `42ab5da0`, [B13](bricks/B13-background-work.md))
  - an onboarding start whose run failed before an answer can start again (`b59483eb`, `e77a4a21`, [B08](bricks/B08-ultimate-and-standing-agents.md))
- Removed: the idle lines that kept the plan, subagent, and automation prompt sections present. The Pi Durable patch makes them unnecessary (`a5dea087`)

### Outside contributions in the November 11 sync

`git log --merges --format='%h %s' 32e45c95..11c89136` lists the merges. Each work commit of these pull requests carries an `Ultimate-Conversation` trailer, such as `19583` on `a99235ce`. These trailers come from the instances of the contributors, not from the instance of upstream (inferred from the authors and the numbers):

| PR                                                 | Change                                                                               | Work commit and merge  |
| -------------------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------- |
| [#118](https://github.com/HazAT/ultimate/pull/118) | Keep the subagent and plan prompt sections present when idle. `a5dea087` replaces it | `7ef28f89`, `b6fe14c8` |
| [#119](https://github.com/HazAT/ultimate/pull/119) | Badges on any panel tab                                                              | `a99235ce`, `4d22556b` |
| [#123](https://github.com/HazAT/ultimate/pull/123) | A snapshot download that fails at once leaves no `.part` file                        | `6187f056`, `edc920d5` |
| [#124](https://github.com/HazAT/ultimate/pull/124) | `Rendered` lets an extension draw a part of the UI of another extension again        | `8d09848d`, `17fb9f3a` |

No merged pull request numbered 120 to 122 is present in this sync's history.

### The November 18 sync in era 10

The November 18 sync adds the commits of 2026-11-11 to 2026-11-13 to this era. These are the main changes:

- Added:
  - the projects rail, a switcher for each Ultimate that runs on this machine (`f5e963f1`, [B16](bricks/B16-remote-backup-update.md))
  - Voice moves the page, reads open questions, and answers them after a spoken read-back (`799df8e1`, [B12](bricks/B12-human-in-the-loop.md))
  - Inbox items from other extensions (`c497f99f`, [B12](bricks/B12-human-in-the-loop.md))
  - `ComposerPlaceholder` and `EmptyTranscript` in the web SDK (`f2f72298`, `8504f1e2`, [B03](bricks/B03-reloadable-extensions.md))
- Reworked:
  - Pi 1.5.2 (`3f11fcc2`, [B01](bricks/B01-durable-conversations.md))
  - an idle prompt section keeps an empty slot, so the Pi Durable patch hunk for returning sections goes (`568a20f6`, [D026](decisions/D026-stable-system-prompt.md))
  - @ultimate's final answer reaches each branch that its run read (`b015f0fa`, [B11](bricks/B11-notes-and-messages.md))
  - a 402 response is a billing limit, not a broken login (`446d54c6`, [B04](bricks/B04-models-and-providers.md))
  - the Git attribution hooks of `bash` apply only to their first worktree (`fe47d47f`, [B05](bricks/B05-agent-tools.md))
  - `instance start` takes a model for one start (`06c356c2`, [B10](bricks/B10-isolates-previews-lander.md))

### Era 11: Enforced rules

Upstream moves its rules for code into lint. `AGENTS.md` gets a table of each rule and the check that enforces it, and each lint message says why (`b4f0474f`). Product code loses its comments ([D045](decisions/D045-code-explains-itself.md)). Effects outside the store become durable tasks ([D002](decisions/D002-pi-durable-sqlite.md)). Outside pull requests continue to land each day ([table below](#outside-contributions-in-the-november-18-sync)).

- Added:
  - the lint rules `ultimate/no-raw-timer`, `ultimate/no-comments`, and `ultimate/no-unowned-work`, and a case for each member of a union in a switch (`b4f0474f`, `55136da8`, `24717b86`, `5d652bb5`, [D045](decisions/D045-code-explains-itself.md))
  - durable effect tasks, first for `tell` and pushes (`4dfe1142`, `47cfa17c`, [B01](bricks/B01-durable-conversations.md))
  - background process groups for `bash` (`5abd5a39`, [B05](bricks/B05-agent-tools.md))
  - wait labels on sidebar rows and System lanes (`900c96cc`, [B11](bricks/B11-notes-and-messages.md))
  - a skills list for each agent definition (`85b68619`, [B06](bricks/B06-project-specialization.md))
  - Read aloud (`e78fefa8`, [B12](bricks/B12-human-in-the-loop.md)) and box diagrams for `mermaid` blocks (`c23dd36a`, [B03](bricks/B03-reloadable-extensions.md))
  - the progress of acceptance criteria (`53e54861`, [B07](bricks/B07-conversation-tree.md))
  - user-level `modelFamilies` and Refresh model catalog (`db80d3fa`, `9a0d2931`, [B04](bricks/B04-models-and-providers.md))
  - the app name, the app icon, and the fixed port of a project (`b1012b4f`, [B06](bricks/B06-project-specialization.md))
- Reworked:
  - automations join the core tier, and the new `entries` extension holds shared entry kinds (`4601a36c`, [D024](decisions/D024-typed-contracts-core-tier.md))
  - standing agents can message the user (`400f5758`, [D044](decisions/D044-branches-ask-the-user.md))
  - the starter gets a one-line landing card, and @ultimate gets no commit catch-up (`cbc96a2c`, [B10](bricks/B10-isolates-previews-lander.md))
  - a supervised core ignores outside signals, and the Harness closes before the extensions (`4f2845dc`, `90d062f3`, [B02](bricks/B02-self-change-while-running.md))
  - discovery and project setup move from `server/` to `lib/` (`4c6ef265`)
- Removed:
  - the comments of product code, except contract documentation (`552d6164`, [D045](decisions/D045-code-explains-itself.md))
  - the landing distiller of project memory (`cd77dc1e`, [D029](decisions/D029-branches-start-from-memory.md))
  - the idle-branch note of the watchdog (`b5818c41`, [B09](bricks/B09-coordinators-and-subagents.md))
  - the `undici.install` call of the HTTP setup (`09c45130`, [B04](bricks/B04-models-and-providers.md))

### Outside contributions in the November 18 sync

`git log --merges --format='%h %s' 11c89136..6b6d88b6` lists the merges. Most land through a `Merge branch 'pr-<n>'` merge into a coordinator's Git branch, or through a `Merge PR #<n>` merge. A follow-up commit names the pull request when a coordinator changed it, such as `985124ae` for #220:

| PR                                                 | Change                                                                                                                   | Work commit and merge              |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| [#125](https://github.com/HazAT/ultimate/pull/125) | A repository too large to weigh never fails a landing                                                                    | `e4a143e3`, `defdaa1d`             |
| [#126](https://github.com/HazAT/ultimate/pull/126) | Pi packages 1.5.2                                                                                                        | `3f11fcc2`, `cee76831`             |
| [#128](https://github.com/HazAT/ultimate/pull/128) | The user adds a secret under a name of their choice                                                                      | `29f05387`, `19875c7b`             |
| [#129](https://github.com/HazAT/ultimate/pull/129) | The browser waits for a render before a screenshot                                                                       | `b9cc436c`, `500b5cc5`             |
| [#130](https://github.com/HazAT/ultimate/pull/130) | The status answers without the clone when Update fails                                                                   | `72bb1a1b`, `2ebef76e`             |
| [#131](https://github.com/HazAT/ultimate/pull/131) | Workers and coordinators run the project's own checks                                                                    | `8efec082`, `d5827505`             |
| [#132](https://github.com/HazAT/ultimate/pull/132) | Watcher script facts. `af4f768e` drops two of its rules                                                                  | `73937119`, `00c32708`             |
| [#133](https://github.com/HazAT/ultimate/pull/133) | Docs for message images and the preview assignment                                                                       | `633e307f`, `e8a114c4`             |
| [#136](https://github.com/HazAT/ultimate/pull/136) | `ComposerPlaceholder` in the web SDK                                                                                     | `f2f72298`, `dc526eea`             |
| [#137](https://github.com/HazAT/ultimate/pull/137) | `EmptyTranscript` in the web SDK                                                                                         | `8504f1e2`, `f8956108`             |
| [#139](https://github.com/HazAT/ultimate/pull/139) | An OpenAI API key login supplies the key of voice                                                                        | `fa24927a`, `3ff90d06`             |
| [#140](https://github.com/HazAT/ultimate/pull/140) | The e2e suite passes on macOS                                                                                            | `d7467267`, `cd98d8cb`             |
| [#141](https://github.com/HazAT/ultimate/pull/141) | Voice shows the reason when OpenAI refuses a live session                                                                | `3449a441`, `1bbbfb1b`             |
| [#143](https://github.com/HazAT/ultimate/pull/143) | An answer card keeps its picks                                                                                           | `63b8aaa7`, `76cf3d7f`, `46538c29` |
| [#144](https://github.com/HazAT/ultimate/pull/144) | The Inbox reading pane stays in the window                                                                               | `271ebeb2`, `22450e7f`             |
| [#145](https://github.com/HazAT/ultimate/pull/145) | Review reads a spec in the conversation's checkout                                                                       | `23d2f511`, `6d070f81`             |
| [#148](https://github.com/HazAT/ultimate/pull/148) | Long tokens fit a 375 px phone                                                                                           | `2370e5ef`, `b6da889f`             |
| [#149](https://github.com/HazAT/ultimate/pull/149) | The review of an unlanded range goes to the conversation of its head commit                                              | `00ce1f15`, `38f839af`             |
| [#150](https://github.com/HazAT/ultimate/pull/150) | A fork ignores the question pointers that it inherits                                                                    | `9ce056f4`, `df944f72`             |
| [#151](https://github.com/HazAT/ultimate/pull/151) | The standard meta tag for a mobile web app                                                                               | `bf0b7c3c`, `ca8d17f4`             |
| [#152](https://github.com/HazAT/ultimate/pull/152) | A 402 response is a billing limit                                                                                        | `446d54c6`, `d339a4ac`             |
| [#153](https://github.com/HazAT/ultimate/pull/153) | A short `timeoutMs` does not fail the browser launch                                                                     | `d029734b`, `2652a5b7`             |
| [#154](https://github.com/HazAT/ultimate/pull/154) | Load-dependent test failures fixed at their cause                                                                        | `f7e06eb2`, `affd5168`             |
| [#155](https://github.com/HazAT/ultimate/pull/155) | To-do rows show the id before the age                                                                                    | `be49ef49`, `67b618a6`             |
| [#160](https://github.com/HazAT/ultimate/pull/160) | Voice finishes replayed answers after a crash. `aaaf5b78` keeps one test                                                 | `46bdb0dd`, `a9f63d86`             |
| [#161](https://github.com/HazAT/ultimate/pull/161) | A definition is read inside the standing commit                                                                          | `865d214b`, `1b429071`             |
| [#162](https://github.com/HazAT/ultimate/pull/162) | Queued extension reloads stop when the server closes                                                                     | `8030aac9`, `a62cf90b`             |
| [#163](https://github.com/HazAT/ultimate/pull/163) | The projects rail uses the Tailscale port on tailnet pages                                                               | `5015bf60`, `b52d8eea`             |
| [#164](https://github.com/HazAT/ultimate/pull/164) | The Git hooks of `bash` apply only to their first worktree                                                               | `fe47d47f`, `5515c705`, `431ae46a` |
| [#169](https://github.com/HazAT/ultimate/pull/169) | Codemode respects model-only callers. `bd0fc71a` declares them                                                           | `c4b6f915`, `94c0a94c`             |
| [#170](https://github.com/HazAT/ultimate/pull/170) | The identity note after a compaction keeps the prompt cache                                                              | `d93c5527`, `0a8a21b7`             |
| [#171](https://github.com/HazAT/ultimate/pull/171) | A local narrator command                                                                                                 | `e8de47a0`, `54194398`             |
| [#172](https://github.com/HazAT/ultimate/pull/172) | The app name, the app icon, and the port of a project. `654ba01d` drops its comments                                     | `b1012b4f`, `d6522380`             |
| [#173](https://github.com/HazAT/ultimate/pull/173) | The fake model reads its command from each input                                                                         | `3b6fb3f2`, `c81f599a`             |
| [#175](https://github.com/HazAT/ultimate/pull/175) | The browser skips the driven mark in frames without storage                                                              | `746fa1ca`, `5ee16c53`             |
| [#176](https://github.com/HazAT/ultimate/pull/176) | A failed browser call names its error first                                                                              | `1974900a`, `1aed8a8b`             |
| [#177](https://github.com/HazAT/ultimate/pull/177) | A new chapter keeps the edited conditions of built-in triggers                                                           | `34dcbea1`, `bfa07f5c`             |
| [#178](https://github.com/HazAT/ultimate/pull/178) | Dream says that `learned` is an array of three strings                                                                   | `cbdecd26`, `6a34adc2`             |
| [#179](https://github.com/HazAT/ultimate/pull/179) | Setup warns while the project's `.ultimate/` is undecided                                                                | `a100d9ff`, `0818aa28`             |
| [#180](https://github.com/HazAT/ultimate/pull/180) | A setup card shows as settled when a decision comes from elsewhere                                                       | `439487f2`, `976f7fa5`             |
| [#183](https://github.com/HazAT/ultimate/pull/183) | The Inbox follows `--reading-width`                                                                                      | `051cf3cb`, `237ef39e`             |
| [#184](https://github.com/HazAT/ultimate/pull/184) | Watcher facts about `$AUTOMATION_STATE`. `07399ebb` drops two rules                                                      | `934c0817`, `ef16ed0c`, `c52a94e3` |
| [#185](https://github.com/HazAT/ultimate/pull/185) | The Inbox comes back to the last item that it showed                                                                     | `debca6f4`, `abf8acba`             |
| [#188](https://github.com/HazAT/ultimate/pull/188) | A badge after the title of a surface. `86030354` drops its comment                                                       | `7b2c18d8`, `3735a29e`             |
| [#196](https://github.com/HazAT/ultimate/pull/196) | The codemode test checks the automation of its own script                                                                | `8a951c93`, `694192a8`             |
| [#198](https://github.com/HazAT/ultimate/pull/198) | The browser waits for a selector, and a selector without a scope fails on several matches. `739cfda7` drops one sentence | `bdbdac57`, `aa4f4917`, `840ef687` |
| [#199](https://github.com/HazAT/ultimate/pull/199) | The `ultimate.tell` example parses                                                                                       | `6be5ec64`, `8ef5967d`             |
| [#201](https://github.com/HazAT/ultimate/pull/201) | On macOS, open the installed Chrome app                                                                                  | `0cb60feb`, `d52f70be`             |
| [#202](https://github.com/HazAT/ultimate/pull/202) | Previews with read-only copies or a deleted home stop. `cd5cb48f` drops a retry                                          | `c65112fb`, `b574e7a7`             |
| [#204](https://github.com/HazAT/ultimate/pull/204) | Dream says what a trace query returns                                                                                    | `e8035d0e`, `4cf82f54`             |
| [#206](https://github.com/HazAT/ultimate/pull/206) | A landing's weight counts only its diff                                                                                  | `e59a9873`, `8aa98fc9`             |
| [#207](https://github.com/HazAT/ultimate/pull/207) | The status carries the generation that the host serves                                                                   | `06bec5e5`, `fdf2642f`             |
| [#210](https://github.com/HazAT/ultimate/pull/210) | A parent's stop during a report keeps the child's status                                                                 | `569ccc43`, `c06febf1`             |
| [#211](https://github.com/HazAT/ultimate/pull/211) | Another project's answer stays when a post fails late                                                                    | `ceeaae56`, `e55fb6bd`             |
| [#214](https://github.com/HazAT/ultimate/pull/214) | The composer fits its width again when the width changes                                                                 | `32713af6`, `b7646f81`             |
| [#215](https://github.com/HazAT/ultimate/pull/215) | Markdown tables at full height                                                                                           | `ef24af5a`, `dd2fad70`             |
| [#216](https://github.com/HazAT/ultimate/pull/216) | A side-chat row clicked from another surface opens the main agent                                                        | `b86868de`, `ff91056f`             |
| [#218](https://github.com/HazAT/ultimate/pull/218) | The watchdog reports the failure of a tally to @ultimate. `29ffb55b` drops a re-export                                   | `df9719c9`, `f5d8c89f`             |
| [#219](https://github.com/HazAT/ultimate/pull/219) | The shown conversation's subscription ends when another shows                                                            | `1ccebc60`, `05d3072c`             |
| [#220](https://github.com/HazAT/ultimate/pull/220) | Skipped fires do not count toward the hourly cap. `985124ae` drops `maxFiresPerHour`                                     | `bc938b06`, `21aacad0`             |

Other numbers from #125 to #220 have no merge in this sync's history.

### The November 25 sync in era 11

The November 25 sync adds the commits of 2026-11-16 to 2026-11-18 to this era. These are the main changes:

- Added:
  - a reel of a branch's screenshots beside its question (`3abdf324`, [B12](bricks/B12-human-in-the-loop.md))
  - a side chat that talks a question through in a read-only copy of its asker (`ad3bf0c5`, [B12](bricks/B12-human-in-the-loop.md))
  - a capped cgroup for the work of each branch (`f00dd1b6`, [B05](bricks/B05-agent-tools.md))
  - a report for a run that a restart cut off (`e600a47f`, [B09](bricks/B09-coordinators-and-subagents.md))
- Reworked:
  - an answer card comes with its picks chosen, and a hold on Send sends at once (`ecfc6e96`, [B12](bricks/B12-human-in-the-loop.md))
  - the supervisor stops after three crashes in a row soon after `ready` (`8ca81954`, [B02](bricks/B02-self-change-while-running.md))
  - a resumed branch hears only of new commits that overlap its checkout (`607dd8ca`, [B07](bricks/B07-conversation-tree.md))
  - a served request follows one durable owner (`a28ff5c0`, [B11](bricks/B11-notes-and-messages.md))
  - one full test suite runs at a time on a shared host (`72637fb4`)

### Era 12: Solid interface

Upstream moves its whole interface from React to Solid in four days ([D046](decisions/D046-solid-interface.md)). The work starts with the toolchain and a measured baseline (`f06ad003`, `0f7f8d3e`). The shell becomes Solid on 2026-11-21 (`0dea5af2`). On 2026-11-22, the React layer for outside facets goes too (`256f9cee`). Controls of the new component kit report their names and states, so agents operate them by name (`0fd21054`). Outside pull requests continue to land through 2026-11-24 ([table below](#outside-contributions-in-the-november-25-sync)).

- Added:
  - the agent bridge, UI steps in the browser tool, and the `ui.changed` log of stored UI changes (`fa9a3b6e`, `0fd21054`, `45b6719e`, [B05](bricks/B05-agent-tools.md), [B14](bricks/B14-everything-on-record.md))
  - the `antigravity` provider for the models of the Antigravity CLI login (`76280bf9`, [B04](bricks/B04-models-and-providers.md))
  - voice mode, a push-to-talk fork of @ultimate (`1401d351`, `a6d74768`, `1e6c09e5`, `553717c9`, [B12](bricks/B12-human-in-the-loop.md))
  - videos in the prompt box, the screen recorder, and `video_ask` (`604927c2`, `9538d3e2`, `107f68a8`, [B12](bricks/B12-human-in-the-loop.md))
  - goal proposals as cards (`1b9c842a`, [B12](bricks/B12-human-in-the-loop.md))
  - `pnpm test:affected`, which the lander runs (`1e9f8a23`, [B10](bricks/B10-isolates-previews-lander.md))
  - a Jev judge for the reports of branches (`161901f2`, [D041](decisions/D041-state-based-waking.md))
  - the adversarial reviewer of this repository (`2fcc3bfe`, [B09](bricks/B09-coordinators-and-subagents.md))
- Reworked:
  - Pi 1.6.0 (`2f6ef78f`, [B01](bricks/B01-durable-conversations.md))
  - codemode runs on Pi Durable's code mode tool, and scripts write through `tools.action` and `tools.tell` (`3603c530`, [D005](decisions/D005-codemode-sandbox.md))
  - a submission enters its target conversation in the commit that decides it (`96414844`, [B01](bricks/B01-durable-conversations.md))
  - the watchdog tries a temporary failure four times over about 50 minutes (`0d0516d0`, [B09](bricks/B09-coordinators-and-subagents.md))
  - any conversation except a subagent can message the user (`3aed7ab8`, [D044](decisions/D044-branches-ask-the-user.md))
  - previews get a private copy of the user extensions (`4360a446`, [B10](bricks/B10-isolates-previews-lander.md))
  - a model call ends after the request timeout of silence (`34e001bd`, [B04](bricks/B04-models-and-providers.md))
- Removed:
  - React, its compat layer, and React facets (`256f9cee`, `b8657b86`, [D046](decisions/D046-solid-interface.md))
  - the Voice standing agent and its GPT-Live relay (`1401d351`, [D019](decisions/D019-standing-agents.md))
  - the redraws extension and the dashboard of the migration (`b4de946d`, `2d387ede`)

### Era 13: One-way messages

Agent messages have no reply path. A subagent reports once to its parent. A branch report wakes its starter only when no work remains under way (`e8fc99c6`, `25a4bec6`, `b47f302e`, [D041](decisions/D041-state-based-waking.md)). An open plan reaches the model as a note before each run (`5e0f1cce`). Each viewer has separate navigation, and the instance shows who else is present (`585db442`, `d0e7237a`, [B12](bricks/B12-human-in-the-loop.md)).

- Added:
  - durable test runs that return their result as an input (`cf59b966`, [B05](bricks/B05-agent-tools.md))
  - separate navigation for each viewer (`585db442`, [B12](bricks/B12-human-in-the-loop.md))
- Reworked:
  - messages from one agent to another (`e8cf5ec3`, `25a4bec6`, [B11](bricks/B11-notes-and-messages.md), [D041](decisions/D041-state-based-waking.md))
  - plans arrive as notes before a run, instead of system sections (`5e0f1cce`, [B07](bricks/B07-conversation-tree.md))
  - Dream's prepare step lists open work and what the handoff leaves out (`43bbf1bc`, [B15](bricks/B15-dreams-and-chapters.md))
- Removed:
  - waits between agents (`53ffb84e`, [B11](bricks/B11-notes-and-messages.md))

### Era 14: Visible agent work

Subagent cards show who called each tool and what result it returned (`e06d046a`, `c6344043`). ShowMe records and replays a narrated walkthrough on a branch preview (`773cdf7a`, `1094e5bd`).

- Added:
  - ShowMe walkthroughs for reply-expected questions (`773cdf7a`, `1094e5bd`, [B12](bricks/B12-human-in-the-loop.md))
  - writer details in model input (`7d5affb3`, [B12](bricks/B12-human-in-the-loop.md))
  - per-command shortcut changes (`3a30e891`, [B12](bricks/B12-human-in-the-loop.md))
  - Antigravity delegation through ACP and Ultimate tools (`c464a645`, `8d363292`, [B09](bricks/B09-coordinators-and-subagents.md))
  - full-screen image viewing with zoom and pan (`ff5636c0`)
- Reworked:
  - subagent cards show each tool call's identity, result, and outcome (`09af7d42`, `306d92bf`, `c6344043`)
  - ACP work appears under its caller as in-flight work (`9a58e0d8`, [B09](bricks/B09-coordinators-and-subagents.md))
  - project automation manifests keep run profiles across chapter switches (`69d989af`, [B13](bricks/B13-background-work.md))
  - standing agents read edited definitions at their next input (`cad9aa80`, [B06](bricks/B06-project-specialization.md))
  - removed provider models require a user choice before a family model replaces them (`e7ffc7c7`, [B04](bricks/B04-models-and-providers.md))
  - Pi 1.8.0 reads chapter data across the v3 schema (`c8f8b5c5`, [B01](bricks/B01-durable-conversations.md))
  - `showme` joins `defaultOff` for projects that do not use previews (`773cdf7a`, [D031](decisions/D031-resource-built-ins-off.md))

### Era 15: Distilled

Upstream works on a `v2` branch whose theme is to delete code: "get the most out of Ultimate by removing what it doesn't need" (the plan file that `f8da56a5` adds and `d3ccb689` deletes). Chapters and Dream go, so each project keeps one database (`e0ff0b7f`). @ultimate becomes the project's context and compacts itself (`89780b1b`, `5576435f`). On 2026-12-11, `main` moves to the `v2` work (inferred from `git log --merges --first-parent 0634e2ec..601de180`), and the first release `2026.12.0` follows (`0639e905`, `8c301069`, `migrations/2026.12.0-v2.md`). The changelog says that this release removes about 31,000 lines ([changelog review](changelog.md)). Outside pull requests continue to land ([table below](#outside-contributions-in-the-december-16-sync)).

- Added:
  - the compaction nudge, a built-in automation that tells an agent to compact when its context crosses a set fill (`5576435f`, [B13](bricks/B13-background-work.md))
  - a self-improvement pass that @ultimate offers before it compacts (`e50097d6`, [B08](bricks/B08-ultimate-and-standing-agents.md))
  - threads, exact forks of a conversation with its full history, which replace side chats (`f9e335ee`, `5e638e27`, [B12](bricks/B12-human-in-the-loop.md))
  - one Settings page with collapsible sections (`6baf783f`, [B03](bricks/B03-reloadable-extensions.md))
  - the Diff tab, and line comments sent to a branch as a review (`e8175b5c`, `22f8c816`, [B10](bricks/B10-isolates-previews-lander.md))
  - live work folds in the compact transcript (`12baad5c`, `4b33a3c3`)
  - a drain of running work before a restart (`973c1057`, `94c6526e`, [B02](bricks/B02-self-change-while-running.md))
  - CalVer releases, update channels, and migration guides (`014d87cb`, `8c301069`, `649b2448`, [B16](bricks/B16-remote-backup-update.md))
  - the npm `ultimate` command and the launcher for local and remote instances (`300ebed5`, `b7f76f6c`, [B16](bricks/B16-remote-backup-update.md))
  - the Google AI Ultra login for Gemini models (`3e78724e`, [B04](bricks/B04-models-and-providers.md))
  - the ShowMe tester, which proves a finding on video before a fix (`930a2c10`, [B10](bricks/B10-isolates-previews-lander.md))
  - ast-grep lint rules (`692d2237`)
- Reworked:
  - @ultimate is the tally: roots, tally abstracts, and the memory brief go (`89780b1b`, [B07](bricks/B07-conversation-tree.md))
  - a branch starts from a handoff, not from @ultimate's context (`2f391dcc`, [B07](bricks/B07-conversation-tree.md))
  - one `message` tool replaces `tell` and `note`, and a one-shot automation replaces `notify` (`aac991c2`, [B11](bricks/B11-notes-and-messages.md))
  - one goal ledger replaces the plan and the goal (`c6b885b5`)
  - questions, to-dos, notices, and failed runs move onto one board, which is then named the Inbox (`77bbc673`, `4095e3b3`, `96059add`, [B12](bricks/B12-human-in-the-loop.md))
  - automations have three triggers that only wake (`4e4e4ed6`, [B13](bricks/B13-background-work.md))
  - subagents report through the report path of messages (`5c605761`, [B09](bricks/B09-coordinators-and-subagents.md))
  - agents can call every action and read the harness state (`2699ef7d`, [B05](bricks/B05-agent-tools.md))
  - review is optional, with one reviewer on the review family (`f8da56a5`, `1209cdc2`, [B09](bricks/B09-coordinators-and-subagents.md))
  - Pi 1.9.0 and Pi 1.10.0 (`46f3577d`, `a7b6688d`, [B01](bricks/B01-durable-conversations.md))
- Removed:
  - chapters and Dream (`e0ff0b7f`, [B15](bricks/B15-dreams-and-chapters.md))
  - the screen recorder, reel, and video (`68e6a206`). ShowMe also goes, and then comes back as its own extension (`181cbdd7`)
  - viewers, presence, share, and the sender extension (`3ddf9b8c`, `8baa7d25`)
  - side chat and the page agent (`26c61f12`, `f9e335ee`)
  - ACP and Antigravity (`0c6c0488`)
  - the review team, and the Review surface (`f8da56a5`, `dd38a6d3`)
  - the debug, info, health, and phase panels (`a4574f48`). Tasks and Activity come back as right-panel tabs (`453f6ee8`)
  - Keep warm (`e758434c`). A smaller Keep warm comes back on 2026-12-12 (`0dc0655c`)
  - onboarding steps other than Get ready (`7ae0be64`)

### Outside contributions in the November 25 sync

`git log --merges --format='%h %s' 6b6d88b6..e8abe7f1` lists the merges. Most land through a `Merge branch 'pr-<n>'` merge into a coordinator's Git branch, or through a `Merge PR #<n>` merge. A follow-up commit names the pull request when a coordinator changed it, such as `55743512` for #267:

| PR                                                 | Change                                                                                                | Work commit and merge                                      |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [#230](https://github.com/HazAT/ultimate/pull/230) | The background test boots its server in each test                                                     | `b814dd0b`, `e810cc93`                                     |
| [#231](https://github.com/HazAT/ultimate/pull/231) | The trace origin of a branch starts at its fork point                                                 | `eb1f501c`, `22ec7d70`                                     |
| [#233](https://github.com/HazAT/ultimate/pull/233) | A resumed branch hears only of commits that overlap its checkout                                      | `607dd8ca`, `9f79d8da`, `f4b43a67`, `e34161d2`             |
| [#234](https://github.com/HazAT/ultimate/pull/234) | A standing agent's own failure shows as a card in its transcript                                      | `39bf0a76`, `0078dfc1`                                     |
| [#236](https://github.com/HazAT/ultimate/pull/236) | The supervisor stops a crash loop after `ready`, and the watchdog reports runs that a restart cut off | `e600a47f`, `8ca81954`, `9df5ffc9`                         |
| [#242](https://github.com/HazAT/ultimate/pull/242) | A pause or a delete of a script stops its watcher. `21567137` narrows its guards                      | `c04f973e`, `7a26eb9f`                                     |
| [#244](https://github.com/HazAT/ultimate/pull/244) | Agent shells start without the host's `NODE_ENV`                                                      | `cfc41b52`, `5d8d2a0a`                                     |
| [#249](https://github.com/HazAT/ultimate/pull/249) | A refused request (400) never marks its provider as failing                                           | `6b81df67`, `31621e20`                                     |
| [#255](https://github.com/HazAT/ultimate/pull/255) | Fall asleep also waits for busy branches                                                              | `7236a8a7`, `97721b70`                                     |
| [#256](https://github.com/HazAT/ultimate/pull/256) | The user drags an edge to resize the sidebar or the right panel                                       | `0a9d0d60`, `7ecce865`                                     |
| [#259](https://github.com/HazAT/ultimate/pull/259) | The automation receipt names the next fire in UTC and from now                                        | `820aa283`, `7ca4d3fa`                                     |
| [#261](https://github.com/HazAT/ultimate/pull/261) | A test fix for the Solid plugins line                                                                 | `6ff3aed1`, `b4c25810`                                     |
| [#264](https://github.com/HazAT/ultimate/pull/264) | MCP refuses a call without its required arguments and shows the input schema. `6f34630f` trims it     | `0986250e`, `02a90927`                                     |
| [#265](https://github.com/HazAT/ultimate/pull/265) | An invalid `modelFamilies` layer warns in setup                                                       | `b17a405f`, `69456744`                                     |
| [#267](https://github.com/HazAT/ultimate/pull/267) | Watchers start in the project root. `55743512` drops one rule                                         | `70b39ce3`, `1a0384a5`                                     |
| [#273](https://github.com/HazAT/ultimate/pull/273) | The web UI builds again when the settings change during a build                                       | `ffa27dae`, `ca3e65a7`                                     |
| [#276](https://github.com/HazAT/ultimate/pull/276) | An automation update keeps its subscribers                                                            | `896f4c45`, `bb9b695d`                                     |
| [#277](https://github.com/HazAT/ultimate/pull/277) | A prompt run delivers its answer to its subscribers                                                   | `d2e7683e`, `c302f67d`                                     |
| [#278](https://github.com/HazAT/ultimate/pull/278) | MCP sends a rate-limited call once more after 5 s. `6f34630f` trims it                                | `680befed`, `fda2777b`                                     |
| [#279](https://github.com/HazAT/ultimate/pull/279) | A model call ends after the request timeout of silence, with one visible retry                        | `34e001bd`, `553d8ee2`                                     |
| [#284](https://github.com/HazAT/ultimate/pull/284) | The links of a to-do open, and only its checkbox ticks it                                             | `b5000d1e`, `8acf35d1`                                     |
| [#287](https://github.com/HazAT/ultimate/pull/287) | Three e2e suites share one server                                                                     | `36f726e0`, `3e90eca3`, `b6441046`, `fdde30df`, `81911eae` |
| [#288](https://github.com/HazAT/ultimate/pull/288) | The watchdog backs off over four continuations before it reports a temporary failure                  | `0d0516d0`, `12e2eafc`, `9a2ae5e0`, `9db3ba80`, `52ec29bb` |
| [#292](https://github.com/HazAT/ultimate/pull/292) | An automation run keeps `subagent` when its definition lists it                                       | `1d0597f3`, `d4194ae6`                                     |
| [#294](https://github.com/HazAT/ultimate/pull/294) | The project registers only after it takes the storage lock                                            | `aac6681b`, `162831d8`                                     |
| [#298](https://github.com/HazAT/ultimate/pull/298) | The browser takes a viewport width and height                                                         | `64dc9d81`, `b6eefd26`                                     |
| [#301](https://github.com/HazAT/ultimate/pull/301) | A checkout that Git cannot count no longer stops a release                                            | `ee39e668`, `6ff6cfe9`                                     |
| [#307](https://github.com/HazAT/ultimate/pull/307) | Each answer goes with `keepalive`, so a page exit cannot drop it                                      | `3c0f9aab`, `436d9644`                                     |
| [#309](https://github.com/HazAT/ultimate/pull/309) | The e2e run builds the web UI once for the browser tests                                              | `e04e9137`, `101b6f5f`                                     |
| [#311](https://github.com/HazAT/ultimate/pull/311) | The browser names each match of an ambiguous selector                                                 | `29432615`, `14e16a63`                                     |
| [#320](https://github.com/HazAT/ultimate/pull/320) | Inbox titles render inline Markdown                                                                   | `103d36c4`, `f0942904`                                     |
| [#322](https://github.com/HazAT/ultimate/pull/322) | A trace reads forward from `since` and takes `until`                                                  | `79b8f49a`, `37f9ee62`                                     |
| [#326](https://github.com/HazAT/ultimate/pull/326) | This repository no longer turns on `voice-live` for each clone                                        | `6e3fa5df`, `1ccb4c9e`                                     |
| [#329](https://github.com/HazAT/ultimate/pull/329) | `ultimate --help` prints the usage                                                                    | `9482c4ac`, `0c224fbf`                                     |
| [#331](https://github.com/HazAT/ultimate/pull/331) | The first rows of a side chat are no longer under the pinned prompt                                   | `960a03be`, `5c6b3fd6`                                     |
| [#333](https://github.com/HazAT/ultimate/pull/333) | Raw HTML in Markdown cannot hide `document` or `window`                                               | `fa0be5a8`, `a1f050e1`                                     |
| [#334](https://github.com/HazAT/ultimate/pull/334) | Source frames refuse redirects                                                                        | `6d21d14b`, `4191e172`                                     |
| [#336](https://github.com/HazAT/ultimate/pull/336) | An inline code renderer knows when it is in a link                                                    | `427655f9`, `d659f73f`                                     |
| [#337](https://github.com/HazAT/ultimate/pull/337) | The Get ready e2e test opens the palette on each platform                                             | `d146f56d`, `a5a44411`                                     |
| [#338](https://github.com/HazAT/ultimate/pull/338) | The Pi coupling check accepts unstaged deletions                                                      | `dd795314`, `2ff9afee`                                     |
| [#339](https://github.com/HazAT/ultimate/pull/339) | Preview cleanup and stop results stay correct                                                         | `89e64e20`, `ea7846c0`                                     |
| [#346](https://github.com/HazAT/ultimate/pull/346) | Review leaves the cards of other specs to their own renderers                                         | `55b76606`, `db679d2d`, `18fa1f3f`                         |
| [#347](https://github.com/HazAT/ultimate/pull/347) | Codemode clamps a limit into 1 to 1000                                                                | `76c40731`, `b1e18770`                                     |
| [#348](https://github.com/HazAT/ultimate/pull/348) | The store test captures only the flush of the store                                                   | `e138f10b`, `4f8028a5`                                     |
| [#352](https://github.com/HazAT/ultimate/pull/352) | pi-ai replays a tool call whose arguments failed to parse                                             | `ec526b76`, `82d9c169`                                     |
| [#354](https://github.com/HazAT/ultimate/pull/354) | Saves in the overlay editor work again                                                                | `b3f585ff`, `45bd6132`                                     |
| [#361](https://github.com/HazAT/ultimate/pull/361) | A macOS machine keeps its name when the network changes                                               | `d9ff45c8`, `045c7886`                                     |
| [#364](https://github.com/HazAT/ultimate/pull/364) | Markdown highlights with the Oniguruma engine                                                         | `64f8d914`, `0aed47b8`                                     |

Other numbers from #230 to #364 have no merge in this sync's history.

### Outside contributions in the December 2 sync

`git log --merges --format='%h %s' e8abe7f1..d872c7e0` lists the sync's merges. Sixty-three outside pull requests appear in merge subjects that name `PR #<n>`, `pull request #<n>`, or `pr-<n>`. Each row gives the source commit and the merge that brought it into upstream history.

| PR                                                 | Change                                                                   | Work commit and merge  |
| -------------------------------------------------- | ------------------------------------------------------------------------ | ---------------------- |
| [#365](https://github.com/HazAT/ultimate/pull/365) | Prevent false failure notices for a completed branch                     | `6ad14aca`, `25923ea8` |
| [#367](https://github.com/HazAT/ultimate/pull/367) | Name a project in its project setting                                    | `5e6e7971`, `dba5661d` |
| [#373](https://github.com/HazAT/ultimate/pull/373) | Show the Inbox count on the app icon                                     | `2cdc8b6e`, `3a959065` |
| [#374](https://github.com/HazAT/ultimate/pull/374) | Keep the reading position, caret, and keys on web reload                 | `ed87f0ca`, `3e258b8d` |
| [#379](https://github.com/HazAT/ultimate/pull/379) | Stop asking what children are waiting for while they run                 | `bad785b3`, `9a28b685` |
| [#380](https://github.com/HazAT/ultimate/pull/380) | Strip Markdown fences before parsing summary JSON                        | `b16a4185`, `c4bfb7b7` |
| [#382](https://github.com/HazAT/ultimate/pull/382) | Keep old resource fields on reload and fill new fields                   | `9fa15c68`, `c499bbab` |
| [#385](https://github.com/HazAT/ultimate/pull/385) | Send a result to a closed asker as a note                                | `ce99160b`, `d11f4f83` |
| [#386](https://github.com/HazAT/ultimate/pull/386) | Name the extension when its beforeTool hook blocks a call                | `d5d2d0e4`, `06308509` |
| [#387](https://github.com/HazAT/ultimate/pull/387) | Merge only the user's queued inputs during composer steering             | `c1fb8f2a`, `001b773a` |
| [#390](https://github.com/HazAT/ultimate/pull/390) | Clean schedule text for a promptless automation                          | `6853414c`, `e10427fa` |
| [#391](https://github.com/HazAT/ultimate/pull/391) | Add an action to update to-dos                                           | `be2e59c0`, `a15db6ed` |
| [#392](https://github.com/HazAT/ultimate/pull/392) | Merge the Vite config for source copies                                  | `e5c063cc`, `492eae8c` |
| [#394](https://github.com/HazAT/ultimate/pull/394) | Link to a relative path in Markdown                                      | `f082bea6`, `3bbcc006` |
| [#395](https://github.com/HazAT/ultimate/pull/395) | Show group previews on foldable screens                                  | `8a5faed9`, `f7094c95` |
| [#397](https://github.com/HazAT/ultimate/pull/397) | Keep the context meter visible on phones                                 | `bbc2ea44`, `20a78c33` |
| [#398](https://github.com/HazAT/ultimate/pull/398) | Reject dictation shorter than the spoken minimum                         | `25a593b3`, `559cbdc1` |
| [#399](https://github.com/HazAT/ultimate/pull/399) | Keep focus after a send-menu choice                                      | `005b4e5f`, `989bdbd1` |
| [#406](https://github.com/HazAT/ultimate/pull/406) | List large MCP servers by tool name and match their schemas              | `b9ccff9f`, `b8b3ac1b` |
| [#411](https://github.com/HazAT/ultimate/pull/411) | Match release replies to the swap request                                | `9e850750`, `8dc1c147` |
| [#413](https://github.com/HazAT/ultimate/pull/413) | Skip e2e preparation when ffmpeg has no libx264                          | `39f51448`, `4ae31e9e` |
| [#415](https://github.com/HazAT/ultimate/pull/415) | Fix queued Dream starts, patch docs, and test hygiene                    | `cfaf81e5`, `b0e55a3e` |
| [#419](https://github.com/HazAT/ultimate/pull/419) | Return focus to the editor after a file attach                           | `e37a4624`, `6fec70ba` |
| [#421](https://github.com/HazAT/ultimate/pull/421) | Kill a browser if its close call hangs                                   | `7b58d845`, `7c79d934` |
| [#422](https://github.com/HazAT/ultimate/pull/422) | Stop helper process groups when the host dies                            | `f74c73b2`, `54191e80` |
| [#423](https://github.com/HazAT/ultimate/pull/423) | Rebuild the web UI after a failed first build                            | `9a126f44`, `b878a878` |
| [#426](https://github.com/HazAT/ultimate/pull/426) | Serve the last web bundle while a new one rebuilds                       | `0c437642`, `89e42cae` |
| [#427](https://github.com/HazAT/ultimate/pull/427) | Block service workers so the question test sees answer requests          | `25c8cd4c`, `05c9db3e` |
| [#430](https://github.com/HazAT/ultimate/pull/430) | Carry card options and the old script folder into a new chapter's to-dos | `f97c913d`, `3dea5351` |
| [#434](https://github.com/HazAT/ultimate/pull/434) | Keep the main process error when cleanup also fails                      | `5d564f89`, `34bb41a9` |
| [#435](https://github.com/HazAT/ultimate/pull/435) | Keep 402 billing outages in their own health slot                        | `cf61ac79`, `9a5add64` |
| [#436](https://github.com/HazAT/ultimate/pull/436) | Fetch model families again when a newer revision arrives                 | `a0c5e9ef`, `860bf680` |
| [#438](https://github.com/HazAT/ultimate/pull/438) | Ignore old refresh results                                               | `0a368706`, `000a21ce` |
| [#439](https://github.com/HazAT/ultimate/pull/439) | Limit watchdog receipts and process environments by directory            | `d549ce3b`, `0e80015d` |
| [#440](https://github.com/HazAT/ultimate/pull/440) | Fix flaky supervisor teardown and extension watcher races                | `d42a3639`, `2f7a5274` |
| [#441](https://github.com/HazAT/ultimate/pull/441) | Show an actionable error for an unknown extension action                 | `2fb817d4`, `fe3de4bb` |
| [#443](https://github.com/HazAT/ultimate/pull/443) | Keep a landed branch open while background commands run                  | `93f48edb`, `b3639e0d` |
| [#444](https://github.com/HazAT/ultimate/pull/444) | Link extension folders by name when the check runs                       | `f21a21c7`, `c5c74060` |
| [#446](https://github.com/HazAT/ultimate/pull/446) | Read branch, commit, and dirty state with one Git status call            | `3ace1911`, `e1e0ca74` |
| [#447](https://github.com/HazAT/ultimate/pull/447) | Keep a running automation when history reaches 50 runs                   | `c1bb9691`, `c9bbf6e8` |
| [#448](https://github.com/HazAT/ultimate/pull/448) | Wait for the intent summary before the main model call                   | `c02aec0c`, `0b665004` |
| [#449](https://github.com/HazAT/ultimate/pull/449) | Load the Vite config without writing to the install                      | `20062f00`, `dab9485e` |
| [#450](https://github.com/HazAT/ultimate/pull/450) | Send Pi telemetry through the configured pi-otel                         | `7e38e938`, `a6ee56d6` |
| [#451](https://github.com/HazAT/ultimate/pull/451) | Mark an unanswered read as unread                                        | `0b2c66fb`, `3bd8c166` |
| [#453](https://github.com/HazAT/ultimate/pull/453) | Keep automation state reset in its durable delivery task                 | `48a0099f`, `c76e51ae` |
| [#455](https://github.com/HazAT/ultimate/pull/455) | Forward images when a parent starts or messages a child                  | `7be684b5`, `a2e10059` |
| [#457](https://github.com/HazAT/ultimate/pull/457) | Find a GitHub remote behind an SSH host alias                            | `be045d48`, `30a4ba1b` |
| [#458](https://github.com/HazAT/ultimate/pull/458) | Let a parent steer a busy child                                          | `d2dbc24c`, `1f3bc574` |
| [#459](https://github.com/HazAT/ultimate/pull/459) | Name the Git failure in the tool gate                                    | `648575c3`, `4a8a92c9` |
| [#462](https://github.com/HazAT/ultimate/pull/462) | Keep task links when a Plan worker changes                               | `2776545e`, `56cb3117` |
| [#468](https://github.com/HazAT/ultimate/pull/468) | Skip node_modules and .git when copying a linked preview                 | `2f1086cb`, `25f1ed76` |
| [#470](https://github.com/HazAT/ultimate/pull/470) | Send an open plan as a note before each model run                        | `5e0f1cce`, `223510b8` |
| [#471](https://github.com/HazAT/ultimate/pull/471) | Wait for the first branch answer before reading its run                  | `21248512`, `ced3b06d` |
| [#474](https://github.com/HazAT/ultimate/pull/474) | Save agent forms to the last overlay                                     | `2e64175d`, `13d4ff2b` |
| [#478](https://github.com/HazAT/ultimate/pull/478) | Conclude a watcher when its script ends                                  | `cce35d06`, `56522c44` |
| [#481](https://github.com/HazAT/ultimate/pull/481) | Keep test servers out of the model cache                                 | `39db84e1`, `4f9dd97e` |
| [#483](https://github.com/HazAT/ultimate/pull/483) | Dismiss an extension error card until its error changes                  | `2048e415`, `e9b94125` |
| [#484](https://github.com/HazAT/ultimate/pull/484) | Link card and message numbers in transcripts                             | `0023597c`, `e82e25d1` |
| [#486](https://github.com/HazAT/ultimate/pull/486) | Wait for the watcher before removing a landed file                       | `7b062e22`, `5c653d70` |
| [#488](https://github.com/HazAT/ultimate/pull/488) | Save the operation and its length when a message is too long             | `292726fc`, `cbd24a32` |
| [#489](https://github.com/HazAT/ultimate/pull/489) | List open work and missing handoff items in Dream prepare                | `43bbf1bc`, `1ea4b0c9` |
| [#490](https://github.com/HazAT/ultimate/pull/490) | Group Dream failures by the calling entry                                | `916218f7`, `8cfa91ec` |
| [#491](https://github.com/HazAT/ultimate/pull/491) | Change the theme only when it changes                                    | `73dfc2c0`, `04a08f25` |

### Outside contributions in the December 9 sync

`git log --merges --format='%h %s' d872c7e0..0634e2ec` lists the sync's merges. Forty-four outside pull requests appear in merge subjects that name `PR #<n>`, `pull request #<n>`, or `pr-<n>`. Each row gives the source commit and the merge that brought it into upstream history.

| PR                                                 | Change                                                         | Work commit and merge  |
| -------------------------------------------------- | -------------------------------------------------------------- | ---------------------- |
| [#492](https://github.com/HazAT/ultimate/pull/492) | Change, disable, and reset command shortcuts                   | `3a30e891`, `70272293` |
| [#494](https://github.com/HazAT/ultimate/pull/494) | Stop the lander from bypassing project checks or push settings | `3ffeb666`, `fe5ac3ba` |
| [#496](https://github.com/HazAT/ultimate/pull/496) | Include tool schemas in MCP error results                      | `b6b4c736`, `9ec88354` |
| [#499](https://github.com/HazAT/ultimate/pull/499) | Keep one open question card per branch                         | `f0d322ec`, `6106e4bd` |
| [#501](https://github.com/HazAT/ultimate/pull/501) | Make a dismissed question final for its asker                  | `30e49298`, `a24b811d` |
| [#504](https://github.com/HazAT/ultimate/pull/504) | Build the web UI only for tests that need a browser            | `0b903915`, `31438dd6` |
| [#505](https://github.com/HazAT/ultimate/pull/505) | Stop retries after repeated model stalls                       | `0f7eedfa`, `593f69c2` |
| [#506](https://github.com/HazAT/ultimate/pull/506) | Show tool names when MCP gets an unknown call                  | `c7db6faf`, `777365b0` |
| [#507](https://github.com/HazAT/ultimate/pull/507) | Verify user extensions on a preview after an edit              | `9dcb21a2`, `f529df70` |
| [#509](https://github.com/HazAT/ultimate/pull/509) | Stop watchdog scans from rescanning old tasks                  | `e7cd7d66`, `cce4b4ac` |
| [#510](https://github.com/HazAT/ultimate/pull/510) | Copy a closed database for pre-swap backup                     | `d72b8cf9`, `b53d325e` |
| [#512](https://github.com/HazAT/ultimate/pull/512) | Show the failed task or message on expanded subagent calls     | `3563cf5e`, `d04cabe0` |
| [#516](https://github.com/HazAT/ultimate/pull/516) | Let a concluded branch answer as a note                        | `092e1ae6`, `1b8d8045` |
| [#517](https://github.com/HazAT/ultimate/pull/517) | Render conversation mentions in to-do text as chips            | `68101c9f`, `18c4dfca` |
| [#518](https://github.com/HazAT/ultimate/pull/518) | Keep Enter and letters on focused option-preview links         | `155db05e`, `4c8f8651` |
| [#519](https://github.com/HazAT/ultimate/pull/519) | Tell woken branches when an empty answer sends nothing         | `2d906dae`, `cccbc6ea` |
| [#520](https://github.com/HazAT/ultimate/pull/520) | Let an open transcript release history above its end           | `eef90a89`, `4a490589` |
| [#522](https://github.com/HazAT/ultimate/pull/522) | Wait for same-file edits before reading                        | `527bb2e6`, `a4d2e260` |
| [#523](https://github.com/HazAT/ultimate/pull/523) | Recover an automation run after a continuation                 | `0fb7739a`, `ebafc79d` |
| [#527](https://github.com/HazAT/ultimate/pull/527) | Give lander Git rewrites longer timeouts                       | `5600f6be`, `906e9c4e` |
| [#528](https://github.com/HazAT/ultimate/pull/528) | Use one-line watcher `FIRE` text                               | `f0b7bac4`, `d34feaa2` |
| [#529](https://github.com/HazAT/ultimate/pull/529) | Name how to renew an expired credential                        | `69388304`, `02eedd62` |
| [#530](https://github.com/HazAT/ultimate/pull/530) | Show shortcut hints while the user holds Command               | `a61efda2`, `05f1db92` |
| [#533](https://github.com/HazAT/ultimate/pull/533) | Wait for macOS process groups to end                           | `fb4f8eb1`, `5fc7ec8f` |
| [#534](https://github.com/HazAT/ultimate/pull/534) | Make workspaces e2e crash after preparation starts             | `a4537be5`, `cd1bc28e` |
| [#535](https://github.com/HazAT/ultimate/pull/535) | Build the UI before the UI-step e2e test                       | `46449ac9`, `85c39f9d` |
| [#536](https://github.com/HazAT/ultimate/pull/536) | Serve bash-interrupt e2e from a prebuilt copy                  | `c2780d4a`, `779e160f` |
| [#537](https://github.com/HazAT/ultimate/pull/537) | Read the late-notice callback from its facet in server tests   | `ec27f136`, `8a4dcdcc` |
| [#540](https://github.com/HazAT/ultimate/pull/540) | Resolve message targets from closed chapters                   | `c2fbf96d`, `b84fd55f` |
| [#543](https://github.com/HazAT/ultimate/pull/543) | Send a goal note only when it would differ                     | `b68cef9d`, `134d4b23` |
| [#544](https://github.com/HazAT/ultimate/pull/544) | Keep an automation run profile in its manifest                 | `69d989af`, `9391a38e` |
| [#549](https://github.com/HazAT/ultimate/pull/549) | Open `obsidian://` links in the vault                          | `e84958e9`, `95248ec1` |
| [#552](https://github.com/HazAT/ultimate/pull/552) | Name the supervisor teardown step that stalled                 | `8b50832e`, `76519b3c` |
| [#553](https://github.com/HazAT/ultimate/pull/553) | Name automations left behind by a chapter switch               | `fa3b5d3a`, `180d3858` |
| [#566](https://github.com/HazAT/ultimate/pull/566) | Let a dream automation ask again in its chapter                | `ee203314`, `d952927c` |
| [#568](https://github.com/HazAT/ultimate/pull/568) | Show empty lines in Markdown code blocks                       | `8fa9b5ed`, `8606d6f5` |
| [#569](https://github.com/HazAT/ultimate/pull/569) | Fix ACP test call timing                                       | `6147e423`, `9a2181aa` |
| [#570](https://github.com/HazAT/ultimate/pull/570) | Find pi-opentelemetry through Pi's package manager             | `6e4d780f`, `949fb094` |
| [#575](https://github.com/HazAT/ultimate/pull/575) | Refuse isolated starts outside a Git repository                | `abf12f2f`, `0884ac8c` |
| [#577](https://github.com/HazAT/ultimate/pull/577) | Wait through host sleep before watchdog continuations          | `962de1b5`, `49583235` |
| [#578](https://github.com/HazAT/ultimate/pull/578) | Show nested ACP work in the sidebar                            | `9a58e0d8`, `a9f6ac69` |
| [#579](https://github.com/HazAT/ultimate/pull/579) | Apply standing-agent edits at the next input                   | `cad9aa80`, `b4db2a4e` |
| [#582](https://github.com/HazAT/ultimate/pull/582) | Explain the automation fire-rate cap                           | `ef2c2f9b`, `dd9e852c` |
| [#584](https://github.com/HazAT/ultimate/pull/584) | View images full screen with zoom, pan, and navigation         | `ff5636c0`, `fa7ef161` |

### Outside contributions in the December 16 sync

`git log --merges --format='%h %s' 0634e2ec..601de180` lists the sync's merges. Thirty-five outside pull requests appear in merge subjects that name `PR #<n>`, `pull request #<n>`, or `pr-<n>`. Each row gives the source commit and the merge that brought it into upstream history. Three pull requests have more than one work commit: #608 (`8920cae1`, `7ff6ef15`, `cf2c8659`), #623 (`b2902b4c`, `a18c47b5`, `f14e8ed4`), and #624 (`a5cf020b`, `e592c84a`).

| PR                                                 | Change                                                               | Work commit and merge  |
| -------------------------------------------------- | -------------------------------------------------------------------- | ---------------------- |
| [#583](https://github.com/HazAT/ultimate/pull/583) | Name the way out in the settle refusal                               | `368d8610`, `b6ae8e2c` |
| [#587](https://github.com/HazAT/ultimate/pull/587) | Keep large conversation trees responsive in the sidebar              | `90009ee8`, `73cd5456` |
| [#592](https://github.com/HazAT/ultimate/pull/592) | Keep the added time of a carried to-do                               | `23ae40a0`, `845ad616` |
| [#597](https://github.com/HazAT/ultimate/pull/597) | Let Enter break the line in a question note                          | `378ea5f1`, `387d290e` |
| [#598](https://github.com/HazAT/ultimate/pull/598) | Show the open questions note once per change, compaction, or day     | `90860b80`, `849d1b63` |
| [#599](https://github.com/HazAT/ultimate/pull/599) | Name the provider, model, and conversation of a rate limit           | `e15f3719`, `e349c417` |
| [#601](https://github.com/HazAT/ultimate/pull/601) | Let a compaction summary use the model's output limit                | `038f89c7`, `6c649cf5` |
| [#602](https://github.com/HazAT/ultimate/pull/602) | Count a retried dream branch as the dream                            | `ccfbb02d`, `61eb44c8` |
| [#603](https://github.com/HazAT/ultimate/pull/603) | Skip classify while an account error pauses it                       | `ea9e22ff`, `87daa12a` |
| [#604](https://github.com/HazAT/ultimate/pull/604) | Leave a refused message out of later requests                        | `b8385f53`, `5fd293cc` |
| [#608](https://github.com/HazAT/ultimate/pull/608) | Conclude the conversation of a finished prompt run                   | `8920cae1`, `86a68f89` |
| [#616](https://github.com/HazAT/ultimate/pull/616) | Keep the title that a branch starts with                             | `042f1c7f`, `541dfae2` |
| [#618](https://github.com/HazAT/ultimate/pull/618) | Name the shape of `ultimate.entries()` in the prompt                 | `d8bef975`, `80378374` |
| [#619](https://github.com/HazAT/ultimate/pull/619) | Name the setting that fixes a failed Chromium sandbox                | `cc027aba`, `07c0a420` |
| [#623](https://github.com/HazAT/ultimate/pull/623) | Count the calls of a poll into trace-sealed extensions with the poll | `b2902b4c`, `f1110af5` |
| [#624](https://github.com/HazAT/ultimate/pull/624) | Run tests in a Git checkout inside the project                       | `a5cf020b`, `6ffafee8` |
| [#626](https://github.com/HazAT/ultimate/pull/626) | List only the files that the stale-reference check reads             | `b8db5e17`, `e3e72d55` |
| [#630](https://github.com/HazAT/ultimate/pull/630) | Skip subagents in a bulk conclude                                    | `4856e6f3`, `16f28c34` |
| [#640](https://github.com/HazAT/ultimate/pull/640) | Answer a read of a URL with the tool that fetches it                 | `7358fa4f`, `29a68d92` |
| [#641](https://github.com/HazAT/ultimate/pull/641) | Ignore a leading `(?i)` in an MCP match                              | `b22a5f4d`, `18bf6bf3` |
| [#643](https://github.com/HazAT/ultimate/pull/643) | Classify provider refusals in trace                                  | `6720ac83`, `52cc5788` |
| [#648](https://github.com/HazAT/ultimate/pull/648) | Show the awaiting-reply pointer when a transcript opens late         | `db865ace`, `275154b6` |
| [#650](https://github.com/HazAT/ultimate/pull/650) | Isolate a branch only in a Git repository by default                 | `9da6f8d0`, `38cf54cd` |
| [#661](https://github.com/HazAT/ultimate/pull/661) | Confirm before a remote image opens in a new tab                     | `039a203b`, `fbf16255` |
| [#662](https://github.com/HazAT/ultimate/pull/662) | Treat a paused classify as an advisory skip in recall                | `d7b1fd43`, `9ba81784` |
| [#664](https://github.com/HazAT/ultimate/pull/664) | Allow image download extensions from MIME subtypes                   | `ef8be08c`, `b16230e2` |
| [#666](https://github.com/HazAT/ultimate/pull/666) | Name the fix for bash timeouts and a dropped browser                 | `4d72d40f`, `9c5ebeab` |
| [#670](https://github.com/HazAT/ultimate/pull/670) | Read the agents of another project with `ultimate.agents`            | `74a4c702`, `588000bf` |
| [#680](https://github.com/HazAT/ultimate/pull/680) | Skip failed assistant turns when context usage is read               | `e74aaf01`, `829a4f64` |
| [#681](https://github.com/HazAT/ultimate/pull/681) | Treat a project that shares the user agent folder as user scope      | `c20ede2f`, `17f61bd0` |
| [#682](https://github.com/HazAT/ultimate/pull/682) | Put named projects first with `projects.order`                       | `f0afb937`, `1b291fe2` |
| [#683](https://github.com/HazAT/ultimate/pull/683) | Keep the sparse index collapsed and scope stale-reference checks     | `cdae2f42`, `61bceedc` |
| [#684](https://github.com/HazAT/ultimate/pull/684) | Admit only same-site requests to extension actions                   | `fb831d95`, `30cabcc5` |
| [#685](https://github.com/HazAT/ultimate/pull/685) | Send `nosniff` and a referrer policy on every response               | `5f8824c1`, `2f9cf66d` |
| [#699](https://github.com/HazAT/ultimate/pull/699) | Copy the user's `AGENTS.md` and `CLAUDE.md` into preview homes       | `2f6b2221`, `a44a6258` |

### Era 16: Release 2026.12.2 and extensions

Release `2026.12.2` (`448339b8`) brings the returning `video` extension (`d8a65657`), chunked video uploads (`d03ba8d2`), prompt bars (`86eb99b5`), place links (`21fbdfa1`), and shared speech providers (`3768e5b6`). Later era 16 commits add live thinking summaries (`9e91d5c6`) and message quotes (`64f8f910`). D031 and D049 change to record the new resource and automation rules.

### Outside contributions in the December 23 sync

`git log --merges --format='%h %s' 601de180..62e250ce` lists the sync's merges. Forty-nine outside pull requests appear in merge subjects that name `PR #<n>`, `pull request #<n>`, `branch 'pr-<n>'`, or `branch 'pr<n>'`, excluding `2b129939` (`Merge main into PR #809 branch`). Each row gives the work commit or commits from the merged side, then the merge commit. Pull requests #713, #743, #777, and #818 include multiple work commits.

| PR                                                 | Change                                                                                       | Work commit(s) and merge           |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------- |
| [#703](https://github.com/HazAT/ultimate/pull/703) | Retry a dropped OpenAI voice connection so reading can continue                              | `a429c905`, `f2aceb16`             |
| [#707](https://github.com/HazAT/ultimate/pull/707) | Show the active model when its family differs from the saved family                          | `320776ab`, `12e3fac9`             |
| [#708](https://github.com/HazAT/ultimate/pull/708) | Group repeated browser errors and limit diagnostics for each call                            | `639bea30`, `95ca517a`             |
| [#709](https://github.com/HazAT/ultimate/pull/709) | Ask before disabling project setup                                                           | `ece0358e`, `7d3b9974`             |
| [#710](https://github.com/HazAT/ultimate/pull/710) | Report missing required arguments before calling an MCP server                               | `b29a834f`, `2396aee1`             |
| [#713](https://github.com/HazAT/ultimate/pull/713) | Read the sans and mono font settings in every font rule                                      | `d277cc07`, `1f3a67ef`, `22e05c46` |
| [#714](https://github.com/HazAT/ultimate/pull/714) | Warn when a subagent uses the parent model as a fallback                                     | `cdfeaba6`, `42bca065`             |
| [#715](https://github.com/HazAT/ultimate/pull/715) | Report React-only web facets during extension discovery                                      | `420ed2b9`, `7d1011c0`             |
| [#716](https://github.com/HazAT/ultimate/pull/716) | Retire renamed or deleted standing agents without a restart                                  | `6712ff31`, `61c2df64`             |
| [#717](https://github.com/HazAT/ultimate/pull/717) | Wait for the final browser key press to flush in the test                                    | `f69bd26b`, `fe599574`             |
| [#718](https://github.com/HazAT/ultimate/pull/718) | Tell Send clicks apart from long presses in the keyboard test                                | `9c3a5817`, `7ea2dd84`             |
| [#721](https://github.com/HazAT/ultimate/pull/721) | Limit the conversations that Codemode can list                                               | `96430a37`, `0fc42362`             |
| [#724](https://github.com/HazAT/ultimate/pull/724) | Treat a folder with a non-link `.git` file as its own decision root                          | `fccee338`, `1ae98038`             |
| [#730](https://github.com/HazAT/ultimate/pull/730) | Keep picker search unfocused on touch keyboards                                              | `60ec6356`, `cd9ff2e7`             |
| [#731](https://github.com/HazAT/ultimate/pull/731) | Release a finished worktree when its commits have been pushed                                | `817b5fa1`, `d2306a3a`             |
| [#732](https://github.com/HazAT/ultimate/pull/732) | Limit trace rows by the largest row ID without scanning an offset                            | `d65a0909`, `9980d4d2`             |
| [#734](https://github.com/HazAT/ultimate/pull/734) | List each accepted form when a schedule cannot be read                                       | `5aff618c`, `a358c64c`             |
| [#743](https://github.com/HazAT/ultimate/pull/743) | Explain that `ultimate.*` globals return promises and suggest `await`                        | `96fdb836`, `2e118d0f`, `23c63d8d` |
| [#747](https://github.com/HazAT/ultimate/pull/747) | Run lander checks without the host `NODE_ENV` value                                          | `43ea4d45`, `dc3116a5`             |
| [#756](https://github.com/HazAT/ultimate/pull/756) | Do not use installed Google Chrome as a browser fallback                                     | `ca6e7e35`, `147b1c26`             |
| [#757](https://github.com/HazAT/ultimate/pull/757) | Name the next step in errors and prompts                                                     | `33f6d92e`, `b52edacc`             |
| [#762](https://github.com/HazAT/ultimate/pull/762) | Stop check processes that run outside the process group                                      | `30c48076`, `3e788e40`             |
| [#765](https://github.com/HazAT/ultimate/pull/765) | Refuse to kill a process found by a process lookup                                           | `a2290a5c`, `fdaa770d`             |
| [#770](https://github.com/HazAT/ultimate/pull/770) | Include the recipient ID and title in a message result                                       | `f15b5e2a`, `e2aa52c3`             |
| [#772](https://github.com/HazAT/ultimate/pull/772) | Zoom the agent lanes and events to a selected time range                                     | `50308818`, `ac6775cb`             |
| [#777](https://github.com/HazAT/ultimate/pull/777) | Count a branch's unlanded commits without its target branch commits                          | `34a53dec`, `2d9a5462`, `9dac61a4` |
| [#781](https://github.com/HazAT/ultimate/pull/781) | Limit self-improve scout tasks to evidence from the repository                               | `5b7601bf`, `ff4c5d8e`             |
| [#783](https://github.com/HazAT/ultimate/pull/783) | Give a new thread the source conversation's full prompt prefix                               | `04208325`, `89d1fc13`             |
| [#786](https://github.com/HazAT/ultimate/pull/786) | Start a thread from an Inbox to-do                                                           | `18995fb6`, `db66788a`             |
| [#789](https://github.com/HazAT/ultimate/pull/789) | Save `responseModel` in model call trace results                                             | `17930208`, `8aec9e5f`             |
| [#791](https://github.com/HazAT/ultimate/pull/791) | Limit child conversation references in goal tasks and decision cards                         | `8cde51e2`, `e9284e56`             |
| [#796](https://github.com/HazAT/ultimate/pull/796) | State that a refused test command ran no tests and keep personal extensions during migration | `7ff05388`, `b750a384`             |
| [#797](https://github.com/HazAT/ultimate/pull/797) | Reuse one web build and source copy in two slow end-to-end tests                             | `ea7f25d9`, `9f185bcd`             |
| [#798](https://github.com/HazAT/ultimate/pull/798) | Add `submit` to the Workspaces API contract                                                  | `ada78546`, `d1d2128d`             |
| [#804](https://github.com/HazAT/ultimate/pull/804) | State the rule when config paths are refused                                                 | `de0bb569`, `3ce97c3d`             |
| [#806](https://github.com/HazAT/ultimate/pull/806) | Reference conversations from the composer and sidebar                                        | `fdb088d2`, `f85db2d6`             |
| [#807](https://github.com/HazAT/ultimate/pull/807) | Renew the cache after a tool ends a run. Estimate one-hour writes at twice the input price   | `e5d3223b`, `007d6b53`             |
| [#808](https://github.com/HazAT/ultimate/pull/808) | Skip the remote pre-merge when the submission already includes it                            | `99ada353`, `4f114579`             |
| [#809](https://github.com/HazAT/ultimate/pull/809) | Read a project's trust decision without locking Pi's trust file                              | `4dc81f5f`, `bd1f1012`             |
| [#810](https://github.com/HazAT/ultimate/pull/810) | Use a 30-second retry countdown in the context test so it never formats as 1m                | `877f2e35`, `9d28c009`             |
| [#818](https://github.com/HazAT/ultimate/pull/818) | Expose `McpApi` for extension tool calls                                                     | `7f2311c6`, `70f87631`, `e2c1d677` |
| [#821](https://github.com/HazAT/ultimate/pull/821) | Keep the Inbox sidebar in place when tabs are empty                                          | `296bcfb5`, `4d91cfb3`             |
| [#824](https://github.com/HazAT/ultimate/pull/824) | State which part of ShowMe requires an OpenAI login                                          | `35389f24`, `6b8f9cd8`             |
| [#825](https://github.com/HazAT/ultimate/pull/825) | Show a smooth, live tokens-per-second rate                                                   | `b0dd9e00`, `b6b42f22`             |
| [#827](https://github.com/HazAT/ultimate/pull/827) | Keep custom-prompt automations after a restart                                               | `0c5c518c`, `fc625414`             |
| [#828](https://github.com/HazAT/ultimate/pull/828) | Save the process-group run marker so recovery can stop escaped children                      | `7596bdb1`, `35f19bae`             |
| [#830](https://github.com/HazAT/ultimate/pull/830) | Keep generated titles stable when replies refresh                                            | `a2a082f5`, `9e62ba3b`             |
| [#836](https://github.com/HazAT/ultimate/pull/836) | Copy the source tree without filtering individual files                                      | `74853be7`, `5859136c`             |
| [#847](https://github.com/HazAT/ultimate/pull/847) | Skip the reload snapshot when the page moves to another origin                               | `860e2353`, `a14ec7de`             |

### Era 17: Move to Pi Roam and release 2026.12.3

Upstream announces that `HazAT/ultimate` is moving to Ultimate for Pi Roam (`c7b111c3`, `79a0e457`) and ships release `2026.12.3` (`f63ee10c`) as the last standalone app update before `main` switches over. The `farewell` extension shows a one-time card above `@ultimate`'s composer (`30849d25`, `701b2a73`), Update follows installed clones to `origin/durable` (`426cf413`), `cli` 1.0.1 moves to `ultimate@1` and `durable` (`0d0ee8d0`, `96db5b93`, `4e2ff7c6`), release CI checks tags against `durable` (`44e12914`), and `migrations/2026.12.3-message-reference.md` documents the `Release`, `v2Migration`, and `WorkNarratorInput` contract changes (`f7716f03`, `fc183e90`). Automations re-arm context conditions as soon as context drops below the threshold (`d95c19e2`, `2e8723fc`), workspaces rebuild crash-interrupted checkout removals (`e47114fd`), and `subagent stop` stops only the named child's background commands (`e612682a`).

### Outside contributions in the December 30 sync

`git log --merges --format='%h %s' 62e250ce..f63ee10c` lists the sync's merges. Twenty-four outside pull requests appear in merge subjects that name `PR #<n>`, `pull request #<n>`, or `branch 'pr-<n>'`, excluding `c196094a` (`Merge main into #873`). Each row gives the work commit from the merged side, then the merge commit.

| PR                                                 | Change                                                                                                           | Work commit and merge  |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------- |
| [#848](https://github.com/HazAT/ultimate/pull/848) | Gzip `GET /api/models` responses                                                                                 | `0e09a86c`, `55fc752a` |
| [#852](https://github.com/HazAT/ultimate/pull/852) | Schedule worktree release in the background on conclude                                                          | `c42465c9`, `e7a53063` |
| [#853](https://github.com/HazAT/ultimate/pull/853) | Leave keyboard shortcuts to focused place buttons inside question cards                                          | `153ac9aa`, `9c83af6f` |
| [#854](https://github.com/HazAT/ultimate/pull/854) | Skim only the requested range in windowed video quick looks                                                      | `77a6bd7d`, `75ba365f` |
| [#855](https://github.com/HazAT/ultimate/pull/855) | Stage unfinished attachment uploads outside the finished folder; `6326ba49` reserves `.partial` instead          | `22a4ad72`, `5441b88a` |
| [#857](https://github.com/HazAT/ultimate/pull/857) | Share thread, underway, and sidebar conversation memos across rows                                               | `78a5389d`, `dec129dd` |
| [#865](https://github.com/HazAT/ultimate/pull/865) | Query failed trace calls with `errors: true`; `08c2ec3f` moves unknown-key checks to Codemode                    | `36764aea`, `a5020f12` |
| [#867](https://github.com/HazAT/ultimate/pull/867) | Route nothing for Claude Code's "(no content)" placeholder                                                       | `5abc96db`, `f0e2dca8` |
| [#868](https://github.com/HazAT/ultimate/pull/868) | Land on a new Ultimate conversation once so a phone's sidebar stays open                                         | `9e9411a8`, `94781781` |
| [#870](https://github.com/HazAT/ultimate/pull/870) | List a symlinked project home once                                                                               | `1cc13f40`, `e1576aa3` |
| [#871](https://github.com/HazAT/ultimate/pull/871) | Binary-search code spans in mentions and quotes                                                                  | `018e4e8d`, `0666b8ca` |
| [#872](https://github.com/HazAT/ultimate/pull/872) | Quote machine names with spaces in project references                                                            | `dd6678ea`, `d6a3a4be` |
| [#873](https://github.com/HazAT/ultimate/pull/873) | Run tester and lander commands with `bash` from `PATH`, not `/bin/bash`                                          | `fa93dd70`, `c349e627` |
| [#874](https://github.com/HazAT/ultimate/pull/874) | Fast-forward in the lander regardless of the user's `merge.ff` setting                                           | `20a32892`, `68350ac5` |
| [#876](https://github.com/HazAT/ultimate/pull/876) | Reject unknown read options in Codemode                                                                          | `f56d6a5e`, `ff2a2f16` |
| [#877](https://github.com/HazAT/ultimate/pull/877) | Keep the page in the back/forward cache with the composer focused                                                | `106819d2`, `6aafdf83` |
| [#882](https://github.com/HazAT/ultimate/pull/882) | Skip inherited history and yield between sidebar activity pages                                                  | `15883e69`, `ee6fac79` |
| [#884](https://github.com/HazAT/ultimate/pull/884) | Clarify in the ask tool that drafts go in top-level text or option preview                                       | `ad3b10ef`, `2c4402a8` |
| [#885](https://github.com/HazAT/ultimate/pull/885) | Evaluate `props.children` once in UI kit wrappers so image viewer arrows step one image                          | `37eb625b`, `5e69ee81` |
| [#886](https://github.com/HazAT/ultimate/pull/886) | Step through a card's forwarded images in the image viewer; `aee436b7` moves the group to the Inbox reading pane | `67b0f77e`, `1341dbe1` |
| [#889](https://github.com/HazAT/ultimate/pull/889) | Keep the host answering during a Codemode history search                                                         | `0ec8d349`, `a0d6363f` |
| [#891](https://github.com/HazAT/ultimate/pull/891) | Include the tailnet URL in the `instance list` tool result                                                       | `c46589ef`, `2aeb5f68` |
| [#892](https://github.com/HazAT/ultimate/pull/892) | Re-arm context conditions on compaction, threshold change, and low thresholds                                    | `d95c19e2`, `98768c18` |
| [#893](https://github.com/HazAT/ultimate/pull/893) | Yield overlay swipe-to-close to horizontal scrolling and ignore multi-touch                                      | `8e17144c`, `69da9915` |

## Life of a change unit

At the snapshot, a change unit reaches `main` in these steps:

1. @ultimate starts a coordinator branch with the `branch` tool (`extensions/messages/branch.ts`)
2. The workspaces extension makes an isolate on Git branch `ultimate/<hash>-<n>`. `<n>` is the conversation ID, and `<hash>` comes from the home path (`extensions/workspaces/workspaces.ts`)
3. A Git hook of the `bash` tool adds `Ultimate-Conversation: <n>` to a commit without that trailer (`df00cf20`, `extensions/coding-tools/server.ts`). Rewritten commits keep their existing attribution (`df00cf20`)
4. Workers commit in their isolates. The coordinator merges their Git branches and `main` into its own
5. The coordinator calls `workspace submit`. Code of the landing queue merges the tip, then runs checks from `.ultimate/settings.json`
6. The code fast-forwards the target and pushes it (`extensions/workspaces/lander.ts`)
7. The lander notes the submitter and concludes it unless work remains under way. It sends its report to the owner of the starter. Only a concluded branch wakes that owner; otherwise the report is a note ([D042](decisions/D042-model-free-landing.md), `extensions/workspaces/lander.ts`)
8. A concluded branch releases its eligible checkout (`extensions/workspaces/lander.ts`). @ultimate keeps each branch's outcome and landed commits in its compaction summary (`extensions/lineage/server.ts`)

The landing queue uses `git merge` defaults (`extensions/workspaces/lander.ts`). Git makes a landing merge only if it cannot fast-forward. Its message is `Merge <sha> from #<n> into main` (`extensions/workspaces/lander.ts`). Since `9a79b7f9`, the message also carries the trailer `Ultimate-Conversation: <n>`. The trailer let the overlap note of a resumed branch name its conversation, until `89780b1b` removed that note (`607dd8ca`).

The 684 landing merges with `#<n>` name 671 conversations (`git log --merges --format=%s f63ee10c`). Of these conversations, 511 appear in the work trailers, and the other 160 do not (`git log --no-merges --format='%(trailers:key=Ultimate-Conversation,valueonly)' f63ee10c`). Their landings contain work from other conversations, as `0eb16c0` shows below. The other units reached `main` by a fast-forward or through another unit, given those merge subjects and trailers (inferred).

Landings and their commit trailers can name different conversations. `0eb16c0` names `#209732`. Its commit `8c44921` has trailer `216060`.

### Commit shapes

`git log --merges --format=%s f63ee10c` shows 1,552 merges in six shapes:

| Shape                         | Subject                                       | Merges |
| ----------------------------- | --------------------------------------------- | -----: |
| Landing merge                 | `Merge <sha> from #<n> into main`             |    684 |
| Landing merge, old name       | `Merge <sha> from W<n> into main`             |     15 |
| Merge of `main` into a branch | `Merge branch 'main' into ultimate/...`       |    205 |
| Merge of a child              | `Merge branch 'ultimate/<hash>-<m>' into ...` |    106 |
| Merge by hand                 | `chore(integration): ...`                     |     24 |
| Other                         | Free text                                     |    518 |

The row for merges of `main` also counts subjects that start with `Merge main`, and remote-tracking merges of `origin/main` or `coord/main`. Of the 699 landing merges of both shapes, 226 have no trailer and 473 carry trailers (`git log --merges --format='%s %(trailers:key=Ultimate-Conversation,valueonly)' f63ee10c`). Five name conversation 30726, including conflict repair in `23f26ba` (inferred from its body). Two name conversation 377718. The 466 landing merges after `9a79b7f9` name their own conversation. The Other row includes pull request merges and merges of `pr-*` or satellite branches. Its share of all merges grew most in the November 9 sync, from 11.8 to 17.7 percent (53 of 448, then 98 of 553), because outside pull requests land through such merges ([Era 10](#era-10-outside-contributions)). At `11c89136`, the share was 17.9 percent (102 of 570). At `6b6d88b6`, it was 23.6 percent (171 of 726), because the November 18 sync landed 60 outside pull requests. At `e8abe7f1`, it was 24.6 percent (234 of 951). At `d872c7e0`, it was 25.7 percent (299 of 1,164). At `0634e2ec`, it was 27.4 percent (343 of 1,251). At `601de180`, it was 31.8 percent (444 of 1,396). At `62e250ce`, it was 32.9 percent (493 of 1,498). At `f63ee10c`, it is 33.4 percent (518 of 1,552). The December 2 sync lands 63 outside pull requests ([table](#outside-contributions-in-the-december-2-sync)). The December 9 sync lands 44 ([table](#outside-contributions-in-the-december-9-sync)). The December 16 sync lands 35 ([table](#outside-contributions-in-the-december-16-sync)). The December 16 sync also has 36 landings into the `v2` branch, `Merge <sha> from #<n> into v2`, which count as Other (`git log --merges --format=%s 0634e2ec..601de180 | rg -c 'into v2$'`). The December 23 sync lands 49 outside pull requests ([table](#outside-contributions-in-the-december-23-sync)). The December 30 sync lands 24 outside pull requests ([table](#outside-contributions-in-the-december-30-sync)). The six shapes partition all merges, as the command below checks.

### Reproduce the merge shapes

These patterns are disjoint. The remaining subjects are Other:

```sh
git log --merges --format=%s f63ee10c | awk '
	/^Merge [0-9a-f]+ from #[0-9]+ into main$/ { landing++; next }
	/^Merge [0-9a-f]+ from W[0-9]+ into main$/ { old++; next }
	/^Merge branch '\''main'\''/ || /^Merge main/ ||
	/^Merge remote-tracking branch '\''(origin|coord)\/main'\''/ { main++; next }
	/^Merge branch '\''ultimate\// { child++; next }
	/^chore\(integration\):/ { manual++; next }
	{ other++ }
	END { print landing, old, main, child, manual, other }
'
```

Output: `684 15 205 106 24 518`.

### How the process changed

- Eras 1 and 2: each commit went to `main` directly. No merge predates 2026-10-12
- Era 3: on 2026-10-12, 20 `chore(integration)` merges, such as `d37887a`, put work on `main`. Git does not show which agent made them. The landing queue began on 2026-10-13 (`5c36dcd`). `1d94cbc6` is the first landing merge, and it names `W25966`
- Era 4: `2166faa` is the first work commit with a trailer, on 2026-10-14. `19f960d` changed the label `W<n>` to `#<n>`, and `930d33e` is the first `#<n>` landing merge. 32 work commits on 2026-10-14 and 2026-10-15 have no trailer
- Eras 5 to 17: 236 work commits have no trailer (211 in eras 5 to 15, 21 in era 16, and 4 in era 17) (`git log --no-merges --format='%ad %h %(trailers:key=Ultimate-Conversation,valueonly)' --date=short f63ee10c | awk '$1 >= "2026-10-17" && NF == 2' | wc -l`). The exceptions to 2026-11-01 are `ce2d46ab`, `d3c39fd`, `d0afb3e1`, `61b25245`, `2affc7ad`, `61a3f990`, `73d018f4`, `7849a479`, `b2b46f1c`, `741ec0da`, `81a29ea1`, `5edd9810`, `fc77dee5`, `5b4de93a`, and `751b5e44`. The November 9 sync adds `dbe9bb50`, `c21f2d6d`, `c99fc625`, `526412e5`, `29b5223d`, `f46c0050`, and `baeece3d`. All of them come from outside pull requests (inferred from the [table](#outside-contributions-in-the-november-9-sync)). The November 18 sync adds 20 more, all from outside pull requests: `e4a143e3`, `e59a9873`, `23d2f511`, `46bdb0dd`, `865d214b`, `8030aac9`, `5015bf60`, `c4b6f915`, `3b6fb3f2`, `439487f2`, `051cf3cb`, `ef16ed0c`, `934c0817`, `debca6f4`, `7b2c18d8`, `8a951c93`, `e8035d0e`, `06bec5e5`, `569ccc43`, and `ceeaae56` ([table](#outside-contributions-in-the-november-18-sync)). The November 25 sync adds 44 more. All 44 have outside authors, from 18 author names (`git log --no-merges --format='%h %an %(trailers:key=Ultimate-Conversation,valueonly)' 6b6d88b6..e8abe7f1`). @ultimate starts branches (`c685a27`). The December 2 sync adds 40 untrailed work commits: `73dfc2c0`, `43bbf1bc`, `7b062e22`, `39db84e1`, `916218f7`, `292726fc`, `2e64175d`, `2776545e`, `7be684b5`, `648575c3`, `be045d48`, `0b2c66fb`, `7e38e938`, `20062f00`, `f21a21c7`, `3ace1911`, `c1bb9691`, `c02aec0c`, `2fb817d4`, `d549ce3b`, `0a368706`, `a0c5e9ef`, `d42a3639`, `cf61ac79`, `5d564f89`, `7b58d845`, `9a126f44`, `f74c73b2`, `9e850750`, `b9ccff9f`, `f082bea6`, `e7b91a2f`, `e5c063cc`, `d5d2d0e4`, `ce99160b`, `9fa15c68`, `ed87f0ca`, `2cdc8b6e`, `5e6e7971`, and `6ad14aca` (`git log --no-merges --format='%h %(trailers:key=Ultimate-Conversation,valueonly)' e8abe7f1..d872c7e0 | awk 'NF == 1' | wc -l`).
- The December 9 sync adds 34 untrailed work commits: `cad9aa80`, `9a58e0d8`, `c2995674`, `6e4d780f`, `8fa9b5ed`, `fa3b5d3a`, `8b50832e`, `e84958e9`, `abf12f2f`, `69d989af`, `a4537be5`, `ec27f136`, `c2780d4a`, `46449ac9`, `fb4f8eb1`, `a61efda2`, `f0b7bac4`, `0fb7739a`, `d21629b2`, `527bb2e6`, `eef90a89`, `2d906dae`, `092e1ae6`, `d72b8cf9`, `e7cd7d66`, `9dcb21a2`, `c7db6faf`, `0f7eedfa`, `0b903915`, `30e49298`, `3b8efe31`, `f0d322ec`, `b0a84052`, and `3a30e891` (`git log --no-merges --format='%h %(trailers:key=Ultimate-Conversation,valueonly)' d872c7e0..0634e2ec | awk 'NF == 1' | wc -l`)
- The December 16 sync adds 20 untrailed work commits, all from the outside pull requests in its [table](#outside-contributions-in-the-december-16-sync): `90009ee8`, `23ae40a0`, `038f89c7`, `b8385f53`, `042f1c7f`, `cc027aba`, `d8bef975`, `b8db5e17`, `7358fa4f`, `b22a5f4d`, `6720ac83`, `db865ace`, `9da6f8d0`, `d7b1fd43`, `ef8be08c`, `039a203b`, `4d72d40f`, `f0afb937`, `cdae2f42`, and `2f6b2221` (`git log --no-merges --format='%h %(trailers:key=Ultimate-Conversation,valueonly)' 0634e2ec..601de180 | awk 'NF == 1' | wc -l`)
- The December 23 sync adds 39 untrailed work commits: `860e23537`, `74853be7c`, `a2a082f5a`, `b0dd9e006`, `35389f246`, `70f876316`, `7f2311c6f`, `fdb088d27`, `de0bb5691`, `9db6a888d`, `8cde51e21`, `ea7f25d9f`, `179302086`, `5b7601bf3`, `2d9a54620`, `34a53decc`, `f15b5e2a7`, `33f6d92e5`, `ca6e7e35d`, `43ea4d455`, `2e118d0f2`, `96fdb836d`, `5aff618c0`, `d65a0909e`, `817b5fa15`, `60ec63560`, `fccee338c`, `9c3a58179`, `f69bd26bc`, `420ed2b93`, `6712ff314`, `cdfeaba66`, `1f3a67ef1`, `d277cc077`, `b29a834ff`, `ece0358e7`, `639bea30a`, `320776aba`, `a429c9051` (`git log --no-merges --format='%h %(trailers:key=Ultimate-Conversation,valueonly)' 601de180..62e250ce | awk 'NF == 1'`)
- The December 30 sync adds 17 untrailed work commits: `8e17144cb`, `d95c19e29`, `c46589ef0`, `0ec8d3496`, `67b0f77ef`, `37eb625b7`, `ad3b10ef3`, `15883e695`, `c595724b8`, `106819d20`, `fa93dd709`, `f56d6a5e2`, `20a328929`, `36764aeac`, `78a5389d3`, `c42465c92`, and `0e09a86c9` (`git log --no-merges --format='%h %(trailers:key=Ultimate-Conversation,valueonly)' 62e250ce..f63ee10c | awk 'NF == 1'`)
- Era 10: since `9a79b7f9` on 2026-11-07, each landing merge carries the trailer of its conversation. Outside pull requests reach a coordinator's Git branch through `Merge branch 'pr-<n>'` or `Merge PR #<n>`, and then land through the queue (inferred from `fcf7585d` and `9d77dced`)
- Era 12: since `1e9f8a23` on 2026-11-22, the lander runs `pnpm test:affected` instead of both whole suites. The commit says that the two suites took about 3.2 minutes of each landing ([B10](bricks/B10-isolates-previews-lander.md))
- Era 15: from 2026-12-08 to 2026-12-11, the v2 work lands on the Git branch `v2` through `Merge <sha> from #<n> into v2` (`d4bce894`). After `0639e905` points the project setup at `main` again, landings go to `main` again (`bd0f2ca6`, inferred from the first-parent merges). Since `649b2448`, `pnpm release` tags a CalVer release, and `601de180` releases `2026.12.1`
- Era 16: `448339b8` releases `2026.12.2`
- Era 17: `f63ee10c` releases `2026.12.3`, and `.github/workflows/release.yml` checks release tags against `durable` (`44e12914`)

### Find the commits of one conversation

Use these commands in a clone of uao:

- Work commits: `git log --grep='^Ultimate-Conversation: <n>$'`
- Landing merges: `git log --grep='from #<n> into main'`. Before 2026-10-14, search for `from W<n>`
- Merges into its Git branch: `git log --grep='ultimate/[0-9a-f]*-<n>'`
- Conversation of a commit: `git log -1 --format='%(trailers:key=Ultimate-Conversation)' <sha>`

Change unit 59981 has both landing shapes. Landing merge `a03d554` put its first commit on `main`, on 2026-10-15. Then `1283047` merged `main` into the unit's Git branch. Next, `550c478` landed by fast-forward (inferred).

## How the rules and the team changed

Up to era 5, most rule changes went to `AGENTS.md`. After era 5, most went to the agent definitions. `git log --no-merges --format=%ad --date=short f63ee10c -- <path>` gives these counts:

| Path                              |   1 |   2 |   3 |   4 |   5 |   6 |   7 |   8 |   9 |  10 |  11 |  12 |  13 |  14 |  15 |  16 |  17 |
| --------------------------------- | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| `AGENTS.md`                       |  21 |  12 |  21 |  29 |  23 |   4 |   7 |   9 |  13 |   5 |   6 |   8 |  13 |   0 |   6 |   0 |   1 |
| `agents/` and `.ultimate/agents/` |   3 |   0 |   7 |   9 |  22 |  12 |  21 |  38 |  32 |  14 |  15 |  26 |  33 |   2 |  35 |  10 |   0 |

Behavior rules live in prompts ([Principle 11](principles.md), `6b8477d`). These are the main changes:

- Era 1: `a300225` adds the scout, researcher, reviewer, and worker on the parent's model. `7a62d92` gives the coordinator the final verdict
- Era 3: `1772c50` adds the review quality rules and a review team with pinned models
- Era 4: `ef88374` adds the lander definition. `a8fbf6e` removes the mandatory review team. `8be9fec` holds small UI polish until user approval
- Era 5: `c685a27` adds @ultimate. `a410963` adds the coordinator. `e7a77ac` moves details to `docs/`, cutting `AGENTS.md` from 234 lines to 101. `30af13a` and `9d455ec` add @cloudflare and @sync
- Era 6: `9d764b6` names reviewers by their checks. `44bc478` removes @cloudflare
- Era 7: `63da866` restores the scout, adds the designer, and pins the worker to GPT-6.1 Sol
- Era 8: `556eb4c` keeps previews with the coordinator. `2f68182` lets @ultimate restart after core landings without asking. `8883ef7` sets Claude Code Opus 5.5 in the project coordinator definition. `8ff34aa` makes `branch` apply that model. `ce2d46ab` temporarily sets OpenRouter models, and `50930ec` restores the Claude Code and Codex models. `bc3a786` moves procedures into skills and removes the coordinator's check before submission. `1c8a97e` tells agents to reuse passed tests on an unchanged tree
- Also in era 8: `a7495cb` tells coordinators to continue unless a child, the lander, or a reply will wake them. `001a193d` lets @ultimate approve work during a hands-off goal ([D037](decisions/D037-goals-delegate-approvals.md)). `d3178ff` removes `workspace` from the project lander overlay
- Era 9: `465cf344` makes project and personal additions the preferred contribution path. `3b711c55` requires decision sources and conclusion of terminal branches. `be1608a7` moves the dream process into instructions. `cfd0e93b` removes the lander definitions and assigns failure repair to the submitter
- Also in era 9: `741ec0da` replaces shipped model pins with families. `d6f3657a` commits project family assignments. `e34af09d` makes branches ask after @ultimate weighs in. `08d193b3` derives projects and agent models instead of storing them in memory. `b2f7043f` gives Sketch a model-only definition, and `17157665` adds standing agent marks. `e6909945` removes Sketch and its definition. `6b0fb859` lets a parent make a subagent without a definition file. `fb03c2c7` trims prompt and tool text that repeats itself
- Era 10: `924a0b0c` requires a comment that names the origin of workaround code. `c387c88b` puts each extension's tests in its own folder. `47c08a50` changes the layer table for the production web bundle. `729f493c` splits the extension guide into topic files. `995c52d4` tells @ultimate that open questions wait in the user's Inbox
- Era 11: `b4f0474f` replaces the origin comment of `924a0b0c` with a reason in the commit message and a regression test, and adds the rule table ([D045](decisions/D045-code-explains-itself.md)). `85b68619` and `3f1ca441` give definitions a skills list. `cd77dc1e` tells @ultimate to remember only what a branch would get wrong without it. `af4f768e`, `07399ebb`, and `739cfda7` keep the facts of outside pull requests and drop their new rules, because prompts carry facts, not rules for failures that did not occur
- Era 12: `3aed7ab8` lets any conversation except a subagent message the user, and `52054fd9` sends a branch's question pointer to the standing agent that started the branch ([D044](decisions/D044-branches-ask-the-user.md)). `a7719a89` tells a coordinator to ask the user directly when the user talks to it. `161901f2` adds a Jev judge that decides whether a branch's final answer wakes its starter ([D041](decisions/D041-state-based-waking.md)). `2fcc3bfe` adds an adversarial reviewer for this repository, which checks blocking review findings against the code. `f145e979` puts it on a project family. `1401d351` replaces the Voice standing agent with a voice fork of @ultimate ([D019](decisions/D019-standing-agents.md))
- Era 13: `e8cf5ec3` makes agent messages one-way, and `25a4bec6` gives each subagent run one report. `b47f302e` removes the report judge and makes work status decide whether a branch report wakes its starter ([D041](decisions/D041-state-based-waking.md)). `5e0f1cce` sends an open plan as a note before each run. `585db442` gives each viewer separate navigation.
- Era 14: `773cdf7a` adds `showme` to `defaultOff` ([D031](decisions/D031-resource-built-ins-off.md)). `cad9aa80` reloads standing-agent definitions at the next input, and `5f7fc291` keeps the last valid instructions when a definition fails to parse.
- Era 15: `f8da56a5` removes the review team and makes review optional in the coordinator. `ba72adfa` and `0116377c` briefly hand review to Antigravity; `0c6c0488` removes Antigravity, and `1209cdc2` puts the one reviewer on the review family. `89780b1b` makes @ultimate the tally, and `2f391dcc` starts each branch from a handoff. `aac991c2` gives agents one `message` tool in place of `tell` and `note`. `5c1d4689` lets @ultimate edit its own prompt. The first self-improvement pass adds `8fe7736e`, which requires a phone-width check for each UI change and sends unexplained landing failures to @ultimate. `f22e6c27` sends each visible finding of a coordinator to the ShowMe tester.
- Era 16: `9db6a888` adds user-words-as-spec and early-shape rules to `.ultimate/agents/coordinator.md` and `.ultimate/agents/ultimate.md`. `3912c416` lists the outside PR assessment skill in `.ultimate/agents/coordinator.md`. `363747f9` adds one-approval, verify-every-promised-action, and check-prompt-edits-before-push rules to the coordinator and ultimate prompts. `a49ff984` updates coordinator, @ultimate, and tester prompts so unreached findings stay open, spikes show a shape early, and each result is reported once. `061940f5` makes the `design` family and Get ready default to Claude Code Opus 5.6. `5b7601bf` limits self-improve scout tasks to repository evidence in `skills/self-improve/SKILL.md`; its 2026-12-15 date places it in era 15. `de0bb569` changes the subagent config-path refusal to state the rule rather than a closed list (`extensions/subagents/config-paths.ts`). `7076ef7b` updates `agents/ultimate.md` so @ultimate reads threads through their start note without pre-fork history.
- Era 17: `4e2ff7c6` updates `AGENTS.md` and `.ultimate/skills/ultimate-release/SKILL.md` so `cli/` publishes with `--tag app` for the 1.x app while `latest` stays on 2.x.

[Subagents](../subagents.md) describes the team at the snapshot. Families select agent and feature models ([D043](decisions/D043-model-families.md)). New conversations can keep a configured default without a login ([D038](decisions/D038-models-follow-logins.md)). [D036](decisions/D036-previews-on-instance-model.md) records the preview override.
