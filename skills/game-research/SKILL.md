---
name: game-research
description: >
  Deep-research skill for video games of any genre — story-driven, open-world, PvP, or competitive.
  Use when the user wants to research a game, find collectables/achievements, map bosses, explore
  story paths, or compile completionist breakdowns. Trigger on game titles with words like "research",
  "bosses", "achievements", "100%", "tracker", "checklist", "guide", or "breakdown". Also trigger
  when the user wants a game report or asks to study a game in depth. For series games, also
  creates separate research reports for the 2 most popular/well-rated/recent other entries.
  Always writes a detailed markdown report named after the game.
---

# Game Research Skill

This skill guides you through performing thorough, structured research on a video game and producing
a detailed markdown report. The goal is to surface every meaningful, measurable piece of progression
in the game **with enough context for task generation**: timing estimates, difficulty ratings,
unlock requirements, and accessibility tiers.

> **Primary Consumer:** The `game-task-generator` skill reads these reports to create 30-minute to
> 4-hour play sessions. Every section should answer: *"What can a player do, how long will it take,
> how hard is it, and what do they need first?"*

---

## Key Principles for Task-Ready Research

Before diving into phases, internalize these principles:

### Target Player Profile

All time estimates assume a **skilled, focused player** who:
- Defeats most bosses and enemies on first attempt
- Navigates efficiently without getting lost
- Skips non-essential exploration unless required
- Plays with purpose and urgency
- Is **not** a speedrunner — no glitches, exploits, or frame-perfect execution

This is faster than a casual player but slower than competitive speedruns.

### Data Requirements

| Principle | Why It Matters |
|-----------|----------------|
| **All times are cumulative from fresh save** | A "75 min" boss means 75 min from New Game, not 75 min from wherever you are. Tasks assume fresh saves. |
| **Story times only include REQUIRED content** | Optional bosses/areas are documented separately. Main story time = minimum required progression. |
| **Everything needs a time estimate** | Tasks are scoped to 30 min – 4 hours. Without timing, task generation is guesswork. |
| **Everything needs a difficulty rating** | Tasks are rated 1–5 difficulty. Research must provide this context. |
| **Dependencies must be explicit** | A task that requires 6 hours of prerequisites is invalid. Research must map unlock chains. |
| **Required vs Optional must be clear** | Every boss/area classified. Dependency graph shows required (solid) vs optional (dashed) paths. |
| **Document glitchless sequence breaks** | Skips enable speedrun-lite tasks. Rate difficulty 1-5 and note time saved. |
| **Collectables need accessibility tiers** | "46 grubs" is useless if 30 require late-game abilities. Break down by progression stage with cumulative times. |
| **Flag paid DLC clearly** | Tasks cannot require paid DLC. Every piece of content must be tagged base game / free DLC / paid DLC. |

---

## Phase 1 — Identify the Game and Classify Its Type

Before researching, confirm:
- **Full official title** (including subtitle, edition, year if ambiguous)
- **Platform(s)** — some games have platform-exclusive content
- **Version / DLC scope** — base game only, or include all DLC/expansions?

If the user has not specified, ask once before proceeding.

Then **classify the game type** to determine which research path to follow:

| Signal | Likely Type |
|--------|-------------|
| Has a campaign, story missions, boss fights | Story-Driven |
| Primary mode is matchmaking against other players | PvP / Competitive |
| Has both a campaign AND ranked/multiplayer modes | Hybrid |
| Short repeated runs, permadeath, meta-progression | Roguelike / Survivors-like |

Examples: 
- Elden Ring, Hollow Knight, Fire Emblem → Story-Driven
- Valorant, Street Fighter 6, League of Legends → PvP
- Halo Infinite, Destiny 2 → Hybrid
- Megabonk, Vampire Survivors, Hades, Dead Cells → Roguelike / Survivors-like

Also **determine whether the game is part of a series**. If it is, note the full list of mainline entries and any major spin-offs.

**Series Sibling Reports:** When the game belongs to a series, after completing the primary report, identify the **2 most popular, well-rated, or recent** other entries in the series (excluding the primary game). Research each and produce a full standalone report for each one using the same process. Save each as `/mnt/user-data/outputs/[Game Title].md` and present all files together at the end.

---

## Phase 2 — Research Strategy

Use **web search** heavily and systematically. Prioritize these source types (in order):

1. **Official wikis** (Fandom, Wiki.gg, dedicated fan wikis) — most complete for characters, maps, collectables, and bosses
2. **HowLongToBeat.com** — CRITICAL for timing estimates; search for every game
3. **Speedrun.com** — glitchless category times for speedrun task calibration
4. **Official game site / patch notes** — authoritative on current roster, maps, and abilities
5. **IGN / GameFAQs guides** — reliable structured walkthroughs and character breakdowns
6. **Achievement/trophy lists** (PSNProfiles, TrueAchievements, Steam) — reveals hidden progression
7. **Competitive resources** (Liquipedia, Mobafire, Tierlist sites) — useful for PvP character data

### Search Query Templates — Story-Driven Games

```
"[Game Title] howlongtobeat"
"[Game Title] speedrun glitchless any%"
"[Game Title] wiki all bosses"
"[Game Title] all collectables locations"
"[Game Title] story walkthrough all chapters"
"[Game Title] achievements trophy list"
"[Game Title] side quests complete list"
"[Game Title] new game plus differences"
"[Game Title] multiple endings guide"
"[Game Title] secret areas hidden items"
"[Game Title] progression guide what order"
"[Game Title] ability unlock order"
"[Game Title] 100% completion guide"
"[Game Title] DLC content list paid free"
"[Game Title] missable content guide"
"[Game Title] sequence break guide"
"[Game Title] skip [area/boss] glitchless"
"[Game Title] early [item/ability] no glitches"
"[Game Title] optional bosses list"
"[Game Title] required vs optional content"
"[Game Title] minimum bosses to beat game"
```

