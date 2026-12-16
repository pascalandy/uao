# D016 Share Ultimate as a personal project

Decided 2026-10-17, revised 2026-10-29 and 2026-12-11. Source: upstream. Status: active.

Ultimate remains a personal project shared as inspiration (`CONTRIBUTING.md`). Pull requests are welcome as shared ideas, but most remain unmerged; issues are not reviewed (`5524835f`, `CONTRIBUTING.md`). Users can install the `ultimate` bootstrap CLI from npm; a clone is still for work on Ultimate itself (`300ebed5`, `README.md`). Releases use CalVer and stable or nightly update channels (`014d87cb`, `8c301069`, `extensions/update/README.md`). Anything can change without a general migration promise (`CONTRIBUTING.md`); a release can still include a migration guide (`migrations/2026.12.0-v2.md`).

**Why.** The commit gives no reason (`e445117`). The post says that "there are no guarantees about what stays and what changes" (section "Just Getting Started"). The release commits add distribution and update channels, but give no broader policy reason (`014d87cb`, `8c301069`, `300ebed5`).

**Evidence.** `e445117` states the original policy. `465cf344` and `5524835f` revise it. `014d87cb` adds stable and nightly channels; `8c301069` switches to CalVer; `300ebed5` adds the npm CLI. Outside PR merges include `ba62f6c6`, `546cb645`, and `f05016b6`. These merges apply the core-improvement exception (inferred from their changes). `CONTRIBUTING.md`, `README.md`, `extensions/update/README.md`, and `migrations/2026.12.0-v2.md` hold the current policy and release details.
