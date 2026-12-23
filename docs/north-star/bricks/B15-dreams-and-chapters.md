# B15 Dreams and chapters

Status: dropped, at the snapshot (`e0ff0b7f`). Source: upstream.

Up to the December 9 sync, a dream was ordinary branch work that proposed improvements, and a chapter was a fresh database that a dream could prepare (`be1608a7`, `4c94093`). The v2 cut removes the Dream workflow, the dream passes, and the chapter databases ([D048](../decisions/D048-remove-dream-and-chapters.md), `e0ff0b7f`). Each project now keeps one database. `f608df1f` retires the one-off automatic startup migration for pre-v2 homes. It refuses those homes and gives the path through `v2026.12.2` (`f608df1f`, `migrations/2026.12.0-v2.md`).

Other bricks now cover the old jobs of a dream. The compaction nudge shows a prompt bar above @ultimate's composer with `Run a self-improvement pass, then compact.` and `Compact now.` buttons. Pressing a button sends its text as the user ([B13](B13-background-work.md), `86eb99b5`, `6ff4a3d9`). Before compaction, the first button offers a self-improvement pass, which proposes changes to instructions and memory (`e50097d6`, `skills/self-improve/SKILL.md`, [B08](B08-ultimate-and-standing-agents.md)).

## Decisions

- [D048](../decisions/D048-remove-dream-and-chapters.md) Remove Dream and chapter support

## Evidence

- `34c001a` adds dreams, and `4c94093` adds chapters
- `be1608a7` makes a dream ordinary branch work
- `e0ff0b7f` removes Dream and the chapter code
- `82dd1dfb` adds the automatic migration from chapters to one database
