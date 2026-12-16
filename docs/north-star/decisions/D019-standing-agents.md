# D019 Keep standing agents

Decided 2026-10-17, revised 2026-11-23 and 2026-12-09. Source: upstream. Status: active.

An agent definition with `resident: true` owns one permanent conversation in each project (`docs/subagents.md`). Nobody concludes a standing agent, so it keeps what it learned (`AGENTS.md`). @ultimate is a standing agent. The Voice standing agent is gone (`1401d351`). Side chat is removed; threads create branch conversations and send reports to their source (`f9e335ee`, `extensions/messages/README.md`). The lander runs no model ([D042](D042-model-free-landing.md)).

**Why.** The commit gives no reason (`8a1c100`). The post says that a standing agent "keeps its conversation and everything it learned about the project" (section "A Team, not an Agent"). The thread commit keeps the source agent and routes reports back to it (`f9e335ee`).

**Evidence.** `8a1c100`, `1401d351`, and `f9e335ee`. `docs/subagents.md` and `extensions/messages/README.md` hold the mechanics.
