# Super Mario 64 - Research Report

> **Platforms:** Nintendo 64 (1996); Nintendo DS (2004 remake); Nintendo Switch (via Super Mario 3D All-Stars, 2020)
> **DLC Scope:** 🎮 Base game (no DLC; DS remake is a separate release, not DLC)
> **Game Type:** Story-Driven / 3D Platformer / Collectathon
> **Report Date:** 2026-03-02
> **Series:** Super Mario

---

## Overview

Super Mario 64 is a 3D platformer developed and published by Nintendo, released June 1996 in Japan (September 1996 in North America). Directed by Shigeru Miyamoto, it is the first 3D mainline Mario game and one of the most influential video games ever made. Princess Peach is captured by Bowser, who has scattered Power Stars throughout her castle. Mario must collect enough Stars to unlock new worlds and confront Bowser. It established conventions for 3D platformers that remain the genre standard. Super Mario 64 is considered one of the greatest video games of all time with over 11 million copies sold on N64 alone.

---

## 🆕 Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| Main Story (70 Stars) | 12-13 hours | HowLongToBeat |
| Completionist (120 Stars) | 19-20 hours | HowLongToBeat |
| Skilled Playthrough (70 Stars) | 6-8 hours | Estimated |
| Skilled 100% (120 Stars) | 10-13 hours | Estimated |
| Skilled Playthrough (16 Star, BLJ) | 1.5-2.5 hours | Estimated |
| Speedrun (0 Star) | ~6:30 | Speedrun.com |
| Speedrun (1 Star) | ~6:58 | Speedrun.com (Suigi) |
| Speedrun (16 Star) | ~14:59 | Speedrun.com |
| Speedrun (70 Star, Glitchless) | ~46:27 | Speedrun.com (Suigi) |
| Speedrun (120 Star) | ~1:35:28 | Speedrun.com (Suigi) |

**Note for Task Generation:** A skilled, non-speedrunning player familiar with the game can beat Bowser with 70 Stars in about 6-8 hours and collect all 120 Stars in about 10-13 hours. The 70-Star category is treated as the standard minimum completion. With BLJ technique (N64/VC/EMU only), a skilled player can complete the game with as few as 16 Stars in roughly 1.5-2.5 hours, opening up significantly shorter task windows. All in-report time estimates are cumulative from a fresh save, assuming skilled-but-not-speedrunning play.
---

## 🆕 Progression Dependency Graph

## 🆕 Progression Dependency Graph

