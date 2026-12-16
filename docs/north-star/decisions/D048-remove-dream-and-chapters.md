# D048 Remove Dream and chapter support

Decided 2026-12-08. Source: upstream. Status: active.

Dream is no longer a product workflow. The v2 change removes Dream and the chapter code it used (`e0ff0b7f`). Each project now has one database, with the old chapter layout backed up during migration (`migrations/2026.12.0-v2.md`).

**Why.** The v2 plan makes @ultimate one ongoing conversation that compacts itself, with no chapters (`f8da56a5`). The release entry of `2026.12.0` says that each project keeps a single history, "so search and the sidebar cover everything, and nothing gets split across files". In place of a dream, @ultimate offers a self-improvement pass before it compacts (`e50097d6`, [changelog review](../changelog.md)).

**Evidence.** `f8da56a5`, `e0ff0b7f`, and `migrations/2026.12.0-v2.md`.
