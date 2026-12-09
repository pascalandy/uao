# B04 Models and providers

Status: shipped, at the snapshot. Source: upstream.

The user picks a model and a thinking level for each conversation. The user can change the model in the middle of a run (post, section "It Rebuilds Itself while it Runs"). Ultimate uses Pi's providers and logins, so any Pi provider works. A small summary model writes titles, summaries, and abstracts, so that the main model keeps its tokens for the work (post, section "Just Getting Started").

A confirmed missing login can switch a conversation's model at its next input ([D038](../decisions/D038-models-follow-logins.md)). A subscription login never falls back to a paid key (`fa6830aa`).

Agent definitions, summaries, and previews use model families ([D043](../decisions/D043-model-families.md)). The Agents panel groups agents and features by family (`490f88b2`). Per-model concurrency caps were removed before the snapshot (`a0b75c9e`).

Claude Code discovers the account's model catalog at startup and on status (`983ad978`). A newer Claude Code model gets the limits of its family (`d328809b`). Claude Code's auto-memory is off by default (`0ac012e7`). A person's own family choices for a project apply over the project's team settings (`885ee383`). The branch tool can name a family for the coordinator's model (`0c176481`).

The model that the user selects in Get ready becomes the model of the default family, with thinking high. Thus, @ultimate, new conversations, and branches start on it (`fa9670c8`, `extensions/onboarding/README.md`). Get ready keeps the effective settings of the other families (`7eb49b86`). One default gives both the model and the thinking level (`ba854f0e`, `lib/agents.ts`). A conversation records the family that it started on, and the composer shows that family (`f81d842b`, `extensions/models/README.md`). Claude Code reports its own refusal of a turn as the reason, and stderr no longer decides a retry (`a14a0ccc`).

This repository runs its review family on GPT-6.2 Astra and its fast family on GPT-6.2 Sol. The built-in review and fast families in `lib/families.shared.ts` stay on GPT-6 Astra and GPT-6.1 Sol. The commit gives the reason: a plain Pi install cannot run GPT-6.2 until a Pi release or the pi.dev catalog lists it (`db80d3fa`, `.ultimate/settings.json`). ⌘K **Refresh model catalog** reads `~/.pi/agent/models.json` again and fetches each provider's catalog from pi.dev, with no restart (`9a0d2931`, `extensions/models/README.md`). `modelFamilies` in `~/.ultimate/settings.json` gives the user's default families for each project on the machine. It applies over the built-ins and under the saved and team families (`db80d3fa`, [Discovery and settings](../../../docs/settings.md)).

A 402 response is a billing limit, not a broken login, and old provider failures expire (`446d54c6`). Claude Code turns no longer expand `@` mentions into file contents (`33ba31a1`). The host no longer calls `undici.install()`, so Node's built-in fetch stays in place. The host still sets the undici global dispatcher (`09c45130`, `server/http.ts`). A test now holds the dual-stack connection timeout of `630b6940` (`6cde269a`).

The Antigravity model provider ended when the extension became an agent tool that runs the unmodified CLI ([B05](B05-agent-tools.md), `cada8bb7`). A model call ends after the request timeout of silence (`34e001bd`). The watchdog treats that stall as a temporary failure and continues the run up to four times ([B09](B09-coordinators-and-subagents.md), `0d0516d0`). A refused request (400) never marks its provider as failing (`6b81df67`). An invalid `modelFamilies` layer stays empty and shows a warning in setup (`b17a405f`, `77c60f97`). The composer toolbar has one chip for the model and the thinking level (`0296a5a8`).

When a provider removes a model, the user can switch to an available model from that conversation's family with one click (`e7ffc7c7`, `264fcf0a`, `extensions/models/README.md`).

Keep warm renews idle @ultimate's existing Claude Code cache, without transcript entries (`f9d91e85`). The user controls these billable pings (`extensions/keep-warm/README.md`).

## Where it lives

- `extensions/models/`: model picker and provider login
- `extensions/claude-code/`: the provider for the Claude Code CLI
- `extensions/fast/`: the priority tier
- `extensions/health/`: provider health
- `extensions/classify/`: typed judgments from a TypeSafe model, for other extensions
- `extensions/status-line/`: the model, the context use, and the token rates
- `extensions/models/fallback.ts`: model changes after a confirmed missing login
- `extensions/keep-warm/`: cache pings and their usage
- `lib/families.shared.ts` and `lib/families-settings.ts`: family definitions, precedence, and storage
- `extensions/subagents/overview.solid.tsx`: the Agents panel's family groups

## Decisions

- [D026](../decisions/D026-stable-system-prompt.md) Keep the system prompt stable
- [D038](../decisions/D038-models-follow-logins.md) Keep model changes within confirmed logins
- [D043](../decisions/D043-model-families.md) Run agents and features on model families

## Evidence

- `692ca8f` shares Pi's models and logins
- `ecc5a3d` moves login into the `models` extension
- `787b454` adds the provider for the Claude Code CLI
- `dc59e4a` makes the summary model a setting
- `56c1fe4` adds the priority tier
- `89bccf4c` claims each cache ping before sending and checks pause and cache age again
- `dec99d5e` defines later Claude Code tools inline to preserve the cached prompt prefix
- `cae9a0d6` adds a per-conversation Claude Code environment hook
- `98389c49` uses Pi's TypeSafe provider configuration for classification
- `11809560` names the built-in families `default`, `review`, `fast`, `tiny`, and `design`
- `4497cb74` preserves a configured default when no configured model has a login
- `6ee4ddc5` lists Claude Code before paid Anthropic and checks its login with the project's environment
- `0bb05358` uses Pi's `pi-schema` for tool schemas instead of TypeBox, and `91a29827` declares the type of every string enum
- `983ad978` discovers the Claude Code model catalog
- `526412e5` honors long cache retention on the Anthropic API for keep warm
- `dd691fc1` retries a Claude Code turn relay request that fails in transport before any response byte
- `630b6940` raises Node's dual-stack connection timeout, because relay requests failed on macOS (`server/http.ts`)
- `fa9670c8` makes the model of Get ready the model of the default family
- `ba854f0e` takes the model and the thinking level from one default
- `f81d842b` records the family that a conversation started on
- `a14a0ccc` reports Claude Code's own refusal of a turn
- `9a0d2931` moves this repository's review and fast families to GPT-6.2 and adds Refresh model catalog
- `db80d3fa` adds user-level `modelFamilies`
- `446d54c6` reports a 402 response as a billing limit
- `76280bf9` adds the Antigravity model provider; `cada8bb7` replaces it with an agent tool ([B05](B05-agent-tools.md))
- `34e001bd` ends a silent model call after the request timeout
