# D047 Delete code to simplify Ultimate

Decided 2026-12-08. Source: upstream. Status: active.

Remove code that Ultimate does not need so the product becomes smaller and simpler. Add code only when it has a reason and enables more deletion (`f8da56a5`).

**Why.** The v2 plan wants to "get the most out of Ultimate by removing what it doesn't need, so everything becomes smaller and simpler" (`f8da56a5`). The release entry of `2026.12.0` says that the release removes about 31,000 lines, so Ultimate "has fewer moving parts to understand" ([changelog review](../changelog.md)).

**Evidence.** `f8da56a5` records the v2 direction.