**Line notation:**
```
────────►  Solid = REQUIRED (must complete to progress)
─ ─ ─ ─►  Dashed = OPTIONAL (can skip entirely)
· · · · ►  Dotted = SEQUENCE BREAK (glitchless skip)
```
```
Game Start (Castle Exterior) (~0 min)
    │
    ▼
Castle Main Floor — Courses 1-4 accessible immediately 🎮
    │
    ├──────► Bob-omb Battlefield (Course 1) ─► First Stars [REQUIRED]
    │        Stars needed to unlock subsequent doors
    │
    ├──────► Whomp's Fortress (Course 2) [REQUIRED for stars]
    │
    ├──────► Jolly Roger Bay (Course 3)
    │
    ├──────► Cool, Cool Mountain (Course 4)
    │
    ├ ─ ─ ─► Princess's Secret Slide [OPTIONAL — 2 secret stars]
    │
    ├ ─ ─ ─► Tower of the Wing Cap [OPTIONAL — unlocks Wing Cap + 1 star]
    │        Requires 10 Stars to trigger castle light beam
    │
    ▼
8 Stars collected ─────────────────────────────────────────── Star Door 1
    │
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │ BLJ through Star Door 1 staircase [SEQUENCE BREAK — N64/VC/EMU]
    │ Skips 8-star requirement entirely
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │
    ├──────► Big Boo's Haunt (Course 5) [REQUIRED for stars]
    │
    ▼
Bowser in the Dark World (~2 hrs cumulative / ~15 min via BLJ) 🎮
    │
    ├──────► Bowser 1 ────────► Basement Key [REQUIRED]
    │
    ▼
Castle Basement — Courses 6-9 accessible 🎮
    │
    ├──────► Hazy Maze Cave (Course 6)
    │        └ ─ ─ ─► Cavern of the Metal Cap [OPTIONAL — unlocks Metal Cap + 1 star]
    │
    ├──────► Lethal Lava Land (Course 7)
    │
    ├──────► Shifting Sand Land (Course 8)
    │
    ├──────► Dire, Dire Docks (Course 9)
    │
    ├ ─ ─ ─► Vanish Cap under the Moat [OPTIONAL — unlocks Vanish Cap + 1 star]
    │
    ├ ─ ─ ─► Aquarium Secret Star [OPTIONAL — 1 star]
    │
    ▼
30 Stars collected ─────────────────────────────────────── Star Door 2 (Dire Docks)
    │
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │ BLJ past DDD wall [SEQUENCE BREAK — N64/VC/EMU]
    │ Skip 30-star requirement; access Fire Sea without entering DDD
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │
    ▼
Bowser in the Fire Sea (~4 hrs cumulative / ~30 min via BLJ) 🎮
    │
    ├──────► Bowser 2 ────────► Upper Floor Key [REQUIRED]
    │
    ▼
Castle Upper Floor — Courses 10-15 accessible 🎮
    │
    ├──────► Snowman's Land (Course 10)
    │
    ├──────► Wet-Dry World (Course 11)
    │
    ├──────► Tall, Tall Mountain (Course 12)
    │
    ├──────► Tiny-Huge Island (Course 13)
    │
    ├──────► Tick Tock Clock (Course 14)
    │
    ├──────► Rainbow Ride (Course 15)
    │
    ├ ─ ─ ─► Castle Secret Stars (scattered) [OPTIONAL]
    │
    ▼
50 Stars collected ─────────────────────────────────────── Star Door 3 (3rd Floor)
    │
    ▼
70 Stars collected ─────────────────────────────────────── Endless Staircase Bypass
    │
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │ BLJ up Endless Staircase [SEQUENCE BREAK — N64/VC/EMU]
    │ Skip 70-star requirement; access Bowser in the Sky with ANY star count
    │ Most significant sequence break in the game
    │ · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·
    │
    ▼
Bowser in the Sky (~6-8 hrs cumulative / ~1.5-2.5 hrs via 16-star BLJ) 🎮
    │
    ├──────► Bowser 3 (Final Boss) ────────► Game Complete [REQUIRED]
    │
    ▼
[🏁 GAME COMPLETE — Peach Rescued]

POST-GAME:
120 Stars collected ─ ─ ─ ─► Yoshi on Roof [OPTIONAL — 100 lives + message]
```

### Key Progression Gates

| Gate | Requirement | What It Unlocks | Est. Time (Cumulative) | BLJ Bypass? |
|------|-------------|-----------------|------------------------|-------------|
| Star Door 1 🎮 | 8 Stars | Big Boo's Haunt, Dark World access | 1 hr | ✅ Yes (N64/VC/EMU) |
| Bowser 1 (Dark World) 🎮 | Reach + defeat Bowser | Basement (Courses 6-9) | 2 hr / 15 min via BLJ | N/A (boss still required) |
| Star Door 2 / DDD 🎮 | 30 Stars | Dire, Dire Docks → Fire Sea | 3.5 hr | ✅ Yes — BLJ past DDD wall |
| Bowser 2 (Fire Sea) 🎮 | Reach + defeat Bowser | Upper floors (Courses 10-15) | 4 hr / 30 min via BLJ | N/A (boss still required) |
| Star Door 3 🎮 | 50 Stars | 3rd floor access | 5.5 hr | ✅ Yes (N64/VC/EMU) |
| Endless Staircase 🎮 | 70 Stars | Bowser in the Sky (final) | 6-8 hr / 1.5-2.5 hr via BLJ | ✅ Yes — primary BLJ skip |
| Yoshi Roof 🎮 | 120 Stars | Yoshi appears on castle roof | 10-13 hr | ❌ No (star count hard-coded) |
---

## Story

