# D040 Make dreaming ordinary work

Decided 2026-10-27, revised 2026-11-26. Source: upstream. Status: replaced by D048.

The former workflow let @ultimate start a dream branch, then ask the user to prepare a new chapter (`be1608a7`). A built-in automation could ask for a dream without starting a branch (`eef8b1c1`). During a hands-off goal, @ultimate could start the dream for the user only when no other conversation ran (`be1608a7`). D048 removes Dream and chapter support.

**Why.** The commit kept only what must not go wrong in code and put the process in instructions (`be1608a7`). The v2 plan says chapter code will leave Dream (`f8da56a5`).

**Rejected.** Tracked dream sessions, proposal states, waiting loops, `dream.asleepAfter`, and the scratch-instance chapter gate (`be1608a7`).

**Evidence.** `be1608a7`, `eef8b1c1`, and `e0ff0b7f`.
