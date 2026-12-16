# D051 Start coordinator branches from a handoff

Decided 2026-12-09. Source: upstream. Status: active.

A coordinator branch starts from the handoff prompt alone. The source history stays readable through the fork, but it is not part of the branch's active context (`2f391dcc`, `extensions/lineage/README.md`). A branch can read project memory on demand (`extensions/lineage/README.md`).

**Why.** The commit says that a branch forked @ultimate's whole context, "about 230k tokens per branch". With a reset at its first entry, the branch context is the prompt that @ultimate writes (`2f391dcc`).

**Evidence.** `2f391dcc` changes branch context to the handoff. `extensions/messages/README.md` and `extensions/lineage/README.md` hold the mechanics.