### Setup
Bowser invades Princess Peach's castle, steals the Power Stars, and traps Peach. Mario enters the castle and discovers that each painting on the castle walls leads to a different world where Stars are hidden. Mario must collect Stars to unlock new wings of the castle, reach Bowser in each of his three lairs, and ultimately free Peach.

### Ending
After defeating Bowser for the final time (minimum 70 Stars required), Peach is freed. She bakes a cake for Mario as a reward. Credits roll.

---

## Worlds and Stars

### Castle Worlds (15 Main Courses) 🎮

| # | World | Stars | Floor | Star Door Req | Key Power-Ups |
|---|-------|-------|-------|---------------|---------------|
| 1 | Bob-omb Battlefield | 7 | Main | 0 | None |
| 2 | Whomp's Fortress | 7 | Main | 0 | None |
| 3 | Jolly Roger Bay | 7 | Main | 3 | None |
| 4 | Cool, Cool Mountain | 7 | Main | 3 | None |
| 5 | Big Boo's Haunt | 7 | Main | 8 (Star Door) | None |
| 6 | Hazy Maze Cave | 7 | Basement | Bowser 1 Key | Metal Cap |
| 7 | Lethal Lava Land | 7 | Basement | Bowser 1 Key | None |
| 8 | Shifting Sand Land | 7 | Basement | Bowser 1 Key | Wing Cap |
| 9 | Dire, Dire Docks | 7 | Basement | 30 Stars | None |
| 10 | Snowman's Land | 7 | Upper | Bowser 2 Key | None |
| 11 | Wet-Dry World | 7 | Upper | Bowser 2 Key | None |
| 12 | Tall, Tall Mountain | 7 | Upper | Bowser 2 Key | None |
| 13 | Tiny-Huge Island | 7 | Upper | Bowser 2 Key | Vanish Cap |
| 14 | Tick Tock Clock | 7 | Upper | Bowser 2 Key | None |
| 15 | Rainbow Ride | 7 | Upper | Bowser 2 Key | None |

### Secret / Cap Courses (3) 🎮

| Course | Stars | Unlock Condition | Notes |
|--------|-------|------------------|-------|
| Tower of the Wing Cap | 1 | 10 Stars (light beam in lobby) | Unlocks Wing Cap |
| Cavern of the Metal Cap | 1 | Access Hazy Maze Cave | Unlocks Metal Cap |
| Vanish Cap under the Moat | 1 | Drain the moat (basement) | Unlocks Vanish Cap |

### Bonus / Secret Areas 🎮

| Area | Stars | Notes |
|------|-------|-------|
| The Princess's Secret Slide | 2 | Slide course under the castle (1 for clear, 1 for speed) |
| Aquarium in the Basement | 1 | Collect 8 Red Coins in fish tank |
| Castle Secret Stars | ~4 | MIPS rabbits (15 and 50 stars), Toad gifts, etc. |

### Bowser Stages (3) 🎮

| Stage | Reward | Star Door Req | Notes |
|-------|--------|---------------|-------|
| Bowser in the Dark World | Basement Key | 8 Stars | Unlocks basement |
| Bowser in the Fire Sea | Upper Floor Key | 30 Stars (via Dire Docks) | Unlocks upper floors |
| Bowser in the Sky | Game Completion | 70 Stars | Final stage |

---

## Stars Summary 🎮

| Source | Count |
|--------|-------|
| Main courses (15 × 7) | 105 |
| Secret/Cap courses (3 × 1) | 3 |
| Bowser stages (Red Coin stars) | 3 |
| Castle secret stars (scattered) | 9 |
| **Total Collectible Stars** | **120** |

**Required to beat game:** 70 Stars (to access Bowser in the Sky)
**100% Completion:** Collect all 120 Stars

---

## Star Missions (Per Course) 🎮

Each of the 15 main courses has 6 named star missions + 1 hidden "100 Coin Star":

Example (Bob-omb Battlefield):
1. Big Bob-omb on the Summit
2. Footrace with Koopa the Quick
3. Shoot to the Island in the Sky
4. Find the 8 Red Coins
5. Mario Wings to the Sky
6. Behind Chain Chomp's Gate
7. [100 Coin Star] Collect 100 coins in the level

