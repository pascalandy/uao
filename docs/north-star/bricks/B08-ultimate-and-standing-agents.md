# B08 @ultimate and standing agents

Status: shipped, at the snapshot (`agents/ultimate.md`, `extensions/lineage/README.md`). Source: upstream.

The user talks to one standing agent, @ultimate. Its ongoing conversation keeps project memory and carries branch outcomes. The old separate roots, tally, and abstracts are gone (`extensions/lineage/README.md`, `89780b1b`). @ultimate starts and steers branches (`agents/ultimate.md`).

@ultimate can also pursue a user-granted hands-off goal ([B12](B12-human-in-the-loop.md), `agents/ultimate.md`).

Onboarding keeps only Get ready. The old walkthrough, Start here, setup cards, splash, and three onboarding skills are dropped (`7ae0be64`, `extensions/onboarding/README.md`).

The Voice standing agent is gone ([D019](../decisions/D019-standing-agents.md), `1401d351`). Side chat is dropped; threads provide exact conversation forks instead (`f9e335ee`, `extensions/threads/README.md`). The lander remains code with a log conversation ([D042](../decisions/D042-model-free-landing.md)).

@ultimate derives other local projects and their standing agents from project manifests (`08d193b3`, `extensions/messages/remote.ts`). A subagent prompt derives agent models from current definitions (`08d193b3`, `extensions/subagents/server.ts`). Instructions prohibit storing those derived facts in project memory (`agents/ultimate.md`).

A failed run of a standing agent, @ultimate included, shows as a card in its own transcript (`39bf0a76`). @ultimate can propose a hands-off goal as a card that the user starts with one press (`1b9c842a`).

The built-in `compaction-nudge` automation nudges each conversation that can compact when it crosses 40% context by default. It re-arms after context drops below the threshold by 10 points (`5576435f`, `extensions/automations/README.md`).

When @ultimate receives the compaction nudge, it offers a self-improvement pass before it compacts. On approval, it starts a `Self-improvement` branch that uses the `self-improve` skill (`e50097d6`, `agents/ultimate.md`, `skills/self-improve/SKILL.md`).

Keep warm remains available and is on by default. It can renew @ultimate's prompt cache during a long break, and the user can turn it off in Settings (`extensions/keep-warm/README.md`).

## Where it lives

- `agents/ultimate.md`: the definition of @ultimate
- `extensions/subagents/`: standing conversations
- `extensions/onboarding/`: the Get ready dialog
- `extensions/automations/`: the compaction nudge
- `extensions/keep-warm/`: prompt-cache pings
- `skills/self-improve/SKILL.md`: the self-improvement pass
- `extensions/threads/`: conversation forks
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
- `89780b1b` removes separate roots, tally, and abstracts and moves memory to @ultimate
- `7ae0be64` removes the onboarding walkthrough, setup cards, splash, and onboarding skills
- `f9e335ee` replaces Side chat with threads
- `5576435f` adds the compaction nudge automation
- `e50097d6` offers self-improvement before compaction
