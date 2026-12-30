# B12 Human in the loop

Status: shipped, at the snapshot ([Messages](../../../extensions/messages/README.md), [Inbox](../../../extensions/inbox/README.md)). Source: upstream.

Prompt bars appear above a composer (`86eb99b5`, `9aa47f0a`). The `farewell` extension shows a one-time farewell card above `@ultimate`'s composer announcing the move to Pi Roam, dismissed machine-wide in `~/.ultimate/farewell.json` (`30849d25`, `extensions/farewell/README.md`). A `#open-` place link opens a place (`21fbdfa1`, `extensions/open/README.md`). A user can quote a message into any chat and name projects as chips (`64f8f910`, `7c5b7715`), with machine names containing spaces quoted and code spans binary-searched (`dd6678ea`, `018e4e8d`). Quick conversation references are available (`fdb088d2`). Live thinking summaries appear in compact transcript work folds (`9e91d5c6`, `ac52c4bd`). The Inbox folds recently answered, completed, and dismissed items (`8efc8faa`) and starts threads from to-dos (`18995fb6`). The threads panel X hides instead of concluding (`c63e1e09`). The `speech` extension owns the voice registry and chosen voice. `openai-voice` and `gemini-voice` provide voices for Read aloud and the narrator (`3768e5b6`). Video uploads can be chunked up to 256 MB (`d03ba8d2`), and the returning `video` extension provides `watch_video` (`d8a65657`, `extensions/video/README.md`).

The user stays in control without watching each conversation ([Messages](../../../extensions/messages/README.md)). Questions stay open until the user answers or dismisses them, or @ultimate settles them from the user's words ([Messages](../../../extensions/messages/README.md)). Each non-standing conversation keeps one open question. Its next `ask` closes the earlier question in the same commit ([Messages](../../../extensions/messages/README.md)). A dismissed question sends a note to its asker ([Messages](../../../extensions/messages/README.md)). The user can review a branch diff and send line comments, pause the host, stop one bash call, or start a thread ([Diff](../../../extensions/diff/README.md), [Pause](../../../extensions/pause/README.md), [Coding tools](../../../extensions/coding-tools/README.md), [Threads](../../../extensions/threads/README.md)).

The Inbox lists open questions and other items that wait on the user, oldest first ([Inbox](../../../extensions/inbox/README.md)). It shows the answer card for the selected question ([Inbox](../../../extensions/inbox/README.md)). A row under @ultimate's sidebar row counts the items ([Inbox](../../../extensions/inbox/README.md)). Open questions rank above work in progress ([Messages](../../../extensions/messages/README.md)). Other extensions can add items through the `inbox.items` point ([Inbox](../../../extensions/inbox/README.md)). An answer card keeps its picks when the user leaves and returns ([Messages](../../../extensions/messages/README.md)).

Messages carry structured questions and their answer cards. A card can offer choices, multiple choices, confirmation, text, or a scale ([Messages](../../../extensions/messages/README.md), `4095e3b3`). Questions stay on their message. The Inbox indexes open questions without copying them ([Inbox](../../../extensions/inbox/README.md)).

ShowMe records and replays a narrated walkthrough for a reply-expected question on a preview-owning branch ([ShowMe](../../../extensions/showme/README.md)). Its tester can check a reviewer's finding against a recorded browser clip ([ShowMe](../../../extensions/showme/README.md), `930a2c10`). The optional project extension [diff-scan](../../../.ultimate/extensions/diff-scan/server.ts) adds a reviewer overlay (`ddc8739a`).

The `shortcuts` extension lets the user change, disable, or reset command keys for every project on the machine ([Shortcuts](../../../extensions/shortcuts/README.md)).

The user can start one hands-off goal and let @ultimate make goal decisions and give preview approvals ([D037](../decisions/D037-goals-delegate-approvals.md)). @ultimate records its criteria and decisions in a goal report ([Goal](../../../extensions/goal/README.md)). The user can end the goal early ([Goal](../../../extensions/goal/README.md)).