This structure repeats for all 15 courses (6 named missions + 1 coin star = 7 per course).

---

## Power-Ups (Caps) 🎮

| Cap | Effect | Location | Unlock Requirement |
|-----|--------|----------|--------------------|
| Wing Cap (Red) | Fly when triple-jumping; soar freely | Tower of the Wing Cap | 10 Stars (light beam) |
| Metal Cap (Green) | Become metal; walk underwater; resist damage | Cavern of the Metal Cap | Access Hazy Maze Cave |
| Vanish Cap (Blue) | Semi-invisible; pass through certain objects | Vanish Cap under the Moat | Drain the moat (basement) |

---

## Bosses

### Required Story Bosses 🎮

*Times are cumulative from fresh save, skilled-but-not-speedrunning play.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| Bowser 1 | Bowser in the Dark World | 2 | 2 hr | 8 Stars | Basement Key | 🎮 |
| Bowser 2 | Bowser in the Fire Sea | 3 | 4 hr | 30 Stars, Bowser 1 Key | Upper Floor Key | 🎮 |
| Bowser 3 (Final) | Bowser in the Sky | 4 | 6-8 hr | 70 Stars, Bowser 2 Key | Game Complete | 🎮 |

### Course Bosses (Star Rewards) 🎮

*Times are estimated cumulative from fresh save to natural encounter during world exploration.*

| Boss | Course | Difficulty | Est. Time | Notes | DLC |
|------|--------|------------|-----------|-------|-----|
| King Bob-omb | Bob-omb Battlefield | 1 | 15 min | Throw him 3 times; first star | 🎮 |
| Whomp King | Whomp's Fortress | 1 | 30 min | Ground pound his back; 3 hits | 🎮 |
| Big Boo | Big Boo's Haunt | 2 | 1.5 hr | Ground pound; 3 tail whips; multiple encounters | 🎮 |
| Big Bully / Chill Bully | Lethal Lava Land / Snowman's Land | 2 | 3 hr / 5 hr | Knock off platform into lava/abyss | 🎮 |
| Eyerok | Shifting Sand Land | 3 | 3.5 hr | Hit each eye; inside pyramid | 🎮 |
| Wiggler | Tiny-Huge Island | 2 | 5.5 hr | Stomp 3 times; requires flooding | 🎮 |

### Boss Difficulty Ratings 🎮

| Rating | Description | Example |
|--------|-------------|---------|
| 1 | Tutorial-level; nearly impossible to die | King Bob-omb, Whomp King |
| 2 | Low threat; may take 1-2 tries first time | Big Boo, Big Bully, Wiggler |
| 3 | Moderate; platforming + combat together | Eyerok, Bowser 2 |
| 4 | Challenging arena; tight timing; penalty for failure | Bowser 3 (Final) |

---

## 🆕 Collectables by Accessibility Tier

### Power Stars (120 Total) 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Main Floor (Courses 1-5) | 35 | None / 8 Stars for Boo's Haunt | 0 min | 2.5 hr | 2.5 hr |
| Cap Courses + Secrets (Main Floor) | ~6 | 10 Stars (Wing Cap), exploration | 1 hr | 45 min | 3.25 hr |
| Basement (Courses 6-9) | 28 | Bowser 1 Key | 2 hr | 2.5 hr | 5.5 hr |
| Basement Secrets (Metal/Vanish Caps) | ~3 | Basement access + exploration | 2 hr | 30 min | 6 hr |
| Upper Floor (Courses 10-15) | 42 | Bowser 2 Key | 4 hr | 4 hr | 10 hr |
| Castle Secret Stars (MIPS, Toads, etc.) | ~6 | Various star thresholds (15-50) | Varies | 30 min | ~10.5 hr |
| **All 120 Stars** | **120** | 70 Stars minimum (Bowser 3 not required for stars) | **4 hr** | **~10 hr** | **~10-13 hr** |

**100 Coin Stars (15 total, one per course):**
These are the most time-consuming stars per course. A skilled player should budget 5-10 minutes per course for the 100 Coin Star. Some courses (Rainbow Ride, Tick Tock Clock) are significantly harder due to low coin density.

