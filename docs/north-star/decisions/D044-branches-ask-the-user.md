# D044 Let branches ask after @ultimate weighs in

Decided 2026-10-30, revised 2026-11-24 and 2026-12-09. Source: upstream. Status: active.

A branch sends its decisions to @ultimate first (`e34af09d`). After @ultimate weighs in, the branch asks the user in its own conversation with `ask`; the question and answer card live on the messages board (`4095e3b3`, `extensions/messages/README.md`). The standing agent that started the branch receives a question pointer and the answer as a note. That agent is @ultimate when a coordinator, a thread, or no standing agent started the branch (`5014cc55`, `ae0d4fc2`, `52054fd9`). Any conversation with the `ask` tool can ask the user in its own conversation (`extensions/messages/README.md`). A subagent or an agent without `ask` puts decisions in its final answer (`extensions/messages/README.md`). A coordinator asks the user directly when the user talks to it (`a7719a89`).

@ultimate can settle an open question from the user's answer in its chat (`7b09649d`). The action records the calling conversation and the user's input (`extensions/messages/server.ts`).

**Why.** The pointer and answer note keep @ultimate informed without a relay through its chat (`5014cc55`). The commit that moves questions into messages gives no further reason (`4095e3b3`).

**Rejected.** Only @ultimate can ask the user ([D022](D022-route-through-ultimate.md)). A subagent still answers only the conversation that started it (`3aed7ab8`).

**Evidence.** `e34af09d`, `5014cc55`, `ae0d4fc2`, `7b09649d`, `3aed7ab8`, `52054fd9`, and `4095e3b3`. [Messages](../../../extensions/messages/README.md) holds question and answer-card mechanics.
