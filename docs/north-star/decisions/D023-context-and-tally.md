# D023 Call the tally "context" in the UI

Decided 2026-10-18, revised 2026-10-28. Source: upstream. Status: replaced by D050.

Before D050, the user-facing name for the tally was project context, shown on a read-only History page (`76eaa574`). Code and stored kinds still used "tally" (`b99106e`). The sidebar's project path opened History, and its Memory row opened a separate Memory surface (`6ee7d47c`, `21669aa1`). D050 removes the separate tally and makes @ultimate the project's context (`89780b1b`).

**Why.** Agents and stored entries already used "tally". A rename needed migrations for no gain that a user saw (`b99106e`).

**Evidence.** `b99106e`, `89780b1b`.
