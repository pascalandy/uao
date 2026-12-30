# Upstream

This file says how uao relates to `HazAT/ultimate`: the snapshot, the fork point, the differences, what still points at HazAT, and the sync rule.

## Snapshot

Each status in the north-star is true at the snapshot:

- Upstream: `HazAT/ultimate` at `f63ee10c`, 2026-12-28 (author date), release `2026.12.3`
- Fork: `pascalandy/uao` at `0d92329a`, 2026-12-30, the merge of this snapshot

`git log --oneline f63ee10c..$(git merge-base HEAD upstream/main)` lists the upstream commits that the map does not cover. No output means the map is current. The command needs the `upstream` remote.

The [changelog review](changelog.md) compares the public entries with this snapshot and records later upstream changes. Read that review when you assess a sync. Later upstream entries do not change a brick's status until their code reaches uao.

### Sync log

- 2026-10-23: upstream `11d1d4c` (2026-10-24), merged into uao by `01a53cc`
- 2026-10-24: upstream `4aaa074` (2026-10-24), merged into uao by `342b1e2`
- 2026-10-29: upstream `17d186b` (2026-10-29), merged into uao by `58a9e05`
- 2026-11-01: upstream `d0a2e17b` (2026-11-01), merged into uao by `739d025c`
- 2026-11-09: upstream `32e45c95` (2026-11-10), merged into uao by `e683f686`, the first merge of the job `uao-sync`, run by hand before its first Wednesday
- 2026-11-11: upstream `11c89136` (2026-11-10), merged into uao by `b3aef5f4`, the first Wednesday run of the job `uao-sync`
- 2026-11-18: upstream `6b6d88b6` (2026-11-18), merged into uao by `09b162a4`, the second Wednesday run of the job `uao-sync`
- 2026-11-25: upstream `e8abe7f1` (2026-11-25), merged into uao by `6059a4c6`, the third Wednesday run of the job `uao-sync`. The sync has 936 work commits and 225 merges, the largest sync so far
- 2026-12-02: upstream `d872c7e0` (2026-12-01), merged into uao by `34b987e8`, the fourth Wednesday run of the job `uao-sync`. The sync has 623 work commits and 213 merges
- 2026-12-09: upstream `0634e2ec` (2026-12-09), merged into uao by `81c6fe3b`, the fifth Wednesday run of the job `uao-sync`. The sync has 226 work commits and 87 merges
- 2026-12-16: upstream `601de180` (2026-12-15), merged into uao by `673aa7dd`, the sixth Wednesday run of the job `uao-sync`. The sync has 362 work commits and 145 merges. It brings the v2 cut and the first two releases, `2026.12.0` and `2026.12.1` ([Era 15](history.md#era-15-distilled))
- 2026-12-23: upstream `62e250ce` (2026-12-22), merged into uao by `aae5ae34`, the seventh Wednesday run of the job `uao-sync`. The sync has 157 work commits and 102 merges. It brings release `2026.12.2`, speech provider extensions, prompt bars, message quotes, live thinking summaries, and the return of the `video` extension ([Era 16](history.md#era-16-release-2026122-and-extensions))
- 2026-12-30: upstream `f63ee10c` (2026-12-28), merged into uao by `0d92329a`, the eighth Wednesday run of the job `uao-sync`. The sync has 70 work commits and 54 merges. It brings release `2026.12.3`, the `farewell` extension, `durable` branch tracking in Update and the npm CLI, and the announcement that `HazAT/ultimate` moves to Pi Roam ([Era 17](history.md#era-17-move-to-pi-roam-and-release-2026123))

## Fork point

uao forked from upstream `33c05e9` on 2026-10-23. Its first commit after the fork, `7698625`, adds one line to `README.md`. In Pascal's clone, the remote `origin` is `pascalandy/uao` and the remote `upstream` is `HazAT/ultimate` (local git configuration, not in the repository).

## Differences

- `README.md`: the hero image from `docs/assets/hero-v2b.png` (`621da68f`) and the line "`uao` stands for the Ultimate Agent Orchestrator." (`7698625`)
- `docs/north-star/` and the North star section of `AGENTS.md`: this map (`7779cce`, `49ee895`, [D033](decisions/D033-one-north-star.md))

`README.md` and `AGENTS.md` are the only upstream files that uao changes. These two changes are the current exceptions to the sync rule. Using places that upstream does not edit decreases the risk of a merge conflict. These places do not prevent all conflicts.

## What still points at HazAT

uao does not change these files ([D034](decisions/D034-follow-upstream.md)). Read each pointer with its meaning in uao:

- [Push permission](../../AGENTS.md#push-permission) and `docs/worktrees.md` name `origin` as `HazAT/ultimate`. In uao, `origin` is `pascalandy/uao`
- `README.md`, `cli/README.md`, and the [explainer](sources/explainer-page.md) give setup steps for `HazAT/ultimate`. The npm command (`npx ultimate@1`) clones `HazAT/ultimate` at `durable` once that branch exists, or its default branch otherwise (`cli/ultimate.mjs`, `0d0ee8d0`, `96db5b93`). A uao setup must use `pascalandy/uao` instead (inferred from the remotes)
- `CONTRIBUTING.md` and `agents/ultimate.md` search `HazAT/ultimate` for feature reference PRs (`465cf344`). The contribution policy now accepts selected core improvements ([D016](decisions/D016-personal-project.md))
- `.ultimate/skills/ultimate-release/SKILL.md` and `.github/workflows/release.yml` check the release workflow and the release tag against `durable` in `HazAT/ultimate`, and publish `cli/` with `--tag app` (`9ec3ed71`, `44e12914`, `4e2ff7c6`)
- `extensions/update/` compares the clone with `origin`. In uao, the extension follows `pascalandy/uao` (inferred from `extensions/update/README.md` and the remotes). Its default `stable` channel follows the newest local release tag that `origin/<default branch>` contains (`014d87cb`, `extensions/update/clone.ts`). `extensions/update/durable.ts` moves an installed clone from `origin/main` to `origin/durable` once `origin/main` holds an unrelated project, and refuses an unrelated `origin/main` (`426cf413`). `pascalandy/uao` has no release tag at this snapshot (`git ls-remote --tags origin`), but a clone that also fetches `upstream` has its tags, and they become reachable once a sync merges them. A fresh clone of `pascalandy/uao` alone has no release tag, so on `stable` it reports that no stable release exists (inferred from `extensions/update/clone.ts`). A self-hosted dev checkout always follows the branch (`extensions/update/README.md`)
- `.ultimate/settings.json` sets `"push": "origin"`, so the lander pushes to `pascalandy/uao` (inferred from the remotes)
- `README.md` tells a fork to paste the changelog's follow prompt into @ultimate (`c19ee333`). uao does not need that prompt, because it merges upstream each week ([D034](decisions/D034-follow-upstream.md))
- `README.md` and `extensions/farewell/` announce that `HazAT/ultimate` is moving to Ultimate for Pi Roam (`https://ultimate.engineer/`), that `npx ultimate@1` and the `durable` branch keep this standalone app, and that a clone must never merge the new Pi Roam `main` into this app (`79a0e457`, `30849d25`, `549f421b`, `701b2a73`)

The old machine-specific paths and user names in `docs/worktrees.md`, `docs/running.md`, and `extensions/pause/README.md` are gone (`eb5b61d2`). The comment cleanup removed the links to `HazAT/ultimate` pull requests from `lib/schema.ts` and `server/http.ts` (`950a7ef9`, `b889d083`, [D045](decisions/D045-code-explains-itself.md)). `AGENTS.md` no longer advertises the private backup Worker (`55544315`). The cloud README no longer names `HazAT/ultimate-fleet`; it says that the Worker lives in its own repository and is deployed from there (`extensions/cloud/README.md`, `65b15d79`). The Dream workflow and the integration skill, which also searched `HazAT/ultimate`, are gone (`e0ff0b7f`, `7ae0be64`).

## Sync rule

The job `uao-sync` merges `upstream/main` into uao each Wednesday through a pull request. The job runs the checks and its two review loops, then merges the pull request without Pascal ([D034](decisions/D034-follow-upstream.md)). To undo one sync, run `git revert -m 1 <merge>` on a branch, and merge that revert through a pull request. The sync pull request lands with a merge commit, never with a squash or a rebase (Pascal, 2026-10-24). A squash or a rebase replaces the upstream commits with new commits, so `check_links.py` rejects the upstream SHAs that the north-star cites. uao keeps its own additions in places that upstream does not edit: `docs/north-star/`, `docs/assets/`, new files in `.ultimate/`, and `~/.ultimate/`.

After each merge:

1. Run `python3 docs/north-star/check_links.py` and the other checks in [How a change lands](dev-preferences.md#how-a-change-lands)
2. Check each brick status, and each item of [Known drift in upstream docs](#known-drift-in-upstream-docs), against the new code
3. Update the bricks and the decisions that changed
4. Only when the merge changes a principle, a brick's status, or a decision's rule, add a decision
5. Add the new commits to [history.md](history.md)
6. Update the counts in [evolution.md](evolution.md)
7. Update the [snapshot](#snapshot)

## Known drift in upstream docs

These upstream texts disagree with the code at the snapshot. uao records these disagreements and does not fix the upstream texts:

- `extensions/models/README.md` still describes model selection for the lander. The lander runs no model (`cfd0e93b`, `extensions/workspaces/lander.ts`). That README also says that new conversations never inherit a model without a login. The code preserves a configured default when no configured choice has a login (`4497cb74`, `lib/agents.ts`)
- `extensions/instance/README.md` gives one fixed default preview model. The preview uses its assigned family when no model pin is set (`741ec0da`, `extensions/instance/server.ts`)
- `docs/settings.md` says Update checks hourly. The timer compares every five minutes; only fetches have an hourly gate (`extensions/update/server.ts`, `extensions/update/README.md`)
- `README.md` says that a branch starts from @ultimate's latest compaction summary and everything since. A branch starts with a fresh context and its handoff (`2f391dcc`, `extensions/lineage/README.md`)
- `extensions/subagents/README.md` and the summary family in `lib/families.shared.ts` still name tree abstracts. `89780b1b` removed the abstracts
- The opening lines of `extensions/automations/README.md` say "A fire only wakes". Its `## Prompt` section and `extensions/automations/scheduler.ts` show a prompt bar instead of a wake-up when `prompt` is defined (`86eb99b5`)

`d8a65657` added `video` to `defaultOff` in `shared/extension-api.ts` and updated `docs/settings.md` to list both `showme` and `video`; `f608df1f` removed `keep-warm` from the list of permanently removed extensions. The v2 cut fixed or removed several older items. `extensions/README.md` no longer conflicts with `lib/`, because the chapters helper is gone from `lib/` (`e0ff0b7f`). The `voice` definition in `docs/subagents.md` and the old list of default-off built-ins in the onboarding README are gone (`1401d351`, `7ae0be64`). The forked `README.md` no longer says that roots run no turns, because @ultimate is now the tally (`89780b1b`).

The old pinned-model list is fixed in `docs/subagents.md`. Shipped definitions now name families (`741ec0da`, `b2f7043f`). The event-history description in [Events](../extensions/events.md) does not claim exclusivity, so event triggers do not contradict it (`a7f32b5`). The README now says that some built-ins start off, so it agrees with [D031](decisions/D031-resource-built-ins-off.md) (`464697b3`).

The workspaces README now says that a starter gets a waking input only when its branch concludes; otherwise it gets a note (`218c5107`).

The former health-backup claim is gone with the health extension (`a4574f48`). The former mismatch around automation `act` is gone because grants and `act` were removed (`ef738270`).
