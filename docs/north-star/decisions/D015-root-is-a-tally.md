# D015 Make the root a tally that runs no turns

Decided 2026-10-16, revised 2026-10-22. Source: upstream. Status: replaced by D050.

The former model gave each project one root. A root became a tally when its first branch started, then accepted no input and ran no turns (`00cdf3a`, `86ed900`). It recorded branch intents, abstracts, notes, and landings (`00cdf3a`). D050 replaces this model with @ultimate as the project's context (`89780b1b`).

**Why.** Work stayed in branch conversations. The root collected what the tree did (`00cdf3a`). The tools that made and seeded roots became obsolete when branches started from project memory (`86ed900`).

**Rejected.** Roots that were agents and wrote a brief for each branch (`00cdf3a`). Several roots in one project (`bbb0e3e`), removed by `86ed900`.

**Evidence.** `bbb0e3e`, `00cdf3a`, `86ed900`, and `89780b1b`.
