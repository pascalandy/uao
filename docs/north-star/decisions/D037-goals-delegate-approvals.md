# D037 Let a user-granted goal delegate approvals

Decided 2026-10-24, revised 2026-10-25 and 2026-12-09. Source: upstream. Status: active.

During a user-granted hands-off goal, @ultimate gives the approvals that [D017](D017-questions-get-proposals.md) assigns to the user (`001a193d`). @ultimate records each goal decision with its reason (`extensions/goal/README.md`). Each conversation has at most one open goal ledger; `goal` combines the former `plan` and `goal` tools (`c6b885b5`, `extensions/goal/README.md`). Force pushes still need the user (`extensions/goal/server.ts`). Since `2699ef7d`, the goal note no longer reserves secrets and logins for the user.

**Why.** The goal lets work continue while the user is away (`extensions/goal/README.md`). The commit gives no further reason for combining `plan` and `goal` into one ledger per conversation (`c6b885b5`).

**Evidence.** `001a193d` adds goals and changes the approval instructions. `65a251f` makes each goal change and its card delivery durable. `c6b885b5` combines `plan` and `goal`. `extensions/goal/README.md` holds the goal mechanics. `agents/coordinator.md` and `skills/ui-preview-round/SKILL.md` accept @ultimate's approvals during the goal.
