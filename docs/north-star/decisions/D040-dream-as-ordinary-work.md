# D040 Make dreaming ordinary work

Decided 2026-10-27, revised 2026-12-02. Source: upstream. Status: active.

@ultimate starts one dream branch with its handoff when the user starts a dream (`be1608a7`, `extensions/dream/DREAM.md`). A built-in automation opens an Inbox ask and starts no dream branch (`eef8b1c1`, `extensions/dream/built-ins.ts`). The trigger wakes @ultimate to write and park a handoff for the user (`eef8b1c1`, `extensions/dream/DREAM.md`).

During a hands-off goal, @ultimate may press Start for the user only when no other conversation runs (`extensions/dream/DREAM.md`). @ultimate records that choice with `goal decide` (`extensions/dream/DREAM.md`). The dream branch asks the user after @ultimate weighs in (`e34af09d`, [D044](D044-branches-ask-the-user.md)).

Approved proposals use ordinary branches or memory writes (`be1608a7`). Code retains chapter preparation and the checked, user-only switch (`be1608a7`, `extensions/dream/server.ts`).

**Why.** The commit keeps only what must not go wrong in code (`be1608a7`). The process lives in instructions (`be1608a7`).

**Rejected.** Tracked dream sessions, proposal states, waiting loops, `dream.asleepAfter`, and the scratch-instance chapter gate (`be1608a7`).

**Evidence.** `be1608a7`, `e34af09d`, and `eef8b1c1`. `extensions/dream/DREAM.md` owns the workflow. `extensions/dream/README.md` owns the chapter mechanics.