**Play by itself** releases a rate-limit pause after a delay, 30 minutes by default. The `autoPlay` action changes or turns it off. Since `2699ef7d`, agents can call it too ([Pause](../../../extensions/pause/README.md)). A pause that the user starts always waits for Play ([Pause](../../../extensions/pause/README.md)).

Voice input inserts a recording's transcript into the unsent draft ([Dictation](../../../extensions/dictation/README.md)). Dictation lives in the prompt box ([Dictation](../../../extensions/dictation/README.md)).

A thread is an exact fork with full history. It keeps its source's agent and does not interrupt the source ([Threads](../../../extensions/threads/README.md), `f9e335ee`). A thread can settle questions, keep to-dos, and start branches for itself ([Threads](../../../extensions/threads/README.md)). When a thread closes, its branches report to its source ([Threads](../../../extensions/threads/README.md)).

The Settings page holds each extension's configuration in a collapsible section (`extensions/settings/README.md`, `6baf783f`).

Read aloud puts a speaker button on agent messages. It plays the answer and marks the part being spoken ([Read aloud](../../../extensions/read-aloud/README.md)). It uses OpenAI or Gemini speech when configured, or browser speech without a provider key ([Read aloud](../../../extensions/read-aloud/README.md)). The sounds extension can narrate questions, failures, landings, and new branches ([Sounds](../../../extensions/sounds/README.md)).

The user can install the web app on a device's home screen (`web/public/manifest.webmanifest`). Draft images survive a page reload (`web/src/app/drafts.ts`). Compact transcript folds tool calls, thinking, and background updates into an expandable run in every conversation ([Compact transcript](../../../extensions/compact-transcript/README.md)).

The composer attaches files. Images go inline. Other files upload to the host, reserving the `.partial` staging name so finished files named `.partial` store as `file`, and the prompt names their path (`6326ba49`, `extensions/attachments/server.ts`, [Attachments](../../../extensions/attachments/README.md)). The browser resizes images that are too large ([Attachments](../../../extensions/attachments/README.md)). Question cards leave keys to focused place buttons and option previews (`153ac9aa`, `1525a16d`), and the image viewer steps one image at a time through a card's forwarded images and message images grouped on the Inbox reading pane (`67b0f77e`, `37eb625b`, `aee436b7`). In Diff, changed images appear before and after. A click opens the image viewer ([Diff](../../../extensions/diff/README.md), `ff5c7052`).

The optional `push` extension sends Web Push notifications for questions, landings, and @ultimate's failed runs. It can offer Reply and Approve actions ([Push](../../../extensions/push/README.md)). On a phone, rows go edge to edge, and the composer is a sheet on the status line (`1be263cf`, `web/src/index.css`).

The separate `questions` extension is dropped. Messages now owns its question cards (`4095e3b3`, [Messages](../../../extensions/messages/README.md)). The separate `todos` and `notices` extensions are dropped. The Inbox now owns to-dos and notices (`77bbc673`, [Inbox](../../../extensions/inbox/README.md)).

The `screen-recorder`, old Gemini `video`, and `reel` extensions were dropped (`68e6a206`). The `video` extension returned with `watch_video` (`d8a65657`), and chunked video uploads now support files up to 256 MB (`d03ba8d2`). The viewers, presence, and share extensions are dropped. Shared instances no longer provide per-login navigation, Presence, or the Android Web Share target (`3ddf9b8c`). The page-agent extension is dropped (`26c61f12`). The Sender extension is dropped (`8baa7d25`), and the Review extension goes too (`dd38a6d3`). Diff keeps image viewing and line comments ([Diff](../../../extensions/diff/README.md), `22f8c816`). ACP and Antigravity conversations are dropped (`0c6c0488`). Side chat is dropped and Threads replaces it (`f9e335ee`).

## Where it lives