### Search Query Templates — PvP / Competitive Games

```
"[Game Title] howlongtobeat"
"[Game Title] all characters roster complete list"
"[Game Title] character abilities kit breakdown"
"[Game Title] all maps list current"
"[Game Title] game modes list"
"[Game Title] ranked progression tier system"
"[Game Title] how long to unlock all characters"
"[Game Title] new player guide time to competitive"
"[Game Title] achievements trophy list"
"[Game Title] battle pass free vs paid rewards"
```

### Search Query Templates — Roguelike / Survivors-like Games

```
"[Game Title] howlongtobeat"
"[Game Title] all characters unlock requirements"
"[Game Title] character tier list"
"[Game Title] all weapons items list"
"[Game Title] meta builds guide"
"[Game Title] progression guide unlock order"
"[Game Title] all maps stages biomes"
"[Game Title] achievements steam guide"
"[Game Title] how long to unlock everything"
"[Game Title] run length average time"
"[Game Title] difficulty tiers unlock"
"[Game Title] meta progression guide"
"[Game Title] final boss guide"
"[Game Title] 100% completion guide"
```

### Search Query Templates — Timing & Difficulty (RUN FOR ALL GAMES)

```
"[Game Title] howlongtobeat main story"
"[Game Title] howlongtobeat completionist"
"[Game Title] speedrun.com glitchless"
"[Game Title] hardest boss ranked"
"[Game Title] difficulty tier list bosses"
"[Game Title] how long to beat [specific area/chapter]"
"[Game Title] boss difficulty ranking"
```

Run **at least 8-12 searches** for any game. For large games, run 15+. Use `web_fetch` on the most promising wiki or official site URLs to get complete lists rather than relying on search snippet previews alone.

**Always fetch HowLongToBeat data** — this is non-negotiable for task generation.

---

## Phase 3 — Information to Collect

Gather data across the categories relevant to the detected game type. Every category must include **timing estimates** and **difficulty ratings** where applicable.

### Difficulty Rating Scale (use consistently)

| Rating | Meaning | Examples |
|--------|---------|----------|
| 1 | Trivial | Tutorial boss, basic platforming, no fail state |
| 2 | Easy | Early-game bosses, simple puzzles, forgiving timing |
| 3 | Moderate | Mid-game content, requires attention, some deaths expected |
| 4 | Hard | Late-game bosses, precise execution, multiple attempts likely |
| 5 | Extreme | Endgame challenges, superbosses, top-tier skill required |

### Time Estimate Guidelines

**CRITICAL: All time estimates are CUMULATIVE from a fresh save file.**

This means: "How long from pressing 'New Game' until this content is completed?"

