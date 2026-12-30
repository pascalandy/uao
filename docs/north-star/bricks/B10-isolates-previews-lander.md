# B10 Isolates, previews, and the lander

Status: shipped, at the snapshot (`extensions/workspaces/README.md`, `extensions/instance/README.md`). Source: upstream.

By default, each branch in a Git repository works in its own isolate, so several features can change the same code. `isolated: false` keeps a branch in the main checkout (`9da6f8d0`, `extensions/messages/README.md`, `extensions/workspaces/README.md`). An isolate separates files, not processes (`extensions/subagents/README.md`). A coordinator can preview its work in a separate Ultimate instance (`extensions/instance/README.md`).

Only `workspace submit` reaches the project's target branch ([D042](../decisions/D042-model-free-landing.md), `extensions/workspaces/README.md`). The model-free lander checks and lands the submission. It wakes the starter when the landing concludes the branch. A failed landing wakes the submitter to fix and submit again (`extensions/workspaces/README.md`).

When the project's lander runs checks or pushes, `subagent land` refuses to integrate a child directly into the project checkout (`extensions/workspaces/README.md`).

A project can configure checkout paths and creation and removal commands (`extensions/workspaces/README.md`). Clean checkouts can be released while unlanded commits stay on their Git branches (`extensions/workspaces/README.md`). The [workspace mechanics](../../../extensions/workspaces/README.md) describe recreation and cleanup.

A preview seeds a private copy of the user's Ultimate settings, agents, skills, and extensions. It copies Pi's model and settings files; its logins remain linked to the real home. The Tailscale registry stays linked (`extensions/instance/server.ts`). A preview uses its own home and Vite cache. It runs on its own branch and never pushes (`extensions/instance/README.md`).

The lander log shows each step and its duration. The landing card shows changed lines and estimated tokens (`extensions/workspaces/README.md`). A failed check names the failure and keeps its output in the log (`extensions/workspaces/README.md`).

The lander can reuse a passing check when the tree, command, and Node version match, and the saved pass descends from the landing base (`b6528b56`, `extensions/workspaces/README.md`). A landed lockfile is installed in the running clone before the restart (`62871a8f`, `extensions/workspaces/README.md`). A core restart holds new work so tasks can finish their current step before the host swaps processes (`94c6526e`, `docs/running.md`).

The lander runs the checks in `.ultimate/settings.json`. `scripts/test.ts` selects tests by changed path, extension, and importer (`.ultimate/settings.json`, `scripts/test.ts`). Lander checks and previews run in capped work cgroups when the service allows it ([B05](B05-agent-tools.md), `lib/cgroup.ts`).

A sidebar row shows `reviewing`, `preview up`, or `preview awaits you` for a branch (`extensions/sidebar/root.solid.tsx`). A preview can take a model for one start without changing the user's settings (`extensions/instance/README.md`).

The right panel's Diff tab shows a branch's changes against its target. It lists changed files in the sidebar and shows unified diffs, including before and after images (`e8175b5c`, `extensions/diff/README.md`). A user can comment on lines and send the comments to the branch as a review (`22f8c816`, `extensions/diff/README.md`).

ShowMe is an optional extension. It records a walkthrough for a reply-expected question on a preview-owning branch. **Show me** opens the walkthrough in a new tab. The tester can record a clip to check a reviewer finding (`181cbdd7`, `extensions/showme/README.md`).

`WorkspacesApi.submit` is part of the contract (`ada78546`). The lander shares its landing lock and retries a late target move (`24febd18`), fast-forwards regardless of `merge.ff` (`20a32892`), skips remote pre-merge when the submission already contains it (`99ada353`), runs checks with `bash` from `PATH` and without the host `NODE_ENV` (`fa93dd70`, `43ea4d45`), and kills escaped processes (`30c48076`). Concluding schedules worktree release in the background and reports a failed background removal (`c42465c9`, `9efef71f`, `544312cf`). `workspaces` frees concluded worktrees whose commits are pushed (`817b5fa1`), rebuilds a checkout whose removal a crash interrupted (`e47114fd`), and skips another home's checkouts during automatic cleanup (`9ae979d4`). `instance list` includes each preview's tailnet URL (`c46589ef`). The Diff panel groups files into Code, Tests, and Markdown (`1167382d`). ShowMe requires `video` (`d8a65657`).

## Where it lives

- `extensions/workspaces/`: isolates and the landing queue
- `extensions/workspaces/lander.ts`: the queue and its model-free log conversation
- `.ultimate/settings.json`: the checks, the push target, and the preview family assignment
- `extensions/instance/`: previews
- `extensions/diff/`: the Diff tab and line reviews
- `extensions/showme/`: preview walkthroughs and clip reviews

## Decisions

- [D008](../decisions/D008-worktree-per-conversation.md) Give parallel work its own isolate
- [D010](../decisions/D010-push-without-asking.md) Push landed work without asking again
- [D036](../decisions/D036-previews-on-instance-model.md) Preview every agent on one model
- [D037](../decisions/D037-goals-delegate-approvals.md) Let a user-granted goal delegate approvals
- [D042](../decisions/D042-model-free-landing.md) Use one model-free path to the target branch

## Evidence

- `b6528b56` reuses passing checks and moves automatic restart into workspaces
- `62871a8f` installs a landed lockfile in the running clone
- `94c6526e` drains work before a core restart
- `e8175b5c` adds the branch Diff tab and changed-file rows
- `22f8c816` adds line comments and sends them as a review
- `181cbdd7` restores ShowMe as an extension in v2
