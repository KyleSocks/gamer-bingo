# HANDOFF: Gamer Bingo (game research + racing task library)

Last updated: 2026-12-09. Files: this folder is the full export of the "gamer bingo" Claude project
(38 research docs, 11 racing-task docs, both skills, notes). The older Desktop copy
(C:\Users\kyles\Desktop\Game Research docs and tasks) is an exact subset of it.

## 1. The idea

A library of standardized game research documents plus matching racing-task files, feeding a bingo-style racing board. Players race to complete objectives across many games.

Player profile: skilled but not practiced speedrunners. They know semi-optimized routes and major skips, but don't do frame-perfect tricks. Success: every task is verifiable, finishable in one racing session, and scoped to that player.

## 2. Current state

### Skills (the engine of the project)

- game-research skill: deep research report per game. Enhanced with series detection (Phase 3S: series overview, unifying themes, cross-game collectables, evolution, significant series breaks; plus 2 other popular entries get their own reports), story documentation.
- game-task-generator skill: 5-10 racing tasks per game, each 30 min to 4 h from a fresh save, rated difficulty 1-5 and time 1-5, with clear timed completion states. Updated with task quality balance rules, speedrun data requirements, bonus challenge handling.
- Both are installed as account skills (anthropic-skills:game-research and anthropic-skills:game-task-generator).

### Library (checked against the files)

Research + racing tasks (11 task files): Baldur's Gate 3, Dark Souls, Dragon Warrior Monsters 1
and 2, OSRS, Pokemon (one cross-gen task file covering the Gen 1-4 research docs + Gen 9),
Stardew Valley, Super Mario 64, The Witcher 3, Tunic, WoW retail (flagged a poor fit; endgame in
Bonus Challenges).

Research only, no task file yet (23): Age of Mythology, Animal Crossing, Catan, Diablo, Dig Dug,
Dragon Quest Monsters: The Dark Prince, Fallout, Fire Emblem: The Sacred Stones, Hades,
Halo Infinite, Hollow Knight, Hollow Knight: Silksong, Legend of Zelda, Megabonk, Minecraft, PEAK,
Portal, Skyrim, Sonic, Terraria, The Secret of Monkey Island, The Sims, ToonTown.

Compliant format anchors: Dark Souls, OSRS, Tunic.
NEW_GAME_INCENTIVES.md: brainstorm on scoring/board mechanics to get players into new games
(rookie multiplier, familiarity tax, mystery tiles, etc.) with the data fields the board needs.

### Board

A standalone HTML bingo board was built (per-game color themes, click to complete, bingo detection,
game filter toggles, bonus challenges). It was never saved to the project knowledge base, so it's
LOST unless a copy exists in an old chat download. Rebuilding it is the top remaining task.

## 3. Rules (from task-design-principles)

- Under 4 hours from a fresh save at racing pace, with the FULL prerequisite chain costed (recurring past mistakes: Hollow Knight grubs, WoW leveling, SM64 star counts).
- Endgame goes to Bonus Challenges.
- Exclude RNG-heavy and online/co-op dependent tasks from main tasks.
- Tag all content 🎮 base / 💰 paid DLC / 🆓 free DLC.
- SM64: BLJ counts as glitchless; Switch version excludes BLJ tasks.
- Roguelikes, MMOs, sandbox and PvP games each need adapted task frameworks.
- Tasks are always derived from a research doc that passes the task-readiness checks (timing data, dependency graph, accessibility tiers, sequence breaks).

## 4. Workflow

Read the SKILL.md -> open a compliant example doc -> web research (HowLongToBeat, speedrun.com, wikis, GameFAQs via site:gamefaqs.gamespot.com) -> write research doc -> audit against the template -> generate tasks -> validation pass (difficulty, time, prereqs, rules) -> deliver.

Large markdown files: write with Python and unicode escapes for emoji (heredocs break, create_file fails silently on big files). Use project_knowledge_search rather than direct path reads for project files.

## 5. Remaining plans

1. Rebuild the HTML bingo board from racing-tasks/ (and check old downloads for the original).
   Consider adding release_date / genre / cost_tier fields per game for the incentive ideas.
2. Write racing-task files for the 23 research-only games. Audit each research doc against the
   current game-research template first (timing overview, dependency graph, sequence breaks,
   accessibility tiers); many predate the series/timing requirements. Easy next picks for
   short sessions: Portal, Dig Dug, Sonic, Monkey Island, Hollow Knight.
3. Board games/party games (Catan, PEAK) and sandbox games (Minecraft, Terraria, The Sims,
   Animal Crossing) need the adapted task frameworks before tasks.
4. Keep evolving cross-gen / cross-game patterns as series are added.
