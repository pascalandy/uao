# Changelog review

Source: upstream. This review uses the public [changelog](https://danielgriesser.com/ultimate/changelog/) and its [JSON feed](https://danielgriesser.com/ultimate/changelog/feed.json). The review uses the feed as it was fetched at 07:10 UTC on 2026-12-30.

At that fetch, the feed had 69 entries and listed 498 commits. Every listed commit was an ancestor of the [snapshot](upstream.md#snapshot). No entry described code after the snapshot. The `video` extension returned as its own extension (`d8a65657`).

Several entries describe code that changed after publication. The release entry of 2026.12.0 lists the removals ([Era 15](history.md#era-15-distilled)):

- Side chat, Voice mode, and the page agent are gone. Threads replace side chats (`26c61f12`, `f9e335ee`)
- The Antigravity chat, its ACP tasks, and its tools are gone (`0c6c0488`)
- The old Gemini `video_ask` tool, the reel, and the screen recorder are gone (`68e6a206`). The `video` extension later returned with `watch_video` (`d8a65657`, `extensions/video/README.md`)
- Presence, separate viewers, and the sender details are gone (`3ddf9b8c`, `8baa7d25`)
- Dreams, chapters, and the tally view of project memory are gone (`e0ff0b7f`, `89780b1b`)
- ShowMe went with the cut and came back as its own extension (`68e6a206`, `181cbdd7`)

The Solid entry says outside React extensions still work on a compat layer. `256f9cee` removed that layer ([D046](decisions/D046-solid-interface.md)).

## Entries in the snapshot

The linked brick describes the capability. A row marked "this sync" lists commits that reached uao with the merge of `f63ee10c`. A row marked "earlier" lists commits that reached uao with an earlier merge. A row marked "both" lists commits of the two kinds.

| Published  | Change                                                            | Commits                                                                            | Brick                                             | Sync      |
| ---------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------- | --------- |
| 2026-12-28 | Ultimate 2026.12.3, and on to Pi Roam                             | `f63ee10c`, note 12                                                                | Several                                           | this sync |
| 2026-12-26 | Fixes, week of 21 Dec, 37 commits                                 | `316cc3e2` to `e47114fd`, note 10                                                  | Several                                           | both      |
| 2026-12-25 | Ultimate as plugins for Pi Roam                                   | `c7b111c3`                                                                         | [B16](bricks/B16-remote-backup-update.md)         | this sync |
| 2026-12-22 | Coming from before 2026.12.0? Go through 2026.12.2 first          | `f608df1f`                                                                         | [B01](bricks/B01-durable-conversations.md)        | earlier   |
| 2026-12-22 | Quote a message into any chat                                     | `64f8f910`, `7c5b7715`                                                             | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-12-21 | See what an agent is thinking while it works                      | `9e91d5c6`, `ac52c4bd`                                                             | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-12-20 | Fixes, week of 14 Dec, 32 commits                                 | `a2290a5c` to `97cf6b3f`, note 9                                                   | Several                                           | earlier   |
| 2026-12-20 | Ultimate 2026.12.2, show the agent what happened                  | `448339b8`, note 11                                                                | Several                                           | earlier   |
| 2026-12-19 | Attach a video and ask about it                                   | `d8a65657`, `d03ba8d2`                                                             | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-12-18 | Buttons instead of instructions                                   | `86eb99b5`, `9aa47f0a`, `21fbdfa1`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-12-15 | Release 2026.12.1, a polish release                               | `601de180`                                                                         | [B16](bricks/B16-remote-backup-update.md)         | earlier   |
| 2026-12-14 | ShowMe proves a reviewer's finding on video                       | `930a2c10`, `32bbf40c`, `03292484`, `eef5c342`                                     | [B10](bricks/B10-isolates-previews-lander.md)     | earlier   |
| 2026-12-13 | Fixes of the week of 7 December, 22 commits                       | `962de1b5` to `fefd92c3`, note 7                                                   | Several                                           | earlier   |
| 2026-12-12 | Keep warm comes back, smaller                                     | `0dc0655c`, `cb988656`                                                             | [B13](bricks/B13-background-work.md)              | earlier   |
| 2026-12-12 | Start Ultimate with `npx ultimate`                                | `300ebed5`, `f4fd6f14`, `c39208af`                                                 | [B16](bricks/B16-remote-backup-update.md)         | earlier   |
| 2026-12-12 | Release 2026.12.0, the first release                              | `067bd95f`, note 8                                                                 | Several                                           | earlier   |
| 2026-12-09 | Antigravity removed; Gemini through Google AI Ultra               | `0c6c0488`, `46f3577d`, `3e78724e`                                                 | [B04](bricks/B04-models-and-providers.md)         | earlier   |
| 2026-12-09 | A full-screen image viewer with zoom                              | `ff5636c0`, `57050a73`, `00a9c236`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-12-06 | Fixes of the week of 30 November, 56 commits                      | `4e7bfee3` to `ee203314`, note 6                                                   | Several                                           | earlier   |
| 2026-12-05 | Antigravity can use Ultimate's tools                              | `c464a645`, `8d363292`, `6fa23ca8`                                                 | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-12-03 | Show me: a narrated walkthrough beside a branch's question        | `773cdf7a`, `1094e5bd`, `8c560194`                                                 | [B10](bricks/B10-isolates-previews-lander.md)     | earlier   |
| 2026-12-02 | Agents know who wrote each message                                | `7d5affb3`, `f99d75da`                                                             | [B11](bricks/B11-notes-and-messages.md)           | earlier   |
| 2026-12-01 | Antigravity, now as a chat you drive or a task an agent hands off | `fe1c9caa`, `cada8bb7`                                                             | Several                                           | earlier   |
| 2026-12-01 | Agents now talk one way, and every helper reports back once       | `f06d546a`, `ba330a63`, `46dcebc4`, `25a4bec6`, `e8cf5ec3`                         | [B11](bricks/B11-notes-and-messages.md)           | earlier   |
| 2026-11-29 | Two people, one Ultimate, separate screens                        | `585db442`, `684daa0b`, `c7f1d83d`, `106750b1`                                     | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-29 | Fixes of the week of 23 November, 61 commits                      | `dbaaeb25` to `c0122b8a`, note 5                                                   | Several                                           | earlier   |
| 2026-11-28 | Wire is gone                                                      | `f54d8397`                                                                         | [B14](bricks/B14-everything-on-record.md)         | earlier   |
| 2026-11-28 | Voice mode becomes Side chat, for any agent or branch             | `4ac2d928`, `d9d02fd3`, `2a245564`, `d9d5f61b`                                     | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-25 | Follow along as an answer is read aloud                           | `d59c025a`, `5d17f503`, `afe81ec4`, `fda727c1`, `486fb82a`                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-25 | Small things you'll notice                                        | `b3cc6e3d`, `1de518df`, `afdfb874`, `5739c8ad`, `c06da87d`                         | Several                                           | earlier   |
| 2026-11-25 | A lighter start screen you can type into                          | `879689c6`, `65011078`                                                             | [B08](bricks/B08-ultimate-and-standing-agents.md) | earlier   |
| 2026-11-25 | Ask questions about a video                                       | `604927c2`, `c3082104`, `e8abe7f1`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-23 | Voice mode, a fork of @ultimate that hands over                   | `1401d351`, `a6d74768`, `1e6c09e5`, `553717c9`, `59f993ce`, `fda727c1`, `33fbac6c` | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-22 | Fixes of the week of 16 November, 55 commits                      | `fa11fd0c` to `95b45985`, note 3                                                   | Several                                           | earlier   |
| 2026-11-22 | Recovery from outages and crashes                                 | `0d0516d0`, `e600a47f`, `8ca81954`, `39bf0a76`                                     | [B09](bricks/B09-coordinators-and-subagents.md)   | earlier   |
| 2026-11-21 | The interface is all Solid                                        | `f8ba9711`, `250bec71`, `b8657b86`                                                 | [B03](bricks/B03-reloadable-extensions.md)        | earlier   |
| 2026-11-21 | Most of the interface runs on Solid                               | `0dea5af2`, `79a9e74e`, `3fb3c21b`, `ac117cb8`                                     | [B03](bricks/B03-reloadable-extensions.md)        | earlier   |
| 2026-11-20 | Antigravity models                                                | `76280bf9`, `7f30c318`                                                             | [B04](bricks/B04-models-and-providers.md)         | earlier   |
| 2026-11-20 | The interface moves to Solid                                      | `f06ad003`, `32b33f12`, `0f7f8d3e`                                                 | [B03](bricks/B03-reloadable-extensions.md)        | earlier   |
| 2026-11-19 | Agents operate controls by name                                   | `0fd21054`, `fa9a3b6e`, `134703fb`                                                 | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-11-18 | A reel of a branch's screenshots                                  | `3abdf324`, `03a7d39d`, `6dfa3e8f`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-18 | Talk a question through                                           | `ad3bf0c5`, `99bf4c81`, `561f42d2`, `da797175`                                     | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-17 | Spoken answers with Read aloud                                    | `e78fefa8`, `56c3d7a2`, `2dd6eac1`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-16 | A skills list for each agent                                      | `85b68619`                                                                         | [B06](bricks/B06-project-specialization.md)       | earlier   |
| 2026-11-16 | What each conversation waits on                                   | `900c96cc`, `fe4abaeb`, `20941e80`, `c351b2b1`                                     | [B11](bricks/B11-notes-and-messages.md)           | earlier   |
| 2026-11-15 | Fixes of the week of 9 November, 49 commits                       | `8e944092` to `1fb18e43`, note 2                                                   | Several                                           | earlier   |
| 2026-11-14 | The projects rail                                                 | `f5e963f1`, `55da7426`, `0197a6a2`, note 4                                         | [B16](bricks/B16-remote-backup-update.md)         | earlier   |
| 2026-11-12 | Answers to questions by voice                                     | `799df8e1`                                                                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-10 | The Inbox                                                         | `995c52d4`, `364a3c50`, `cfccc89c`                                                 | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-09 | Wire, the raw record of model calls                               | `1dd3e145`, `9b8f1866`, `c16450c9`                                                 | [B14](bricks/B14-everything-on-record.md)         | earlier   |
| 2026-11-08 | Push notifications and the share target                           | `ff44988c`, `b17e228e`                                                             | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-08 | More room on a phone                                              | `1be263cf`                                                                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-07 | Fixes of the week of 2 November, 29 commits                       | `3d922572` to `630b6940`, note 1                                                   | Several                                           | earlier   |
| 2026-11-04 | A sandboxed browser, and no framing by other sites                | `751b5e44`, `eee453d9`, `dbe9bb50`                                                 | [B16](bricks/B16-remote-backup-update.md)         | earlier   |
| 2026-11-04 | A title for a standing agent                                      | `b9fb3b92`                                                                         | [B06](bricks/B06-project-specialization.md)       | earlier   |
| 2026-11-04 | The production web bundle                                         | `47c08a50`, `e6c3be3c`, `5075c112`, `c5e469ab`                                     | [B02](bricks/B02-self-change-while-running.md)    | earlier   |
| 2026-11-03 | Attach any file                                                   | `80016496`                                                                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-03 | Prompt-cache rebuilds and their cause                             | `c30582af`, `64105303`                                                             | [B14](bricks/B14-everything-on-record.md)         | earlier   |
| 2026-11-02 | Large images, attached from anywhere on the page                  | `6bae2586`, `80aea86f`, `525678f3`, `88487f17`                                     | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-02 | Pi 1.5                                                            | `6864f1a9`, `0bb05358`                                                             | [B01](bricks/B01-durable-conversations.md)        | earlier   |
| 2026-11-01 | Fewer host pauses when child processes start                      | `4b314408`, `f9d5a689`, `afffdf68`, `5c610524`                                     | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-11-01 | Fewer redraws of the conversation list                            | `830a36c1`                                                                         | [B14](bricks/B14-everything-on-record.md)         | earlier   |
| 2026-11-01 | The summary history of a branch                                   | `870a0217`, `118814f9`                                                             | [B07](bricks/B07-conversation-tree.md)            | earlier   |
| 2026-11-01 | Sketch is removed                                                 | `e6909945`                                                                         | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-11-01 | A narrator for notifications                                      | `451ac392`                                                                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-11-01 | MCP servers                                                       | `5eae312d`, `16a71d81`, `90fa141d`                                                 | [B05](bricks/B05-agent-tools.md)                  | earlier   |
| 2026-10-31 | Image drops on the composer                                       | `3fa3753c`                                                                         | [B12](bricks/B12-human-in-the-loop.md)            | earlier   |
| 2026-10-28 | A separate view for project memory                                | `21669aa1`                                                                         | [B07](bricks/B07-conversation-tree.md)            | earlier   |
| 2026-10-26 | Dreams after a long pause                                         | `6c37a236`                                                                         | [B15](bricks/B15-dreams-and-chapters.md)          | earlier   |

Notes:

1. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-11-02/) lists 29 commits. Most of them come from the outside pull requests in [history.md](history.md#outside-contributions-in-the-november-9-sync)
2. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-11-09/) lists 49 commits. 30 of them reached uao in the November 18 sync, and the other 19 reached uao earlier
3. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-11-16/) lists 55 commits. It reached uao in the November 25 sync and earlier. All 55 commits are earlier than this sync. At the review of 2026-11-18, the entry listed 16 commits and carried the date 2026-11-17.
4. The entry also lists `45cdaf28` and `5015bf60`
5. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-11-23/) lists 61 commits. All 61 reached uao earlier. Twenty-two reached uao in the November 25 sync. Thirty-nine reached uao in the December 2 sync.
6. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-11-30/) lists 56 commits. All 56 reached uao earlier. Twenty-eight reached uao in the December 9 sync.
7. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-12-07/) lists 22 commits. Six reached uao in the December 9 sync, and 16 reached uao in the December 16 sync. At the review of 2026-12-09, the entry listed 6 commits and carried the date 2026-12-07.
8. The [release entry](https://danielgriesser.com/ultimate/changelog/release-2026-12-0/) lists only `067bd95f`. Its text describes the v2 cut of [Era 15](history.md#era-15-distilled)
9. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-12-14/) lists 32 commits. All 32 reached uao in the December 23 sync.
10. The [fixes entry](https://danielgriesser.com/ultimate/changelog/fixes-2026-12-21/) lists 37 commits. Ten reached uao in the December 23 sync, and 27 reached uao in this sync. At the review of 2026-12-23, the entry listed 7 commits and carried the date 2026-12-22.
11. The [release entry](https://danielgriesser.com/ultimate/changelog/release-2026-12-2/) lists `448339b8`. It reached uao in the December 23 sync.
12. The [release entry](https://danielgriesser.com/ultimate/changelog/release-2026-12-3/) lists `f63ee10c`. It reached uao in this sync.

Three entries are new since the 2026-12-23 fetch: the 2026-12-22 upgrade note (`f608df1f`, already in the December 23 sync), the 2026-12-25 Pi Roam announcement (`c7b111c3`), and release 2026.12.3 (`f63ee10c`). The fixes entry for the week of 21 December grew from 7 to 37 commits, so it is marked both: 10 commits reached uao in the December 23 sync and 27 reached uao in this sync. The published feed selects changes and is not a complete record of upstream commits. The performance figures are upstream measurements. This review does not repeat them.

## Reproduce the comparison

These commands compare the live feed with the snapshot through the `upstream` remote. The script prints each listed commit that is not an ancestor of the snapshot. No output means that every listed commit is in the snapshot:

```bash
	curl -s https://danielgriesser.com/ultimate/changelog/feed.json |
	jq -r '.entries[].commits[].sha' |
	while read -r sha; do git merge-base --is-ancestor "$sha" f63ee10c || echo "$sha"; done
```

At the fetch of 07:10 UTC, the script printed nothing for the 498 listed commits, and `upstream/main` was the snapshot.
