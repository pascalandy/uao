# D008 Give parallel work its own isolate

Decided 2026-10-02. Source: upstream. Status: active.

By default, a worker, a designer, and each coordinator branch work in their own isolate, a git worktree. `isolated: false` keeps a branch in the main checkout, also in a Git repository. Since `9da6f8d0`, a branch without `isolated` gets an isolate only when its project is inside a Git repository (`extensions/messages/branch.ts`).

**Why.** Parallel edits do not affect the user's checkout (`1c10440`). The post says that "Every feature gets its own worktree" (section "A Team, not an Agent"). Thus, features can change the same UI components at the same time.

**Rejected.** Workers that edit the shared checkout (`1c10440`).

**Evidence.** `1c10440` adds isolates. `agents/worker.md` and `agents/designer.md` set `isolate: worktree`. `docs/worktrees.md` holds the mechanics.
