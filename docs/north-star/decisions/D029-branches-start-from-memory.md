# D029 Start branches from project memory

Decided 2026-10-21, revised 2026-11-16. Source: upstream. Status: replaced by D051.

The former model kept up to 150 project memories on a root. A branch from a root with memories started from a brief with the memory index, the last 10 landings, and the full tally's location (`4c1b652`). Each memory write completed in full or made no change, and a landing did not write memory (`cd77dc1e`). D051 replaces the root brief with a coordinator handoff.

**Why.** The brief kept the start of a branch short (inferred from `4c1b652`). The tally stayed a history that the user could read (inferred from `4c1b652`).

**Rejected.** The whole tally as the start of each branch from a root with memory (`4c1b652`). A summary model that turned each landing into memory. It wrote most of the 145 memories of one root, with facts that the code, the docs, and `git log` already showed (`cd77dc1e`).

**Evidence.** `4c1b652`, `cd77dc1e`, and `2f391dcc`.
