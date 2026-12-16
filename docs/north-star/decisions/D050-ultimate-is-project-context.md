# D050 Make @ultimate the project's context

Decided 2026-12-09. Source: upstream. Status: active.

@ultimate is one ongoing conversation that compacts itself and manages the project memory. The memory document stays on conversation 1 (`89780b1b`, `04d60384`, `extensions/lineage/README.md`). The separate root, tally of branch abstracts, root notes, and memory brief are gone (`89780b1b`).

**Why.** The v2 plan names @ultimate as the project's context and makes compaction normal. It removes chapters, the tally of branch abstracts, and the root documents beside @ultimate as part of its theme of deleting code (`f8da56a5`, [D047](D047-delete-code-to-simplify.md)).

**Rejected.** A separate root, tally, or memory brief (`89780b1b`).

**Evidence.** `89780b1b` removes the root and tally and moves project memory onto @ultimate. `04d60384` keeps the memory document on conversation 1 instead, because the migration could strand or delete memories. `extensions/lineage/README.md` holds the current model.