- [Messages](../../../extensions/messages/README.md): messages, questions, and answer cards
- [Goal](../../../extensions/goal/README.md): hands-off goals and reports
- [Inbox](../../../extensions/inbox/README.md): items that wait on the user
- [Diff](../../../extensions/diff/README.md): diff viewer and line comments
- [Pause](../../../extensions/pause/README.md): host-wide pause
- [Threads](../../../extensions/threads/README.md): conversation forks
- [Sounds](../../../extensions/sounds/README.md): sound cues
- [Dictation](../../../extensions/dictation/README.md): dictated drafts
- [Coding tools](../../../extensions/coding-tools/README.md): bash calls
- [Shortcuts](../../../extensions/shortcuts/README.md): command shortcuts
- [Read aloud](../../../extensions/read-aloud/README.md): spoken answers
- [Attachments](../../../extensions/attachments/README.md): uploaded files
- [Push](../../../extensions/push/README.md): Web Push notifications
- [ShowMe](../../../extensions/showme/README.md): preview walkthroughs and clip checks
- [Open](../../../extensions/open/README.md): links that open a place in Ultimate
- [Speech](../../../extensions/speech/README.md): shared speech providers
- [OpenAI voice](../../../extensions/openai-voice/README.md): OpenAI speech
- [Gemini voice](../../../extensions/gemini-voice/README.md): Gemini speech
- [Video](../../../extensions/video/README.md): video attachments and questions
- [Farewell](../../../extensions/farewell/README.md): one-time Pi Roam migration card
- [Settings](../../../extensions/settings/README.md): extension settings
- [Image viewer](../../../web/src/components/image-viewer.solid.tsx)
- `web/public/manifest.webmanifest`: installable web app
- `.ultimate/extensions/diff-scan`: project reviewer overlay

## Decisions

- [D017](../decisions/D017-questions-get-proposals.md) Explore questions, act on instructions
- [D037](../decisions/D037-goals-delegate-approvals.md) Let a user-granted goal delegate approvals
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `38553fbb` adds the panel of open questions
- `f074882a` adds review
- `3aa830b9` adds pause
- `0328cac9` adds to-dos
- `a8de7069` cancels one bash call
- `34c3633c` adds side chats
- `de87bdee` replaces question extraction with structured fields on the message tool
- `a8445dfb` lets the user send @ultimate to work on an open to-do
- `a63e2fb6` and `787fa1a0` pause the host on a retryable rate limit
- `001a193d` adds hands-off goals
- `65a251fe` commits each goal change with its card's delivery task
- `d3178ff9` adds Play by itself for rate-limit pauses
- `4a6aab51` records automatic Play before the scheduler resumes
- `93dbff16` fixes the answer card's Undo countdown on phones
- `9e3164f5` stops the host from pausing again when the final rate-limit retry ends its run
- `29480df2` tells a held parent which subagent hit the rate limit
- `46d0054d` sends a held answer when the user leaves the page during Undo
- `3fa3753c` accepts image drops in the composer and prevents file drops from navigating away
- `c3d5a2ea` shows a notice when a background compaction fails
- `f46c0050` lets the user inject or discard again a side chat whose ending task faulted
- `995c52d4` adds the Inbox
- `a9d47b01` adds `TodosApi.add` and an optional idempotency key on `todos/add`
- `c497f99f` lets other extensions add Inbox items
- `799df8e1` lets Voice read and answer open questions
- `e78fefa8` adds Read aloud
- `4095e3b3` moves answer cards from Questions into Messages
- `77bbc673` folds to-dos and notices into the Inbox
- `68e6a206` removes screen-recorder, the old Gemini video extension, and Reel
- `d8a65657` restores the video extension with `watch_video`
- `d03ba8d2` adds chunked video uploads up to 256 MB
- `3768e5b6` adds the speech, OpenAI voice, and Gemini voice extensions
- `21fbdfa1` adds the open extension
- `3ddf9b8c` removes viewers, presence, and share
- `8baa7d25` removes Sender and turns Review into a plain diff viewer
- `dd38a6d3` removes the Review extension
- `26c61f12` removes page-agent
- `0c6c0488` removes ACP and Antigravity
- `f9e335ee` replaces Side chat with Threads
- `6baf783f` adds the Settings page
- `ff5c7052` adds before-and-after image viewing to Diff
- `22f8c816` adds line comments to Diff
- `930a2c10` adds the ShowMe tester
- `30849d25` adds the one-time Pi Roam farewell card