**BLJ Accessibility Note (N64/VC/EMU only):**
With BLJ, the tier structure above shifts significantly. Upper Floor courses (normally requiring Bowser 2 Key at ~4 hrs) become accessible within ~30 minutes from a fresh save. This means all 120 Stars are *technically* accessible within the first hour of play for a BLJ-capable player, though collecting them all still takes 10-13 hours of actual gameplay. For task generation, BLJ primarily changes *when* content becomes reachable, not how long it takes to complete once there.

### Power-Up Caps (3 Total) 🎮

| Cap | Requirements | Time to Unlock | Notes |
|-----|-------------|----------------|-------|
| Wing Cap | 10 Stars → castle lobby light beam | 1 hr | Needed for several stars across multiple courses |
| Metal Cap | Basement access → Hazy Maze Cave | 2.5 hr | Needed for underwater stars |
| Vanish Cap | Basement access → drain the moat | 2.5 hr | Needed for wall-pass stars |

---

## 🆕 Sequence Breaks (Glitchless)

Super Mario 64 has limited glitchless sequence breaks because star collection is flexible — the game does not dictate *which* stars to collect, only *how many*. The Backwards Long Jump (BLJ) is the most significant technique, allowing players to bypass star-gated staircases.

| Strategy | What It Skips | How to Execute | Difficulty | Time Saved |
|----------|---------------|----------------|------------|------------|
| **Backwards Long Jump (Endless Staircase)** | 70-star requirement for final Bowser | Face away from the staircase, repeatedly input long jumps backwards to build infinite speed; clip through the endless staircase to reach Bowser in the Sky | 4 | 4-6 hr (can reach final Bowser with as few as 0-16 Stars) |
| **Backwards Long Jump (Star Doors)** | Star door thresholds (8, 30, 50) | Same BLJ technique on staircases near star doors to clip past them without meeting star requirements | 3 | 1-3 hr per door skipped |
| **Backwards Long Jump (DDD skip)** | 30-star Dire, Dire Docks entrance | BLJ past the wall in the basement to access Bowser in the Fire Sea without entering Dire Docks or having 30 Stars | 4 | 1-2 hr |
| **Optimal star routing** | Difficult or slow stars | Collect the 70 easiest stars from early courses, skip hard stars entirely | 1 | 2-4 hr vs. 120-star playthrough |
| **Skip all Cap switches** | Cap switch courses | Caps are never required for 70-star completion; skip Wing/Metal/Vanish entirely | 1 | 30-45 min |
| **Ignore upper floor hard courses** | Tick Tock Clock, Rainbow Ride | Collect enough stars from Courses 10-13 to hit 70; skip Courses 14-15 | 1 | 1-2 hr |
| **Early Big Boo's Haunt** | Normal star collection order | With exactly 8 Stars, immediately enter Boo's Haunt for 7 more stars | 1 | Faster star accumulation |
| **MIPS rabbit early** | Later star collection | Catch MIPS at 15 Stars for an easy secret star | 1 | 5 min |

> **Note on BLJ:** The Backwards Long Jump exploits the game's speed accumulation on stairs — it is an intended movement mechanic used in an unintended way, but requires no external tools or memory manipulation. BLJ is **patched in the 3D All-Stars Switch version**, so these sequence breaks only apply to the original N64 release, Virtual Console, and emulated versions. The 16-Star speedrun category is the most common route using BLJ (skip Endless Staircase + skip DDD), and serves as a useful benchmark for task generation involving BLJ-capable players.
---

## Side Content 🎮

