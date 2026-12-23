# B06 Project specialization

Status: shipped, at the snapshot (`lib/discovery.ts`, `lib/project-setup.ts`). Source: upstream.

A project adds its own tools, panels, surfaces, agents, skills, and settings in its `.ultimate/` folder, and commits them (`docs/running.md`). Everyone who opens the project and trusts it gets the same specialized agent ([D009](../decisions/D009-trust-before-project-setup.md)). The core stays the same in every project. The README calls the product "a coding agent you specialize for the project you work on" (`README.md`).

A trusted project can also share skills in `<project>/.agents/skills/` (`server/skills.ts`). The UI confirms before it disables project setup (`ece0358e`, `04b71c47`). A non-link `.git` file makes its folder its own decision root (`fccee338`). The project decision read does not take Pi's trust-file lock (`4dc81f5f`).

Settings → **Agents & model families** saves an extended definition as an overlay, so the base still supplies its instructions and tools (`lib/agents.ts`). That section refuses changes that an overlay cannot express (`lib/agents.ts`).

An enabled extension can ship agent definitions in its own `agents/` folder (`ab959a36`). Disabling the extension removes those definitions (`ab959a36`).

An agent definition can name a model family ([D043](../decisions/D043-model-families.md)). A standing agent's frontmatter can set its icon and tint (`17157665`), and a `title` that the UI shows as its name (`b9fb3b92`). A subagent can also start without a definition, from a label, a family or a model, tools, and instructions (`6b0fb859`).

A definition that lists `message` also gets `ask`; `denyTools: [ask]` removes it (`8794f933`, `extensions/subagents/README.md`).

Each standing agent reads its edited definition at its next input (`cad9aa80`, `extensions/prompt/server.ts`). If parsing fails, the agent keeps its last valid instructions (`5f7fc291`, `extensions/prompt/server.ts`).

Extensions declare their required secrets for setup and Settings → Secrets (`457c5a53`, `40b17d20`). A named provider's login can satisfy a declared secret (`07172eed`). Dictation can use the `OPENAI_API_KEY` secret or an OpenAI API key login. An OAuth login cannot provide that key (`extensions/dictation/README.md`, `fa24927a`).

An agent definition can list the skills that its agent sees in `skills:`. An empty list gives no skills, and no list gives all skills. The Agent card shows the listed skills as pills (`85b68619`, [Discovery and settings](../../../docs/settings.md)). The shipped scout and reviewer definitions have empty lists (`3f1ca441`, `agents/scout.md`, `agents/reviewer.md`). The watcher definition is gone (`4e4e4ed6`).

A project's `.ultimate/settings.json` can set the name and the icon of its installed app with `app`, and fix the port with `port` (`b1012b4f`, [Discovery and settings](../../../docs/settings.md)). A taken port then stops the start with its number (`docs/running.md`). Project-committed script triggers are dropped; automations now use schedule, event, or context triggers (`4e4e4ed6`, `extensions/automations/README.md`). The old onboarding cards that recommended Jev and Parallel are dropped; onboarding keeps only Get ready (`7ae0be64`, `extensions/onboarding/README.md`). The `integrate-ultimate`, `adopt-ultimate-setup`, and `how-ultimate-works` skills are dropped (`7ae0be64`). Saves in the overlay editor work again (`b3f585ff`).

This repository's `.ultimate/agents/reviewer.md` adds the project tool `diff_scan` to the shipped reviewer (`ddc8739a`). The read-only tool applies Jev rules to a Git diff and returns advisory findings (`.ultimate/extensions/diff-scan/README.md`). It skips when the classify extension is unavailable (`.ultimate/extensions/diff-scan/README.md`).

## Where it lives

- `.ultimate/`: the setup of this repository, an example
- `.ultimate/agents/reviewer.md`: this repository's reviewer overlay
- `.ultimate/extensions/diff-scan/`: this repository's diff review tool
- `skills/write-extension/`, `skills/solid-ui/`, `skills/ui-preview-round/`, and `skills/verify-ui/`: procedures for extensions and UI checks
- `server/skills.ts`: skill discovery, diagnostics, scopes, and `/skill:name` commands
- `extensions/onboarding/`: the Get ready dialog
- `extensions/manager/`: the Extensions section of Settings (`6baf783f`)
- `lib/discovery.ts` and `lib/project-setup.ts`: precedence and trust
- `lib/agents.ts`: definition discovery and overlay saves

## Decisions

- [D006](../decisions/D006-clone-apart-from-project.md) Keep the clone apart from the project
- [D009](../decisions/D009-trust-before-project-setup.md) Load a project setup only after the user trusts it
- [D018](../decisions/D018-own-personal-layer.md) Keep a personal layer apart from Pi
- [D027](../decisions/D027-project-code-through-branches.md) Send project code through a branch

## Evidence

- `1135742` separates the clone from the project
- `a5fe6b8` requires project trust before the project setup
- `248b25f` adds the later-removed `integrate-ultimate` skill; `7ae0be64` removes it
- `9d40a9b` adds `addTools` overlays
- `e099781` adds project script triggers; `4e4e4ed6` replaces them with three trigger types that wake subscribers
- `f23fbeb` adds skill scopes, diagnostics, and `/skill:name` commands
- `9e00ce6` keeps personal skills in `~/.ultimate/skills/`
- `bc3a786` adds three built-in skills for extensions and UI checks
- `d3c39fd` lets the Agents tab, now a Settings section, save overlays
- `ba7984e` keeps an overlay's `addTools` when its base inherits every tool
- `710be091` adds the later-removed project setup tour; `7ae0be64` removes its skill
- `e342ebe8` preserves symlinks during atomic JSON writes
- `85b68619` adds the skills list of a definition
- `b1012b4f` adds the app name, the app icon, and the fixed port of a project
- `7ae0be64` removes the old onboarding cards, walkthrough, splash, and skills
- `f9ce97fb` overlays the shipped reviewer instead of replacing it
- `ddc8739a` adds the project's `diff_scan` extension and reviewer overlay