- Provide **single values in minutes** (e.g., "45 min" not "45-60 min")
- Use the **lower end** of any estimated range — these players move fast
- **Include all prerequisite time** — if reaching a boss requires 2 prior bosses and 3 areas, add all that time
- Base estimates on a **skilled player** with the following profile:
  - Defeats most bosses and enemies on first attempt
  - Knows how to navigate efficiently (won't get lost)
  - Skips non-essential content unless the task requires it
  - Plays with purpose, not leisurely exploration
  - **Not** a professional speedrunner — no glitches, optimal routes, or frame-perfect tricks

### Required vs Optional Content

**CRITICAL: Story progression times only include REQUIRED content.**

Every piece of content must be classified as:

| Classification | Definition | Include in Story Time? |
|----------------|------------|------------------------|
| **Required** | Cannot progress the main story without completing this | ✅ Yes |
| **Optional** | Can be skipped entirely and still complete the game | ❌ No |

**Examples:**
- Hollow Knight: False Knight = Required (blocks progression). Gruz Mother = Optional (can walk past).
- Dark Souls: Gargoyles = Required (ring both bells). Moonlight Butterfly = Optional (side area).
- Zelda: Dungeon bosses = Required. Heart pieces = Optional.

When calculating cumulative time for story progression:
- **Only sum required content** — optional bosses, side areas, and collectables are excluded
- **Document optional content separately** — still useful for completionist tasks, but don't inflate story times

**How to calculate cumulative time:**

| Content Type | Formula |
|--------------|---------|
| Required Boss | Time to reach boss (via required path only) + fight duration |
| Required Area | Time to unlock access (required prerequisites only) + time to traverse |
| Optional Boss | Document separately with its own cumulative time (including how to reach it) |
| Optional Area | Document separately; do NOT add to main story progression time |
| Collectable set | Time to unlock all required abilities + time to collect the items |
| Achievement | Time for all prerequisites + time for the achievement-specific action |

**Example calculation for Mantis Lords (REQUIRED):**
```
Fresh save → False Knight defeated: 10 min
→ Greenpath cleared + Hornet 1 defeated: +45 min (55 min total)
→ Fungal Wastes → Mantis Village: +15 min (70 min total)
→ Mantis Lords fight: +5 min
= 75 min total from fresh save
```

**Example calculation for Gruz Mother (OPTIONAL):**
```
Gruz Mother is optional — NOT included in main story time.
Document separately: "Gruz Mother: 5 min from fresh save (Forgotten Crossroads)"
```

---

### FOR STORY-DRIVEN GAMES

#### 3.1 Overall Timing Data (MANDATORY)

Pull from HowLongToBeat and document clearly:

| Metric | Time | Source |
|--------|------|--------|
| Main Story | X hours | HowLongToBeat |
| Main + Extras | X hours | HowLongToBeat |
| Completionist | X hours | HowLongToBeat |
| Speedrun (Any% Glitchless) | X min | speedrun.com |
| Speedrun (100% Glitchless) | X hours | speedrun.com |

#### 3.2 Story Progression with Timing

For each chapter/area/act, document with **required vs optional** status:

| Chapter/Area | Est. Time | Difficulty | Prerequisites | Key Content | Required? |
|--------------|-----------|------------|---------------|-------------|-----------|
| [Name] | XX min | 1-5 | [What must be done/obtained first] | [Bosses, items, events] | Yes/No |

**CRITICAL:** Est. Time for **required** areas is cumulative and contributes to main story time. **Optional** areas should still have cumulative times documented, but they are NOT added to the main story progression total.

Example:
| Chapter/Area | Est. Time | Difficulty | Prerequisites | Key Content | Required? |
|--------------|-----------|------------|---------------|-------------|-----------|
| Forgotten Crossroads | 30 min | 2 | None (starting area) | False Knight (req), Gruz Mother (opt) | Yes |
| Greenpath | 55 min | 2 | Vengeful Spirit spell | Hornet 1 (req), Mothwing Cloak | Yes |
| Fungal Wastes | 75 min | 3 | Mothwing Cloak | Mantis Lords (opt), Mantis Claw (opt) | Yes (traversal only) |
| Mantis Village | 75 min | 3 | Mothwing Cloak | Mantis Lords, Mantis Claw | No (optional) |

*Note: Times are cumulative from fresh save. Greenpath is 55 min because it includes the 30 min for Crossroads.*

*Note: Mantis Village is optional — you CAN skip it and still beat the game. Its time is documented but NOT included in the main story total.*

#### 3.3 Dependency Graph (CRITICAL FOR TASK GENERATION)

Create a clear unlock chain showing what enables what. **Distinguish required vs optional content:**

**Line notation:**
```
────────►  Solid line = REQUIRED (must complete to progress story)
─ ─ ─ ─►  Dashed line = OPTIONAL (can skip entirely)
· · · · ►  Dotted line = SEQUENCE BREAK (skip via glitchless trick)
```

Example for Hollow Knight:
```
Game Start
    │
    ▼
Forgotten Crossroads (accessible immediately)
    │
    ▼
False Knight ─────────────────────► Opens path to Greenpath [REQUIRED]
    │
    ├ ─ ─ ─ ─► Gruz Mother [OPTIONAL - can walk past]
    │
    ▼
Greenpath
    │
    ▼
Hornet 1 ─────────────────────────► Mothwing Cloak (dash) [REQUIRED]
    │
    ▼
Fungal Wastes (requires dash)
    │
    ├ ─ ─ ─ ─► Mantis Lords ─ ─ ─► Mantis Claw (wall climb) [OPTIONAL]
    │                              (but unlocks many areas)
    │
    ▼
City of Tears ────────────────────► [REQUIRED for main story]
    │
    · · · · · · · · · · · · · · · ·► Shade Skip: Can reach City early
                                     without Mantis Claw [SEQUENCE BREAK]
```

**Required information for each node:**
- **Required nodes:** Include in main story time estimate
- **Optional nodes:** Document separately; do NOT include in main story time
- **Sequence break paths:** Document what they skip and difficulty rating

#### 3.4 Sequence Breaks (Glitchless Only)

Document any ways to skip content or access areas early **without glitches**. These are unintended but mechanically possible paths.

| Sequence Break | What It Skips | How to Execute | Difficulty | Time Saved |
|----------------|---------------|----------------|------------|------------|
| [Name/Description] | [Content bypassed] | [Brief explanation] | 1-5 | XX min |

**Difficulty ratings for sequence breaks:**
| Rating | Meaning | Examples |
|--------|---------|----------|
| 1 | Trivial | Walking around an enemy, obvious alternate path |
| 2 | Easy | Simple platforming trick, minor route deviation |
| 3 | Moderate | Precise jumps, specific item/ability usage |
| 4 | Hard | Frame-tight execution, obscure knowledge required |
| 5 | Extreme | Near-frame-perfect, extensive practice required |

**What counts as "glitchless":**
- ✅ Unintended platforming (pogo bouncing, damage boosting)
- ✅ Skipping triggers by going around them
- ✅ Using items/abilities in unintended ways
- ✅ Obscure but intentional game mechanics
- ❌ Clipping through walls
- ❌ Memory manipulation / save corruption
- ❌ Out-of-bounds exploits
- ❌ Animation cancels that break physics

**Example sequence break documentation:**
| Sequence Break | What It Skips | How to Execute | Difficulty | Time Saved |
|----------------|---------------|----------------|------------|------------|
| Shade Skip (Hollow Knight) | Mantis Claw requirement for City of Tears | Die in specific location, use shade's collision to reach ledge | 4 | 30 min |
| Early Master Sword (BotW) | Stamina wheel requirements | Use campfire menu to repeatedly restore stamina while pulling | 2 | 60+ min |
| Basin Skip (Hollow Knight) | Crystal Heart for Ancient Basin | Precise pogo chain off enemies | 5 | 20 min |

**Why document sequence breaks?**
- Task generator can create "speedrun-lite" tasks using easier breaks
- Helps estimate minimum required time more accurately
- Identifies which "required" content is actually skippable for skilled players

#### 3.5 Bosses with Full Context

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | Optional? |
|------|----------|------------|-----------|---------------|---------|-----------|
| [Name] | [Area] | 1-5 | XX min | [Abilities/items needed] | [Drops, unlocks] | Yes/No |

**Est. Time** = cumulative time from fresh save, including all prerequisites + travel + fight

**CRITICAL:** 
- **Required bosses (Optional? = No):** Their times contribute to main story progression
- **Optional bosses (Optional? = Yes):** Still document with full cumulative time, but do NOT include in main story total

Example:
| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | Optional? |
|------|----------|------------|-----------|---------------|---------|-----------|
| False Knight | Forgotten Crossroads | 2 | 10 min | None | Access to Greenpath | No |
| Gruz Mother | Forgotten Crossroads | 1 | 5 min | None | Geo, mask shard | Yes |
| Hornet 1 | Greenpath | 3 | 55 min | Vengeful Spirit | Mothwing Cloak (dash) | No |
| Mantis Lords | Mantis Village | 4 | 75 min | Mothwing Cloak | Mantis respect, Deepnest access, Mantis Claw | Yes |
| Soul Master | Soul Sanctum | 3 | 90 min | Mantis Claw (to reach City) | Desolate Dive spell | No |

*Note: Mantis Lords at 75 min includes: False Knight (10) + Greenpath/Hornet (45) + Fungal Wastes travel (15) + fight (5). However, since Mantis Lords is OPTIONAL, this 75 min is NOT added to main story time.*

*Note: Gruz Mother is skippable (walk past the boss room), so it's optional despite being in the starting area.*

#### 3.5 Collectables with Accessibility Tiers (CRITICAL)

Do NOT just list totals. Break down by **when they become accessible**:

##### [Collectable Type] (e.g., Grubs, Korok Seeds, Audio Logs)

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early Game (no abilities) | X | Starting equipment only | 0 min | XX min | XX min |
| After [Ability 1] | X | [Ability name] | XX min | XX min | XX min |
| After [Ability 2] | X | [Ability name] | XX min | XX min | XX min |
| Late Game / Post-story | X | [Requirements] | XX min | XX min | XX min |
| **Total** | **X** | All abilities | **XX min** | **XX min** | **X hours** |

Example for Hollow Knight Grubs:
| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early Game | 8 | None | 0 min | 20 min | 20 min |
| After Mantis Claw | 12 | Wall climb | 75 min | 30 min | 105 min |
| After Crystal Heart | 10 | Super dash | 120 min | 25 min | 145 min |
| After Isma's Tear | 8 | Acid swimming | 150 min | 20 min | 170 min |
| After Shade Cloak | 8 | Shadow dash | 180 min | 25 min | 205 min |
| **All 46 Grubs** | **46** | All abilities | **180 min** | **120 min** | **~3.5 hours** |

*Note: "Time to Unlock Tier" = time from fresh save to obtain the required ability. "Cumulative Total" = realistic time to collect all grubs up to and including that tier, accounting for backtracking and ability acquisition.*

**This is why "collect all 46 grubs" is a 3.5-hour task, not a 2-hour task** — you must first obtain Mantis Claw, Crystal Heart, Isma's Tear, and Shade Cloak before you can even reach all of them.

This breakdown allows task generator to create valid "collect X grubs" tasks scoped to player progression.

#### 3.6 Side Content with Timing

| Side Content | Est. Time | Difficulty | Prerequisites | Rewards |
|--------------|-----------|------------|---------------|---------|
| [Quest/Activity Name] | XX min | 1-5 | [Requirements] | [What you get] |

#### 3.7 Achievements with Feasibility Notes

| Achievement | Description | Difficulty | Est. Time | Prerequisites | Missable? |
|-------------|-------------|------------|-----------|---------------|-----------|
| [Name] | [What to do] | 1-5 | XX min/hours | [What's needed] | Yes/No |

#### 3.8 DLC Content Inventory (MANDATORY)

| DLC Name | Price | Content Added | Affects Base Tasks? |
|----------|-------|---------------|---------------------|
| [Name] | Free / $X.XX | [Summary] | Yes/No |

**Mark every piece of content in the report as:**
- 🎮 Base Game
- 🆓 Free DLC
- 💰 Paid DLC

---

### FOR PvP / COMPETITIVE GAMES

#### 3.A Overall Timing Data

| Metric | Time | Source |
|--------|------|--------|
| Tutorial completion | X min | HowLongToBeat / estimate |
| Unlock all characters (if applicable) | X hours | Research |
| Reach competitive readiness | X hours | Community estimates |
| Complete all achievements | X hours | Trophy guides |

#### 3.B Roster with Unlock Requirements

| Character | Role | Unlock Method | Unlock Time | Difficulty to Play |
|-----------|------|---------------|-------------|-------------------|
| [Name] | [Role] | Free / Unlock / Purchase | X min/hours | 1-5 |

**Difficulty to Play** = how hard is this character to use effectively (1 = beginner-friendly, 5 = high skill ceiling)

#### 3.C Maps with Game Mode Support

| Map | Modes | Size | Time per Match | In Rotation? |
|-----|-------|------|----------------|--------------|
| [Name] | [List] | S/M/L | X min | Yes/No |

#### 3.D Achievements with Time/Difficulty

| Achievement | Description | Difficulty | Est. Time | Prerequisites |
|-------------|-------------|------------|-----------|---------------|
| [Name] | [What to do] | 1-5 | XX min/hours | [Requirements] |

---

### FOR ROGUELIKE / SURVIVORS-LIKE GAMES

Roguelikes require a fundamentally different approach to timing. Progress is measured in **runs** (each 10-30 min), not chapters. Players are **expected to fail runs** — this is part of the design. Meta-progression accumulates across all runs (win or lose).

#### 3.R1 Overall Timing Data

| Metric | Time | Source |
|--------|------|--------|
| Single Run Duration | X min | Base game timer |
| First Successful Run | X min (Y runs) | Community estimates |
| All Characters Unlocked | X hours | Research |
| 100% Achievements | X hours | Steam / HowLongToBeat |
| Speedrun (Any%) | X min | speedrun.com |

**Include expected number of failed runs** in "First Successful Run" estimate.

#### 3.R2 Time Estimation for Roguelikes

**CRITICAL:** Roguelike time estimates must account for **failed runs**.

Example calculation for "First Forest T1 Clear":
```
Run 1: Die at 5 minutes (learning) → 5 min
Run 2: Die at 8 minutes (better) → 13 min total
Run 3: Almost clear, die to boss → 23 min total
Run 4: Clear successfully → 30 min total

"First Forest T1 Clear" = 30 min (includes ~3 failed runs)
```

When estimating cumulative times:
- **Include failed runs** (expect 2-4 failures per new tier/difficulty)
- **Include learning time** (first clears take longer than repeat clears)
- **Account for RNG variance** (some runs get bad item/upgrade luck)
- **Meta-unlocks speed up later content** (better tomes, characters, items)

#### 3.R3 Character Unlock Tiers

Instead of area-based progression, roguelikes use **character unlocks** as primary milestones:

| Unlock Tier | Characters | Time to Unlock | Requirements |
|-------------|------------|----------------|--------------|
| Starting | [Names] | 0 min | None |
| Early (1-2 hours) | [Names] | 60-120 min | Basic challenges, kill counts |
| Mid (2-5 hours) | [Names] | 120-300 min | Harder challenges, rare items |
| Late (5-10 hours) | [Names] | 300-600 min | Tier clears, specific combos |
| Grind (10+ hours) | [Names] | 600+ min | Large kill counts, many quests |

For each character, document:

| Character | Weapon | Unlock Requirement | Est. Time | Difficulty to Play |
|-----------|--------|-------------------|-----------|-------------------|
| [Name] | [Weapon] | [Specific requirement] | XX min | 1-5 |

#### 3.R4 Maps/Stages/Biomes with Tier Progression

| Map | Tier | Difficulty | Est. Time to Clear | Prerequisites | Final Boss |
|-----|------|------------|-------------------|---------------|------------|
| [Name] | T1 | 2 | XX min | None | [Boss] |
| [Name] | T2 | 3 | XX min | T1 clear | [Boss] |
| [Name] | T3 | 4-5 | XX min | T2 clear | [Final Boss] |

*Times are cumulative from fresh save, including expected failed runs.*

#### 3.R5 Meta-Progression Systems

Document all permanent upgrades that persist across runs:

| System | Examples | Impact on Runs |
|--------|----------|----------------|
| Currency (Silver, Cells, etc.) | Character unlocks, starting bonuses | High |
| Permanent Upgrades | Damage +%, HP +%, new abilities | High |
| Unlockable Items/Weapons | Expand item pool | Medium |
| Achievements/Quests | Unlock characters, cosmetics | Medium |

#### 3.R6 Key Item Synergies (Meta Builds)

Roguelikes often have "meta" builds that dramatically affect difficulty:

| Synergy Name | Items Required | Effect | Difficulty to Assemble |
|--------------|----------------|--------|----------------------|
| [Name] | [Item list] | [Description] | 1-5 |

#### 3.R7 Achievements with Grind Assessment

| Achievement | Description | Difficulty | Est. Time | Grind Level |
|-------------|-------------|------------|-----------|-------------|
| [Name] | [What to do] | 1-5 | XX hours | Low/Medium/High/Extreme |

**Grind Level:**
- Low = natural gameplay
- Medium = some repetition required  
- High = significant time investment (5-10+ hours)
- Extreme = 15+ hours of focused grinding

---

## Phase 4 — Report Templates

Use the appropriate template based on game type. **New sections are marked with 🆕**.

### Report Template — Story-Driven Games

```markdown
# [Full Game Title] - Research Report

> **Platforms:** [list]
> **DLC Scope:** [Base game / + Free DLC names / + Paid DLC names]
> **Game Type:** Story-Driven
> **Report Date:** [today's date]
> **Series:** [Series name or "Standalone"]

---

## Overview
Brief 2-3 sentence summary: genre, core loop, critical reception.

---

## 🆕 Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| Main Story | X hours | HowLongToBeat |
| Main + Extras | X hours | HowLongToBeat |
| Completionist | X hours | HowLongToBeat |
| Speedrun (Any% Glitchless) | X min | speedrun.com |

---

## 🆕 Progression Dependency Graph

**Line notation:**
```
────────►  Solid = REQUIRED
─ ─ ─ ─►  Dashed = OPTIONAL  
· · · · ►  Dotted = SEQUENCE BREAK
```

```
[Visual representation of unlock chain]
[Show required path with solid lines]
[Branch to optional content with dashed lines]
[Note sequence break paths with dotted lines]
```

### Key Abilities and What They Unlock

| Ability/Item | How to Obtain | Unlocks | Required? |
|--------------|---------------|---------|-----------|
| [Name] | [Location/Boss] | [Areas, collectables, bosses now accessible] | Yes/No |

---

## 🆕 Sequence Breaks (Glitchless)

| Sequence Break | What It Skips | How to Execute | Difficulty | Time Saved |
|----------------|---------------|----------------|------------|------------|
| [Name] | [Content bypassed] | [Brief explanation] | 1-5 | XX min |

*Difficulty: 1=trivial, 2=easy, 3=moderate, 4=hard, 5=extreme (near frame-perfect)*

---

## Story Progression

### 🆕 Area/Chapter Breakdown with Timing

| Area/Chapter | Est. Time | Difficulty | Prerequisites | Key Content | Required? |
|--------------|-----------|------------|---------------|-------------|-----------|
| [Name] | XX min | 1-5 | [Requirements] | [Summary] | Yes/No |

*Note: Est. Time for required areas is cumulative and included in main story time. Optional areas are documented separately.*

### Story Summary
[Brief narrative overview - what happens, major beats]

### Endings
| Ending | Trigger | Difficulty to Achieve |
|--------|---------|----------------------|
| [Name] | [Requirements] | 1-5 |

---

## Bosses

### Required Story Bosses

*Times are cumulative from fresh save and included in main story progression.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| [Name] | [Area] | 1-5 | XX min | [Requirements] | [Drops] | 🎮/🆓/💰 |

### Optional Bosses

*Times are cumulative from fresh save but NOT included in main story time.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| [Name] | [Area] | 1-5 | XX min | [Requirements] | [Drops] | 🎮/🆓/💰 |

---

## 🆕 Collectables by Accessibility Tier

### [Collectable Type 1]

| Accessibility Tier | Count | Requirements | Time to Unlock | Time to Collect | Cumulative Total |
|--------------------|-------|--------------|----------------|-----------------|------------------|
| [Tier] | X | [Abilities needed] | X min | X min | X min |
| **Total** | **X** | All requirements | X min | X min | **X hours** |

*Cumulative Total = time from fresh save to collect all items in this tier, including prerequisite acquisition.*

### [Collectable Type 2]
[Repeat structure]

---

## Side Content

| Content | Est. Time | Difficulty | Prerequisites | Rewards | DLC |
|---------|-----------|------------|---------------|---------|-----|
| [Name] | XX min | 1-5 | [Requirements] | [Rewards] | 🎮/🆓/💰 |

---

## Achievements

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| [Name] | [Desc] | 1-5 | XX min | Yes/No | 🎮/🆓/💰 |

---

## 🆕 DLC Inventory

| DLC | Price | Key Content | Required for 100%? |
|-----|-------|-------------|-------------------|
| [Name] | Free/$X | [Summary] | Yes/No |

---

## 🆕 Task Generation Quick Reference

### Recommended Early-Game Tasks (0-2 hours in)
- [Specific achievable goals with timing]

### Recommended Mid-Game Tasks (2-6 hours in)
- [Specific achievable goals with timing]

### Recommended Late-Game Tasks (6+ hours in)
- [Specific achievable goals with timing]

### Content to Avoid for Tasks
- [Paid DLC content]
- [Missable content that's easy to lock out]
- [Content requiring 4+ hour prerequisites]

---

## Completionist Summary

| Category | Total | Accessible Early | Accessible Mid | Accessible Late | Missable? |
|----------|-------|------------------|----------------|-----------------|-----------|
| [Type] | X | X | X | X | Yes/No |

---

## Sources
- [Source name](URL)
```

---

### Report Template — Roguelike / Survivors-like Games

```markdown
# [Full Game Title] - Research Report

> **Platforms:** [list]
> **DLC Scope:** [Base game / + Free Updates]
> **Game Type:** Roguelike / Survivors-like
> **Report Date:** [today's date]
> **Series:** [Series name or "Standalone"]

---

## Overview
Brief 2-3 sentence summary: genre, core loop, critical reception.

**Key Gameplay Note:** This is a roguelike with short runs (~X minutes each). Progress comes from meta-progression (currency earned each run) rather than a linear story. Players are expected to do dozens to hundreds of runs.

---

## 🆕 Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| Single Run Duration | X min | Base game |
| First Successful Run | X min (~Y runs) | Community estimates |
| All Characters Unlocked | X hours | Research |
| 100% Achievements | X hours | Steam / HowLongToBeat |

**Note for Task Generation:** Progress is measured in runs and unlocks, not chapters.

---

## 🆕 Progression Dependency Graph

```
Fresh Install
    ↓
Starting Characters
    ↓
[Map/Stage] Tier 1 → Tier 2 → Tier 3 (Final Boss)
    ↓
[Next Map] unlocks via [requirement]
    ↓
PARALLEL: Silver/Currency → Character/Weapon/Upgrade Unlocks
```

### Key Unlock Gates

| Gate | Requirement | What It Unlocks | Est. Time |
|------|-------------|-----------------|-----------|
| [Gate] | [Requirement] | [Unlocks] | XX min |

---

## Core Gameplay Loop

[Describe the run structure: select character, spawn, combat, level up, boss, end]

### Key Timing Milestones Per Run

| Event | Time in Run | Notes |
|-------|-------------|-------|
| [Event] | X:XX mark | [Notes] |

---

## Maps/Stages/Biomes

### 🆕 Map Progression with Timing

| Map | Tier | Difficulty | Est. Time to Clear | Prerequisites | Final Boss |
|-----|------|------------|-------------------|---------------|------------|
| [Name] | T1 | 2 | XX min | None | [Boss] |

*Times are cumulative from fresh save, including failed runs and learning time.*

---

## Characters

### 🆕 Character Unlock Tiers

| Tier | Characters | Time to Unlock | Requirements |
|------|------------|----------------|--------------|
| Starting | [Names] | 0 min | None |
| Early (1-2 hr) | [Names] | 60-120 min | [Requirements] |
| Mid (2-5 hr) | [Names] | 120-300 min | [Requirements] |
| Late (5-10 hr) | [Names] | 300-600 min | [Requirements] |
| Grind (10+ hr) | [Names] | 600+ min | [Requirements] |

### Complete Character List

| Character | Weapon | Unlock Requirement | Est. Time | Difficulty |
|-----------|--------|-------------------|-----------|------------|
| [Name] | [Weapon] | [Requirement] | XX min | 1-5 |

---

## Items and Meta-Progression

### Item Categories

| Category | Examples | Est. Time to Unlock All |
|----------|----------|------------------------|
| [Type] | [Examples] | XX min |

### Key Synergies (Meta Builds)

| Synergy | Items | Effect | Difficulty to Assemble |
|---------|-------|--------|----------------------|
| [Name] | [Items] | [Effect] | 1-5 |

---

## Achievements

| Achievement | Description | Difficulty | Est. Time | Grind Level |
|-------------|-------------|------------|-----------|-------------|
| [Name] | [Desc] | 1-5 | XX hours | Low/Med/High |

---

## 🆕 Task Generation Quick Reference

### Recommended Early-Game Tasks (0-2 hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| [Task] | [End point] | XX min | X | [Notes] |

### Recommended Mid-Game Tasks (2-5 hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| [Task] | [End point] | XX min | X | [Notes] |

### Recommended Late-Game Tasks (5+ hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| [Task] | [End point] | XX min | X | [Notes] |

### Content to Avoid for Short Tasks
- [Extreme grind unlocks - 10+ hours]
- [Post-100% completion content]
- [Leaderboard/endless mode scores]

---

## 🆕 Roguelike-Specific Notes for Task Generation

### How Progress Works
1. Each run is X minutes (timer-based)
2. Players WILL fail runs — expected and part of design
3. Currency accumulates across ALL runs (win or lose)
4. Unlocks are permanent — progress is never lost
5. Skill + meta-unlocks both matter

### Why Time Estimates Include Failed Runs
A "30 min to first clear" means:
- Run 1: Die early (X min)
- Run 2: Die later (X min total)
- Run 3: Clear successfully (30 min total)

This is normal roguelike progression.

---

## Completionist Summary

| Category | Total | Early (0-2hr) | Mid (2-5hr) | Late (5hr+) | Missable? |
|----------|-------|---------------|-------------|-------------|-----------|
| Characters | X | X | X | X | No |
| Maps | X | X | X | X | No |
| Achievements | X | X | X | X | No |

---

## Sources
- [Source name](URL)
```

---

## Phase 5 — Quality Check

Before saving, verify:

### Standard Checks
- [ ] Game type was correctly identified and the matching template used
- [ ] Boss counts cross-referenced across at least 2 sources
- [ ] Collectable totals confirmed (frequently wrong in single sources)
- [ ] Missable content clearly flagged
- [ ] Sources section lists every URL consulted

### 🆕 Task-Readiness Checks (CRITICAL)
- [ ] **HowLongToBeat data included** — main story, completionist times documented
- [ ] **All times are cumulative from fresh save** — no "10 min to beat this boss" without prerequisite time included
- [ ] **Every area has a time estimate** — no area listed without a minute estimate (e.g., 45 min)
- [ ] **Every boss has difficulty + cumulative time** — no boss without both ratings
- [ ] **Dependency graph is complete** — can trace path from game start to any content
- [ ] **Collectables have accessibility tiers with cumulative times** — not just totals, but breakdowns including time to acquire required abilities
- [ ] **All content tagged for DLC status** — 🎮 base / 🆓 free / 💰 paid on everything
- [ ] **Prerequisites listed for everything** — nothing listed without "what do you need first"
- [ ] **Task Generation Quick Reference filled out** — specific recommendations at each stage

### 🆕 Required vs Optional Checks (Story-Driven Games)
- [ ] **Every boss classified as Required or Optional** — no ambiguity
- [ ] **Every area classified as Required or Optional** — no ambiguity
- [ ] **Story progression times ONLY include required content** — optional bosses/areas excluded from cumulative story time
- [ ] **Optional content documented separately** — still has cumulative times, but clearly marked as not part of main story
- [ ] **Dependency graph uses correct notation** — solid=required, dashed=optional, dotted=sequence break

### 🆕 Sequence Break Checks (Story-Driven Games)
- [ ] **Glitchless sequence breaks documented** — searched for skips, early items, alternate routes
- [ ] **Each sequence break has difficulty rating (1-5)** — from trivial to near-frame-perfect
- [ ] **Each sequence break lists what it skips** — clear on what content is bypassed
- [ ] **Each sequence break lists time saved** — helps task generator assess value
- [ ] **Only glitchless breaks included** — no wall clips, OOB, memory manipulation

### 🆕 Roguelike-Specific Checks (if applicable)
- [ ] **Single run duration documented** — how long is one run?
- [ ] **Failed runs included in time estimates** — "first clear" includes expected failures
- [ ] **Character unlock tiers complete** — all characters categorized by unlock time
- [ ] **Meta-progression systems documented** — currencies, permanent upgrades, unlock pools
- [ ] **Grind-heavy content flagged** — anything requiring 10+ hours marked clearly
- [ ] **Run-based progression explained** — task generator understands this isn't a linear game

### If Any Check Fails
Go back and research more. A report missing timing data or dependency info is **not ready for task generation**.

---

## Phase 6 — Output

Save the completed report to `/mnt/user-data/outputs/[Game Title].md` and present it to the user
using the `present_files` tool with a summary including:

- Total playtime (main story / completionist)
- Boss count with difficulty spread (e.g., "12 bosses, difficulty 2-5")
- Collectable categories with early-accessible counts
- Number of tasks recommended at each progression stage

**If the game belongs to a series:** Complete and present sibling game reports as well.

---

## Appendix: Common Research Pitfalls

| Pitfall | How to Avoid |
|---------|--------------|
| **Time estimates not cumulative** | ALWAYS calculate from fresh save. "Mantis Lords: 5 min" is wrong; "Mantis Lords: 75 min" (including all prerequisites) is correct. |
| "There are 46 grubs" with no accessibility info | Always break down by when they're accessible, with cumulative times |
| Boss listed without difficulty | Always rate 1-5 and estimate cumulative time from fresh save |
| Area listed without prerequisites | Always state what abilities/progress needed and cumulative time |
| Time estimates too vague ("a while") | Use specific minute values (e.g., 45 min) |
| DLC content mixed with base game | Tag every item with 🎮/🆓/💰 |
| Missing HowLongToBeat data | This is mandatory — always search for it |
| Dependency chain unclear | Draw out the unlock graph before writing |
| Collectable time ignores ability acquisition | "Collect all grubs: 2 hours" is wrong if getting required abilities takes 3 hours first |

### Required vs Optional Pitfalls

| Pitfall | How to Avoid |
|---------|--------------|
| **Including optional content in story time** | Story progression time = ONLY required content. Mantis Lords is optional in Hollow Knight, so its time shouldn't be in the main story total. |
| Ambiguous required/optional status | Research whether content blocks story progression. "Can you beat the game without fighting this boss?" |
| Optional boss time included in area time | If area contains optional boss, only required traversal is in story time. Document boss separately. |
| Not documenting optional content at all | Optional content still needs full documentation (cumulative time, difficulty) — just clearly marked as optional |

### Sequence Break Pitfalls

| Pitfall | How to Avoid |
|---------|--------------|
| **Including glitched sequence breaks** | Only document glitchless skips. No wall clips, OOB, memory manipulation. |
| Missing difficulty rating | Every sequence break needs 1-5 difficulty. "Shade Skip" alone is useless; "Shade Skip (difficulty 4)" is useful. |
| Not explaining execution | Brief explanation of how to perform the break. Task generator needs to assess feasibility. |
| Forgetting to note time saved | "Skip Mantis Claw" means nothing without "saves 30 min" |
| Confusing intended alternate paths with sequence breaks | If the game clearly intends multiple routes, those aren't sequence breaks — they're just options |

### Roguelike-Specific Pitfalls

| Pitfall | How to Avoid |
|---------|--------------|
| **Ignoring failed runs in time estimates** | "First Forest T1 clear: 10 min" is wrong — include expected 2-3 failed runs. Correct: "30 min (includes learning)" |
| Treating roguelikes like linear games | Don't list "chapters" — use character unlock tiers, map/tier progression |
| Missing meta-progression documentation | Always document: currencies, permanent unlocks, what persists across runs |
| Understating grind requirements | "Unlock Ogre" sounds easy but requires 15,000 goblin kills (10+ hours). Flag these clearly |
| Not explaining run-based progression | Task generator needs to understand runs are short, failure is expected, progress is cumulative |
| Listing character unlocks without weapons | Always include what weapon each character uses — this affects gameplay significantly |

---

## Appendix: Difficulty Calibration Examples

To ensure consistent difficulty ratings across games:

### Story-Driven Games

| Rating | Boss Examples | Area Examples | Collectable Examples |
|--------|---------------|---------------|---------------------|
| 1 | Tutorial boss, King Bob-omb | Starting area, hub world | Visible, no platforming |
| 2 | False Knight, early Zelda bosses | First dungeon, Greenpath | Light platforming |
| 3 | Mantis Lords, mid-game Souls bosses | Crystal Peak, Water Temple | Hidden, moderate skill |
| 4 | Soul Master, Ganondorf | Deepnest, Sen's Fortress | Requires specific abilities |
| 5 | Nightmare King Grimm, Malenia | White Palace, Pantheons | Extreme precision/skill |

### Roguelike Games

| Rating | Run/Clear Examples | Character Examples | Achievement Examples |
|--------|-------------------|-------------------|---------------------|
| 1 | First run survival (any duration) | Starting characters | Natural gameplay unlocks |
| 2 | Tier 1 clear, basic challenges | Early unlock characters | Kill count achievements |
| 3 | Tier 2 clear, moderate challenges | Mid-game unlocks requiring specific combos | Challenge completions |
| 4 | Tier 3 clear, hard challenges | Late unlocks requiring rare items/combos | Restricted run achievements |
| 5 | Final boss, extreme challenges | Grind-heavy unlocks (10+ hours) | Leaderboard scores, 100% completion |

### Sequence Break Difficulty

| Rating | Meaning | Examples |
|--------|---------|----------|
| 1 | Trivial | Walking around an enemy, taking an obvious alternate path |
| 2 | Easy | Simple platforming trick, using an item in a slightly unintended way |
| 3 | Moderate | Precise jumps, damage boosting, specific ability combos |
| 4 | Hard | Frame-tight execution, obscure mechanics, multiple precise inputs |
| 5 | Extreme | Near-frame-perfect, extensive practice required, tournament-level execution |

**Sequence break examples by difficulty:**
- **1 (Trivial):** BotW — glide past enemies to reach areas "early"
- **2 (Easy):** BotW — campfire stamina restore for early Master Sword
- **3 (Moderate):** Hollow Knight — pogo off enemies to reach ledges early
- **4 (Hard):** Hollow Knight — Shade Skip to City of Tears without Mantis Claw
- **5 (Extreme):** Hollow Knight — Basin Skip requiring frame-perfect pogo chain

Use these as reference points when rating unfamiliar content.