| Content | Est. Time | Difficulty | Prerequisites | Rewards | DLC |
|---------|-----------|------------|---------------|---------|-----|
| Princess's Secret Slide (2 stars) | 15 min | 1 | Castle Main Floor | 2 Stars | 🎮 |
| Aquarium Red Coins | 10 min | 1 | Basement access | 1 Star | 🎮 |
| MIPS Rabbit (2 catches) | 10 min | 1 | 15 Stars, then 50 Stars | 2 Stars | 🎮 |
| Toad Gift Stars (3 total) | 10 min | 1 | Various floors | 3 Stars | 🎮 |
| Wing Cap Tower | 5 min | 2 | 10 Stars | 1 Star + Wing Cap unlock | 🎮 |
| Metal Cap Cavern | 10 min | 2 | Hazy Maze Cave access | 1 Star + Metal Cap unlock | 🎮 |
| Vanish Cap Moat | 10 min | 2 | Drain moat (basement) | 1 Star + Vanish Cap unlock | 🎮 |
| All 15 100-Coin Stars | 2-3 hr | 3-4 | Per-course coin mastery | 15 Stars | 🎮 |
| Yoshi on Roof | 5 min | 1 | All 120 Stars | 100 Lives + message | 🎮 |

---

## Notable Mechanics

### Movement 🎮
- Walk, run, triple jump, long jump, backflip, side somersault, wall kick
- Swimming in water areas
- Slide on slopes
- Wing Cap flight
- Mario's movement set established the template for 3D platformers

