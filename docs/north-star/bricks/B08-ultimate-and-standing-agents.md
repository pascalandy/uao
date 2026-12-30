# B08 @ultimate and standing agents

Status: shipped, at the snapshot (`agents/ultimate.md`, `extensions/lineage/README.md`). Source: upstream.

The user talks to one standing agent, @ultimate. Its ongoing conversation manages the project memory, which stays on conversation 1 (`04d60384`). It carries branch outcomes (`extensions/lineage/README.md`). The old separate roots, tally, and abstracts are gone (`extensions/lineage/README.md`, `89780b1b`). @ultimate starts and steers branches (`agents/ultimate.md`). It reads threads through the call in their start note, leaving out history from before the fork (`7076ef7b`, `agents/ultimate.md`). The Inbox sends @ultimate its full open to-do list once per context, then only changes (`0517dc50`, `extensions/inbox/README.md`). The `farewell` extension shows a one-time farewell card above @ultimate's composer for the move to Pi Roam (`30849d25`, `extensions/farewell/README.md`). The compaction nudge is a prompt bar above its composer. It has buttons for self-improvement or compact now, and it watches only `@ultimate` (`86eb99b5`, `6ff4a3d9`). Self-improve scout tasks use repository evidence only (`5b7601bf`).

@ultimate can also pursue a user-granted hands-off goal ([B12](B12-human-in-the-loop.md), `agents/ultimate.md`).

Onboarding keeps only Get ready. The old walkthrough, Start here, setup cards, splash, and three onboarding skills are dropped (`7ae0be64`, `extensions/onboarding/README.md`).

The Voice standing agent is gone ([D019](../decisions/D019-standing-agents.md), `1401d351`). Side chat is dropped; threads provide exact conversation forks instead (`f9e335ee`, `extensions/threads/README.md`). The lander remains code with a log conversation ([D042](../decisions/D042-model-free-landing.md)).

@ultimate derives other local projects and their standing agents from project manifests (`08d193b3`, `extensions/messages/remote.ts`). A subagent prompt derives agent models from current definitions (`08d193b3`, `extensions/subagents/server.ts`). Instructions prohibit storing those derived facts in project memory (`agents/ultimate.md`).

A failed run of a standing agent, @ultimate included, shows as a card in its own transcript (`39bf0a76`). @ultimate can propose a hands-off goal as a card that the user starts with one press (`1b9c842a`).

The compaction prompt bar's first button sends `Run a self-improvement pass, then compact.` as normal user input. @ultimate starts a `Self-improvement` branch that follows `skills/self-improve/SKILL.md` before it compacts (`e50097d6`, `86eb99b5`, `6ff4a3d9`, `extensions/automations/README.md`, `agents/ultimate.md`).

Keep warm remains available and is on by default. It can renew @ultimate's prompt cache during a long break, and the user can turn it off in Settings (`extensions/keep-warm/README.md`).

## Where it lives

- `agents/ultimate.md`: the definition of @ultimate
- `extensions/subagents/`: standing conversations
- `extensions/onboarding/`: the Get ready dialog
- `extensions/automations/`: the compaction nudge
- `extensions/keep-warm/`: prompt-cache pings
- `skills/self-improve/SKILL.md`: the self-improvement pass
- `extensions/threads/`: conversation forks
- `extensions/farewell/`: one-time Pi Roam farewell card
- `extensions/agent/`: the Agent surface

## Decisions

- [D017](../decisions/D017-questions-get-proposals.md) Explore questions, act on instructions
- [D037](../decisions/D037-goals-delegate-approvals.md) Let a user-granted goal delegate approvals
- [D019](../decisions/D019-standing-agents.md) Keep standing agents
- [D044](../decisions/D044-branches-ask-the-user.md) Let branches ask after @ultimate weighs in

## Evidence

- `8a1c100` adds standing agents
- `0319295` prepares projects through @ultimate
- `4d3605e` routes messages for the user through @ultimate
- `eeae136` replaces the Board surface with the @ultimate button
- `001a193d` adds the goal role to @ultimate
- `400f5758` lets standing agents message the user
- `89780b1b` removes separate roots, tally, and abstracts
- `04d60384` keeps the project memory on conversation 1 instead of moving it onto @ultimate
- `7ae0be64` removes the onboarding walkthrough, setup cards, splash, and onboarding skills
- `f9e335ee` replaces Side chat with threads
- `5576435f` adds the compaction nudge automation
- `e50097d6` offers self-improvement before compaction
