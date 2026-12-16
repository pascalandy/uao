# D039 Remove automation grants

Decided 2026-10-25. Source: upstream. Status: replaced by D049.

The former automation system removed grants for dream, compact, and chapter actions, and removed the `act` operation (`ef738270`). The former Dream workflow still required the user to approve sleep (`ef738270`). D049 replaces action automations with triggers that only wake conversations.

**Why.** No automation held a grant, and no `act` call had been made (`ef738270`).

**Rejected.** Grants and their action dispatcher, introduced by `d6c9628` and removed by `ef738270`.

**Evidence.** `ef738270` removes the grants. `4e4e4ed6` rebuilds automations as wake-only triggers.