### Camera System 🎮
- Lakitu (Mario's cameraman) follows and can be manually adjusted
- First 3D game to use a dynamic camera system
- Some camera angles are fixed and cannot be changed

---

## DS Remake: Super Mario 64 DS (2004) 🎮

| Feature | Change |
|---------|--------|
| Playable characters | Yoshi, Mario, Luigi, Wario (not just Mario) |
| Star count | 150 (30 new stars added) |
| Mini-games | 30+ mini-games added |
| Touch screen | Used for some interactions |
| Graphical update | Improved textures |

> **Note:** Super Mario 64 DS is a separate product, not DLC. All tasks and research in this report target the original N64 version (also playable via 3D All-Stars on Switch).

---

## Achievements / 100% Completion 🎮

No formal achievement system (N64 era). Traditional 100% = collect all 120 Stars.

Post-120-Star content:
- Yoshi appears on the roof of the castle and rewards Mario with 100 lives
- Credits sequence plays after 70-star final Bowser fight

| Milestone | Description | Difficulty | Est. Time | Missable? | DLC |
|-----------|-------------|------------|-----------|-----------|-----|
| Beat the game (70 Stars) | Defeat Bowser 3 with minimum stars | 3 | 6-8 hr | No | 🎮 |
| Collect 120 Stars | All stars from all courses + secrets | 4 | 10-13 hr | No | 🎮 |
| Meet Yoshi | Reach castle roof after 120 Stars | 1 | 10-13 hr | No | 🎮 |
| All Cap Switches | Unlock all 3 power-up caps | 2 | 3 hr | No | 🎮 |
| All Bowser Red Coin Stars | Red coins in all 3 Bowser stages | 3 | 6-8 hr | No | 🎮 |

---

## 🆕 DLC Inventory

| DLC | Price | Content | Required for 100%? |
|-----|-------|---------|-------------------|
| None | — | Base game only | N/A |

*Super Mario 64 has no DLC. All content is included in the base game. The DS remake (2004) and 3D All-Stars (2020) are separate releases, not downloadable content.*

---

## 🆕 Completionist Summary

| Category | Total | Early (0-3hr) | Mid (3-6hr) | Late (6hr+) | Missable? | DLC |
|----------|-------|---------------|-------------|-------------|-----------|-----|
| Main Course Stars | 105 | 35 (Courses 1-5) | 28 (Courses 6-9) | 42 (Courses 10-15) | No | 🎮 |
| Secret/Cap Stars | 3 | 1 (Wing Cap) | 2 (Metal/Vanish) | 0 | No | 🎮 |
| Castle Secret Stars | 9 | 3 | 3 | 3 | No | 🎮 |
| Bowser Red Coin Stars | 3 | 1 (Dark World) | 1 (Fire Sea) | 1 (Sky) | No | 🎮 |
| Power-Up Caps | 3 | 1 (Wing) | 2 (Metal, Vanish) | 0 | No | 🎮 |
| Bowser Fights | 3 | 1 | 1 | 1 | No | 🎮 |
| **Total Stars** | **120** | **~40** | **~34** | **~46** | **No** | 🎮 |

---

## 🆕 Task Generation Quick Reference

### Recommended Early-Game Tasks (0-3 hours from fresh save)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Collect 8 Stars and defeat Bowser 1 | Basement unlocked | 2 hr | 2 | First Bowser fight; opens half the castle |
| Collect all 7 Stars in Bob-omb Battlefield | BbB 100% | 1.5 hr | 2 | Includes 100 Coin Star |
| Unlock the Wing Cap | Tower of the Wing Cap cleared | 1 hr | 1 | Requires 10 Stars to trigger light beam |
| Complete Princess's Secret Slide (both stars) | 2 Slide Stars | 30 min | 1 | Speed star adds slight challenge |
| Defeat King Bob-omb AND Whomp King | Both Course 1-2 bosses down | 45 min | 1 | First two bosses; tutorial-level |

### BLJ-Enabled Tasks (N64/VC/EMU only)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Beat the game with 16 Stars (BLJ route) | Game Complete | 1.5-2.5 hr | 4 | Standard 16-star route: BLJ past DDD + Endless Staircase; must defeat all 3 Bowsers |
| Defeat Bowser 2 with 0 basement stars | Fire Sea cleared | 30-45 min | 4 | BLJ past DDD wall; skip entire 30-star gate |
| Access upper floors and collect 7 Stars in Snowman's Land | 7 SL Stars | 2-3 hr | 3 | BLJ to early upper floor access; collect full course |
| Beat the game and collect all 3 Cap switches | Game Complete + all Caps | 2.5-3.5 hr | 4 | 16-star BLJ route + detour for all 3 cap courses |
| Collect 50 Stars using BLJ for early floor access | 50 Stars | 3-4 hr | 3 | BLJ opens all floors immediately; collect from any course freely |

### Recommended Mid-Game Tasks (3-6 hours cumulative)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Collect 30 Stars and defeat Bowser 2 | Upper Floor unlocked | 4 hr | 3 | Major progression gate |
| Unlock all 3 power-up Caps | Wing + Metal + Vanish active | 3 hr | 2 | Requires basement access |
| Collect all Stars in Hazy Maze Cave | 7 HMC Stars | 3.5 hr | 3 | Includes tricky Metal Cap and Dorrie stars |
| Defeat Eyerok in Shifting Sand Land | Eyerok Star obtained | 3.5 hr | 3 | Inside-the-pyramid navigation + boss |
| Collect 50 Stars | 3rd floor access | 5.5 hr | 3 | Opens upper castle areas |

### Recommended Late-Game Tasks (6+ hours cumulative)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Collect 70 Stars and defeat Bowser 3 | Game Complete | 6-8 hr | 4 | Full story completion |
| Collect all 120 Stars | Full 100% | 10-13 hr | 4 | Full completionist run |
| Collect all Stars in Rainbow Ride | 7 RR Stars | 9-10 hr | 4 | Hardest course; slow platforming; 100 Coins is brutal |
| Collect all Stars in Tick Tock Clock | 7 TTC Stars | 8-9 hr | 4 | Precision platforming; timing-based |
| Collect all 15 100-Coin Stars | Every course 100-Coin Star | 10-12 hr | 4 | Some courses have very tight coin counts |

### Content to Avoid for Short Tasks
- **Full 120-Star completion as a single task:** 10-13 hours; break into floor-based chunks instead
- **All 100-Coin Stars:** Tedious coin counting in later courses; 2-3+ hours standalone
- **Rainbow Ride Stars 5-6:** Extremely slow carpet ride or precise platforming; bad for racing
- **Tick Tock Clock with unfavorable clock speed:** RNG-dependent based on entry timing
- **DS Remake-specific content:** 30 extra stars and additional characters are a different product
- **BLJ tasks on Switch (3D All-Stars):** BLJ is patched; tasks requiring BLJ must specify N64/VC/EMU platform
- **0-Star or 1-Star completion as tasks:** Requires frame-perfect or near-frame-perfect BLJ execution; beyond "skilled but not speedrunner" target player

---

## Series Context: Super Mario

> This game is part of the Super Mario series. This section covers the series as a whole.

### Mainline Mario Platformer Entries (3D)

| Title | Year | Platform | Notes |
|-------|------|---------|-------|
| Super Mario 64 | 1996 | Nintendo 64 | First 3D Mario; revolutionary |
| Super Mario Sunshine | 2002 | GameCube | FLUDD water mechanic; tropical theme |
| Super Mario Galaxy | 2007 | Wii | Gravity-based platforming; critically acclaimed |
| Super Mario Galaxy 2 | 2010 | Wii | Yoshi returns; more difficult |
| Super Mario 3D Land | 2011 | 3DS | Linear 3D platformer hybrid |
| Super Mario 3D World | 2013 | Wii U/Switch | Multiplayer; cat suit |
| Super Mario Odyssey | 2017 | Switch | Cappy possession mechanic; 880 Moons |

### Mainline Mario 2D Entries (Selected)
Super Mario Bros. (1985), Super Mario Bros. 3 (1990), Super Mario World (1990), New Super Mario Bros. series (2006–2012), Super Mario Maker 1/2

### Recurring Themes
Mario games always feature Mario rescuing Princess Peach from Bowser (or a variation of this). Power Stars (in 3D games), Power Moons (Odyssey), or Power Switches are the collectathon goal. Each game introduces a transformative new mechanic tied to the world's theme. Koopa Kids (Koopalings) serve as mid-bosses in many entries. Mushroom Kingdom settings, Goombas, Koopa Troopas, and Piranha Plants are recurring enemies.

### Cross-Game Collectables and Callbacks
- **Power Stars:** First in 64; returned in Galaxy 1/2, 3D World (Green Stars)
- **Power Moons:** Odyssey's equivalent of Power Stars
- **Red Coins:** 8 red coins for a star/moon; recurring mission type since Mario 64
- **100-Coin Stars:** Collecting 100 coins in a level; recurring since Mario 64
- **Yoshi:** Appears as secret reward in Mario 64; playable in many others
- **Bowser Jr.:** Introduced in Sunshine; recurring mid-game boss

### Series Evolution at a Glance

| Entry | Key Mechanic | Reception |
|-------|-------------|-----------|
| Mario 64 | 3D platforming foundation | Revolutionary; all-time classic |
| Sunshine | FLUDD water pump | Beloved with some criticism |
| Galaxy | Gravity/planetoid levels | Universally acclaimed |
| Galaxy 2 | Refined Galaxy with more content | Even more acclaimed |
| 3D World | Multiplayer; linear-open hybrid | Beloved |
| Odyssey | Cappy possession/capture | Masterpiece; GOTY 2017 |

### Significant Series Breaks

#### Super Mario 64 (1996)
- **What changed:** First 3D mainline Mario; open-ended level design with multiple objectives per course; free camera control; analog stick movement
- **Why it's a break:** Every prior Mario was a 2D side-scroller; this redefined the franchise and the entire platforming genre
- **Reception:** Universal acclaim; defined 3D gaming standards
- **Legacy:** Every 3D Mario since builds on the foundation SM64 established

#### Super Mario Odyssey (2017)
- **What changed:** Cappy allows Mario to "capture" enemies and objects, possessing their abilities; massive open sandbox kingdoms; hundreds of Power Moons per world
- **Why it's a break:** Most ambitious scope since SM64; returned to open-ended sandbox design after linear Galaxy/3D World era
- **Reception:** Universal acclaim; GOTY contender; 27M+ copies sold

---

## Sources

- [HowLongToBeat: Super Mario 64](https://howlongtobeat.com/game/9364)
- [Speedrun.com: Super Mario 64](https://www.speedrun.com/sm64)
- [Super Mario Wiki (mariowiki.com)](https://www.mariowiki.com/Super_Mario_64)
- [Super Mario 64 Fandom Wiki](https://mario.fandom.com/wiki/Super_Mario_64)
- [Super Mario 64 Speedrun Wiki (Fandom)](https://super-mario-64-speedrun.fandom.com/wiki/120_Star)
- [Nintendo Official](https://www.nintendo.com)
- [Nintendo Wire: How Long is Super Mario 64](https://nintendowire.com/guides/super-mario-3d-all-stars/super-mario-64/how-long/)