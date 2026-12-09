# Gamer Bingo: project notes (snapshot as of 2026-09-09)

## Overview

- Structured game racing project: a library of standardized game research documents plus corresponding competitive racing task files, used to run skill-based racing events across a wide variety of video games.
- Goal: a comprehensive, validated content library supporting a bingo-style racing board where players compete to complete game objectives as fast as possible.
- Target player: skilled but not practiced speedrunners. They know semi-optimized paths and major skips, but don't execute frame-perfect techniques.
- Success: every task is verifiable, completable within a racing session, and scoped to the player profile.

### State as of Sep 2026

- Library: Dark Souls, Hollow Knight, Hades, Tunic, Baldur's Gate 3, The Witcher 3, Super Mario 64, Stardew Valley, World of Warcraft (retail), OSRS, Dragon Warrior Monsters 1 & 2, Pokémon (Gens 1–4 and Gen 9), ToonTown, Fallout 4.
- WoW (retail/Midnight): flagged as a poor fit because of the subscription, online-only play and endgame scope. Main tasks cover early leveling; endgame went to Bonus Challenges.
- Stardew Valley: calibrated around in-game day length, with day-skipping as a core optimization.
- Pokémon Gen 4 research done, plus a cross-generation task doc spanning Gens 1–4 and Gen 9 with per-gen routing decisions.
- Standalone HTML bingo board: game color themes, click-to-complete, bingo detection, game filters, bonus challenges section.

## Task design principles

- Under 4 hours from a fresh save at racing pace.
- Long intros (Witcher 3 prologue ~50–70 min), slow animations (Pokémon Gen 4) or online dependencies (WoW, Dark Souls co-op) need restructuring or explicit exclusions.
- Endgame content goes in Bonus Challenges.
- Prerequisite chains must be fully costed from a fresh save (recurring misses: Hollow Knight grubs, WoW leveling, SM64 star counts).
- RNG-heavy, online-dependent and co-op tasks are excluded from main tasks.
- Tag all content: 🎮 base game, 💰 paid DLC, 🆓 free DLC.
- SM64: BLJ counts as glitchless; Switch version excludes BLJ tasks.
- Roguelikes, MMOs, sandbox and PvP games need adapted task frameworks.
- A research doc must pass the task-readiness checks (timing data, dependency graph, accessibility tiers, sequence breaks) before tasks are generated from it.

## Workflow and tools

- Per session: read the SKILL.md, open a compliant example (Dark Souls, OSRS, Tunic), do web research, write the deliverable, then validate it against the skill rules.
- Research doc first, racing tasks second. Tasks are always derived from the research doc.
- Audit older docs against the research template before generating tasks. Common gaps: timing overview, dependency graph, sequence breaks, accessibility tiers.
- Validation pass before delivery: difficulty ratings, time estimates, prereq chains, rule compliance.
- Sources: HowLongToBeat, speedrun.com, game wikis, GameFAQs (`site:gamefaqs.gamespot.com`).
- Large markdown files: write them with Python and unicode escapes for emoji. Heredocs break, and create_file fails silently on big files.
- Use project knowledge search rather than direct path reads for project files.
