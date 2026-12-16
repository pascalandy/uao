# D005 Compose tools in a codemode sandbox

Decided 2026-10-02, revised 2026-11-23 and 2026-12-09. Source: upstream. Status: active.

The agent can run one JavaScript script that calls several tools and reads Ultimate's state (`extensions/codemode/README.md`). The script runs in Pi Durable's QuickJS sandbox, and only injected functions reach the host. Pi Durable journals nested calls. A restart replays safe calls with their results; an interrupted unsafe call fails instead of running again (`extensions/codemode/README.md`). Script-only `tools.action`, `tools.sql`, and `tools.setDoc` use unsafe replay (`extensions/codemode/README.md`). The `message` tool replaces `tell` and `note`, and a one-shot automation replaces `notify`; scripts can call `message` as a nested tool (`aac991c2`, `extensions/messages/README.md`).

**Why.** A sandbox already existed in `pi-codemode`. The commit pins `pi-codemode` "rather than rebuilding sandbox isolation" (`1a0453c`).

**Rejected.** A sandbox built inside Ultimate (`1a0453c`). The earlier codemode extension of Ultimate, whose store write left a crash window (`3603c530`).

**Evidence.** `1a0453c` adds codemode. `3603c530` moves it onto Pi Durable's tool. `aac991c2` replaces `tell` and `note` with `message`, and `notify` with a one-shot automation on `conversations.answered`. `extensions/codemode/README.md` holds the mechanics.
