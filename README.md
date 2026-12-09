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

board/Game_Racing_Bingo.html: standalone page (open in a browser). 5x5 board with free center,
"New Board" reshuffle, per-game color themes, game filter toggles, bingo detection, task detail
modal, and a Bonus Challenges list (24 marathon tasks).

It holds 185 tasks across 38 games, MORE than the racing-tasks/ docs: only the 11 games with
task files (~74 tasks) trace back to a doc. The other ~111 tasks (Hollow Knight, Hades, Minecraft,
Portal 2, Skyrim, Terraria, Tears of the Kingdom, Scarlet/Violet, Fire Emblem, Halo, Animal
Crossing, Diablo IV, Fallout 4, AoM, Catan, Chess, Dig Dug, Sonic, Sims 4, Monkey Island,
ToonTown, PEAK, Megabonk) came from an earlier "validated file" and live ONLY in the board's
ALL_TASKS array. Treat the board as their source until task docs exist.

Known issues in the board:
- The legend is backwards: clicking a cell opens details, clicking the task NAME marks it done.
- Task/research mismatches: Fire Emblem tasks are for Three Houses but the research doc is
  The Sacred Stones; Sonic tasks are Sonic 1 zones but the research doc focuses on Frontiers;
  Chess has tasks but no research doc.
- Board state isn't saved (refresh = new board), and it loads Google Fonts from the web.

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

1. Write racing-task docs for the games whose tasks exist only in the board, starting from the
   board's tasks + each research doc, and re-validate them against the current rules (full
   prereq chains, 4-hour cap, no RNG/online dependence). Fix the Fire Emblem / Sonic / Chess
   mismatches while doing it.
2. Then make the board read from the docs (or generate ALL_TASKS from racing-tasks/) so the
   two can't drift apart again.
3. Board fixes: correct the legend, save progress in the browser, optional shareable seed so
   every racer gets the same board. Incentive ideas in NEW_GAME_INCENTIVES.md need
   release_date / genre / cost_tier fields per game.
4. Audit older research docs against the current template before generating tasks from them.
5. Keep evolving cross-gen / cross-game patterns as series are added.
