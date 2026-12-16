# D043 Run agents and features on model families

Decided 2026-10-28, revised 2026-11-17 and 2026-12-10. Source: upstream. Status: active.

Agent definitions and model features use named model families (`741ec0da`). A model pin takes precedence over a family (`lib/families.shared.ts`). A family in an overlay replaces an earlier model pin (`a0b75c9e`). Settings → Agents & model families configures families and their assignments (`490f88b2`, `6baf783f`). `modelFamilies` in the user settings applies over the built-in families and under the saved and team families of a project (`db80d3fa`). A saved family change moves the standing conversations that follow it. A standing conversation with no recorded family also moves when its model and thinking level match the previous default family. Branches, subagents, and forks keep their start model, and other conversations pinned by model id stay unchanged (`9154c18c`, `extensions/models/families.ts`).

**Why.** One family change sets the model for each assigned agent or feature (`741ec0da`). Standing conversations follow a saved family change because editing the default family in Settings never reached @ultimate (`9154c18c`).

**Rejected.** Per-model concurrency caps were added with families, then removed before the snapshot (`741ec0da`, `a0b75c9e`). No local models needed them, and they added core code (`a0b75c9e`).

**Evidence.** `741ec0da`, `a0b75c9e`, `490f88b2`, `11809560`, and `db80d3fa`. [Model families](../../../extensions/models/README.md#model-families) holds the settings and precedence.
