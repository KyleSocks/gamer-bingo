# Megabonk - Research Report

> **Platforms:** PC (Windows, Linux via Steam)
> **DLC Scope:** Base game (ongoing free updates by solo developer)
> **Game Type:** Story-Driven / Action Roguelike / Bullet Heaven / Survivors-like
> **Report Date:** 2026-02-27
> **Series:** Standalone

---

## Overview

Megabonk is a 2025 roguelike survival game developed and published by solo developer vedinad. Described as a "3D Vampire Survivors," it features procedurally generated maps, automatic combat against enemy hordes, and character progression through randomized upgrades. Released September 18, 2025, it became one of the year's biggest indie hits, selling over 1 million copies in two weeks and peaking at 117,336 concurrent Steam players. The game features 21 unlockable characters, 70+ items, 200+ quests, and 118 Steam achievements. It holds a 94% "Very Positive" Steam rating and retails for $9.99.

**Key Gameplay Note:** This is a roguelike with short runs (~10-15 minutes each). Progress comes from meta-progression (Silver currency earned each run) rather than a linear story. Players are expected to do dozens to hundreds of runs.

---

## 🆕 Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| First Successful Run (Forest T1) | 30 min (3-4 runs) | Community estimates |
| All Characters Unlocked | 15-20 hours | Community estimates |
| 100% Achievements | 20-30 hours | Steam / HowLongToBeat estimates |
| Single Run Duration | 10-15 min | Base game timer |
| Speedrun (Forest T1) | 4-5 min | speedrun.com / challenges |

**Note for Task Generation:** Unlike linear games, Megabonk progress is measured in:
- **Number of runs** (each run = 10-15 min)
- **Cumulative playtime** (Silver/unlocks accumulate across runs)
- **Milestone achievements** (first clear, tier unlocks, character unlocks)

A skilled player can complete their first Forest T1 run in 3-4 attempts (~30-45 min). Reaching T3 completion on all maps requires 10-15 hours. Full completion (all achievements) takes 20-30 hours.

---

## 🆕 Progression Dependency Graph

```
Fresh Install
    ↓
Starting Characters (Fox, Sir Oofie)
    ↓
Forest Tier 1 ─────────────────────────────────────────┐
    │                                                   │
    ├── Beat Stage Boss → Final Swarm (endless)         │
    │                                                   │
    └── Beat Stage Boss → Portal to Forest Tier 2       │
                              ↓                         │
                         Forest Tier 2 ─────────────────┤
                              │                         │
                              └── Beat Stage Boss →     │
                                   Portal to Forest T3  │
                                        ↓               │
                                   Forest Tier 3        │
                                        │               │
                                        └── Final Boss (Bark Vader)
                                                        │
    ┌───────────────────────────────────────────────────┘
    │
    ├── Complete Forest T2 with CL4NK → Unlocks Desert Map
    │
    ├── Desert T1 → T2 → T3 (Juge Anubis final boss)
    │
    ├── Graveyard (Spooky Update) → 3 Tiers
    │
    ├── Mesa → 3 Tiers
    │
    └── Roots (Dark Forest) → 3 Tiers

PARALLEL PROGRESSION:
    ├── Silver Currency → Character/Weapon/Tome Unlocks
    ├── Challenge Completion → Character Unlocks (Tony, Spaceman, etc.)
    ├── Kill Counts → Character/Achievement Unlocks
    ├── Tome Upgrades → Character Unlocks
    └── Quest Completion → Silver + Achievement Progress
```

### Key Unlock Gates

| Gate | Requirement | What It Unlocks | Est. Time |
|------|-------------|-----------------|-----------|
| First Forest T1 Clear | Survive + beat stage boss | T2 access, confidence | 30 min |
| Forest T2 Clear | Beat T2 stage boss | T3 access | 90 min |
| Forest T3 Clear | Defeat Bark Vader | Forest mastery; some characters | 150 min |
| Desert Unlock | Clear Forest T2 with CL4NK | New biome | 120 min |
| Graveyard Unlock | Spooky Update installed | New biome | 0 min (free update) |
| Challenge System | Complete runs | Character unlocks at 2/5/6/10/20/30 challenges | Varies |
| Toggler Unlock | Reach certain unlock threshold | Can disable unwanted items in pools | 180 min |

---

## Core Gameplay Loop

### Run Structure (Per Stage)
1. Select a character (unique weapon + passive ability)
2. Spawn on procedurally generated 3D map
3. Auto-attack enemies; manually move, jump, and slide to survive
4. Defeat enemies → collect XP gems → level up → select random upgrades
5. Interact with chests, shrines, and objects for items and stat boosts
6. Survive 10-minute timer OR defeat stage boss early
7. Stage Boss defeated → choose: Final Swarm (endless) OR Portal to next tier
8. Run ends on death → earn Silver based on performance → spend on meta unlocks

### Key Timing Milestones Per Run

| Event | Time in Run | Notes |
|-------|-------------|-------|
| Mini-boss spawn | 7:00 mark | Chunkham (Forest) / Scorpionussy (Desert) |
| Second mini-boss | 2:00 mark | Another mini-boss spawns |
| Skeleton King | 10:00 mark | Easiest boss; timer-based |
| Stage Boss available | Any time via portal | HP scales with time waited |
| Final Swarm | After stage boss | Endless wave; survive for leaderboards |

---

## Maps and Tiers

### 🆕 Map Progression with Timing

| Map | Tier | Difficulty | Est. Time to Clear | Prerequisites | Final Boss |
|-----|------|------------|-------------------|---------------|------------|
| Forest | T1 | 2 | 30 min | None | Stage Boss |
| Forest | T2 | 3 | 90 min | Forest T1 clear | Stage Boss |
| Forest | T3 | 4 | 150 min | Forest T2 clear | Bark Vader |
| Desert | T1 | 3 | 120 min | Forest T2 clear (CL4NK) | Stage Boss |
| Desert | T2 | 4 | 180 min | Desert T1 clear | Stage Boss |
| Desert | T3 | 5 | 240 min | Desert T2 clear | Juge Anubis |
| Graveyard | T1 | 2 | 45 min | Spooky Update | Stage Boss |
| Graveyard | T2 | 3 | 100 min | Graveyard T1 clear | Stage Boss |
| Graveyard | T3 | 4 | 160 min | Graveyard T2 clear | TBD |
| Mesa | T1 | 3 | 90 min | Various unlocks | Stage Boss |
| Mesa | T2 | 4 | 150 min | Mesa T1 clear | Stage Boss |
| Mesa | T3 | 5 | 220 min | Mesa T2 clear | TBD |
| Roots | T1 | 3 | 100 min | Various unlocks | Stage Boss |
| Roots | T2 | 4 | 170 min | Roots T1 clear | Stage Boss |
| Roots | T3 | 5 | 250 min | Roots T2 clear | TBD |

*Times are cumulative from fresh save, including failed runs and learning time. A skilled player with meta-unlocks can clear faster.*

### Map Characteristics

| Map | Terrain | Enemy Types | Unique Mechanics |
|-----|---------|-------------|------------------|
| Forest | Rolling hills, platforms | Goblins, skeletons, beasts | Standard; best for learning |
| Desert | Flat, open | Scorpions, mummies, snakes | Higher enemy density; sandstorms |
| Graveyard | Compact, gimmick-heavy | Undead, ghosts | Smaller map; spooky mechanics |
| Mesa | Canyon, verticality | Various | Elevation-based gameplay |
| Roots | Dark forest | Various | Low visibility; dark biome |

---

## Characters (21 Total)

### 🆕 Character Unlock Tiers

| Tier | Characters | Time to Unlock | Requirements |
|------|------------|----------------|--------------|
| Starting | Fox, Sir Oofie | 0 min | None |
| Early (1-2 hours) | Tony McZoom, CL4NK, Calcium, Skelly | 60-120 min | Basic challenges, kill counts, tome upgrades |
| Mid (2-5 hours) | Megachad, Ninja, Bush, Monke, Athena, Robinette | 120-300 min | Tome level 7-9, exploration, Forest T2 |
| Late (5-10 hours) | Spaceman, Birdo, Vlad, Noelle, Sir Chadwell | 300-600 min | 6+ challenges, T3 clears, rare item combos |
| Grind (10+ hours) | Ogre, Dicehead, Amog | 600+ min | 15K+ kills, 100 quests, 50K poison kills |

### Complete Character List with Unlock Requirements

| Character | Weapon | Unlock Requirement | Est. Time | Difficulty |
|-----------|--------|-------------------|-----------|------------|
| Fox | Fireball | Starting character | 0 min | 2 |
| Sir Oofie | Sword | Starting character | 0 min | 1 |
| Tony McZoom | Wireless Dagger | Complete 2 challenges | 45 min | 2 |
| CL4NK | Mechanical | Purchase Revolver (7,500 kills) | 90 min | 2 |
| Calcium | Bone | Speed-related unlock | 90 min | 3 |
| Skelly | Bone Throw | Kill skeletons in Forest | 60 min | 2 |
| Megachad | Aura | Damage Tome Lv7 + no damage 2 min | 150 min | 3 |
| Ninja | Katana | Katana weapon unlock (rare drop) | 180 min | 4 |
| Bush | Sniper Rifle | Find and defeat Bush in Forest | 120 min | 3 |
| Monke | Bananarang | Find and release Monke in Forest | 120 min | 2 |
| Athena | Aegis Shield | Aegis weapon unlock + block 250 attacks | 180 min | 3 |
| Robinette | Bow | Thorns Tome Level 9 | 240 min | 3 |
| Spaceman | Black Hole | Complete 6 challenges | 180 min | 3 |
| Birdo | Tornado | Double jump related unlock | 200 min | 3 |
| Vlad | Blood Magic | Blood Magic tome unlock | 250 min | 4 |
| Noelle | Ice Crystal | Microwave duplicate Ice Crystal 3x | 300 min | 4 |
| Sir Chadwell | Heavy Sword | Complete Forest T3 | 150 min | 3 |
| Ogre | Club | Kill 15,000 goblins | 600 min | 2 |
| Dicehead | Random | Complete 100 quests | 900 min | 5 |
| Amog | Poison | Poison 50,000 enemies with Moldy Cheese | 720 min | 3 |
| (Spooky char) | TBD | Spooky Update content | 200 min | 3 |

*Times are cumulative from fresh save assuming focused progression toward that character.*

### Character Tier Rankings (Meta)

| Tier | Characters | Notes |
|------|------------|-------|
| S-Tier | Megachad, Ninja, Dicehead | Best scaling, strongest weapons |
| A-Tier | Athena, CL4NK, Robinette, Calcium, Vlad, Sir Chadwell | Strong with right builds |
| B-Tier | Fox, Skelly, Tony McZoom, Spaceman, Birdo, Monke | Solid all-around |
| C-Tier | Sir Oofie, Bush, Ogre, Noelle, Amog | Situational or weak |

---

## Items and Upgrades

### Item Categories (70+ Total)

| Category | Examples | Est. Time to Unlock All |
|----------|----------|------------------------|
| Offensive | Moldy Cheese (poison), Battery (attack speed), Crit items | 180 min |
| Defensive | Max HP items, HP regen, Shields, Aegis | 150 min |
| Utility | Movement speed, Jump count, Luck stat, Magnets | 120 min |
| Synergy | Kevin + Mirror combo, Crit + Lifesteal | 300 min |

### Key Item Synergies (Meta)

| Synergy | Items | Effect | Difficulty to Assemble |
|---------|-------|--------|----------------------|
| Holy Trinity | XP Tome + Cursed Tome + Luck Tome | Exponential power growth | 2 |
| Kevin + Mirror | Kevin + Mirror | Strong damage reflection (patched from invincibility) | 3 |
| Crit Lifesteal | Crit items + Leeching Crystal | Near-immortal sustain | 3 |
| Walking Apocalypse | Megachad + Aura stacking | Screen-wide damage | 4 |

### Tome Upgrades (Meta Progression)

| Tome | Max Level | Key Unlock Thresholds | Character Unlocks |
|------|-----------|----------------------|-------------------|
| Damage Tome | 9 | Lv7 unlocks Aura weapon | Megachad |
| XP Tome | 9 | Core meta tome | — |
| Luck Tome | 9 | Better drops | — |
| Cursed Tome | 9 | Harder enemies, better rewards | — |
| Thorns Tome | 9 | Lv9 unlocks Robinette | Robinette |
| Quantity Tome | 9 | More projectiles | — |
| Cooldown Tome | 9 | Faster attacks | — |

---

## Challenges and Achievements

### 🆕 Challenge Progression with Timing

| Challenge Milestone | Characters Unlocked | Est. Time | Notes |
|--------------------|---------------------|-----------|-------|
| 2 Challenges | Tony McZoom | 45 min | Easy early challenges |
| 3 Challenges | Anvil item | 60 min | — |
| 5 Challenges | Achievement | 90 min | — |
| 6 Challenges | Spaceman | 120 min | — |
| 10 Challenges | Achievement | 180 min | — |
| 20 Challenges | Achievement | 360 min | — |
| 30 Challenges | Achievement (major) | 600 min | Requires diverse map/tier completion |

### Challenge Types

| Type | Examples | Difficulty Range |
|------|----------|-----------------|
| Time-based | Speedrunner (6 min), Speedrunner+ (4:15 min) | 2-5 |
| Survival | Tank challenges, endurance runs | 2-4 |
| Restriction | Fragile (die on any hit), AFK Gaming (no movement), Pacifist | 4-5 |
| Boss | Kill boss in <30 sec, specific boss conditions | 3-4 |

### Steam Achievements (118 Total)

| Category | Count | Est. Time to Complete | Notes |
|----------|-------|----------------------|-------|
| Progression | ~30 | 180 min | Natural gameplay; tier clears, character unlocks |
| Combat | ~40 | 360 min | Kill counts, damage records, weapon-specific |
| Challenge | ~25 | 600 min | Challenge completions, restrictions |
| Collection | ~15 | 480 min | Item unlocks, tome upgrades, chest purchases |
| Secret/Hidden | ~8 | 400 min | Exploration, rare conditions |

---

## 🆕 Task Generation Quick Reference

### Recommended Early-Game Tasks (0-2 hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Complete first Forest T1 run | Stage boss defeated | 30 min | 2 | 3-4 attempts expected |
| Unlock Tony McZoom | Character available | 45 min | 2 | Complete 2 challenges |
| Unlock 3 new characters | 5 total characters | 90 min | 2 | Tony, CL4NK, Skelly easiest |
| Clear Forest T2 | T2 stage boss defeated | 90 min | 3 | Significant difficulty spike |

### Recommended Mid-Game Tasks (2-5 hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Defeat Bark Vader (Forest T3 Final Boss) | Forest T3 complete | 150 min | 4 | First "real" final boss |
| Unlock Desert map | Desert accessible | 120 min | 3 | Requires CL4NK Forest T2 clear |
| Unlock Megachad | Character available | 150 min | 3 | Damage Tome Lv7 + Aura |
| Complete 6 challenges | Spaceman unlocked | 180 min | 3 | Mix of easy/medium challenges |
| Assemble Holy Trinity build | XP + Cursed + Luck Tomes | 120 min | 3 | Meta build foundation |

### Recommended Late-Game Tasks (5+ hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Clear Desert T3 (Juge Anubis) | Desert complete | 240 min | 5 | Very difficult final boss |
| Unlock 15 characters | 15 total characters | 360 min | 3 | Most non-grind characters |
| Complete 20 challenges | Achievement unlocked | 360 min | 4 | Requires diverse completions |
| Reach 100,000 kills in one run | Leaderboard-tier run | 300 min | 5 | Extended Final Swarm survival |

### Bonus/Grind Tasks (10+ hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Unlock all 21 characters | Full roster | 900 min | 4 | Ogre (15K goblins), Dicehead (100 quests), Amog (50K poison) are grindy |
| Complete 30 challenges | Major achievement | 600 min | 5 | Requires mastery of multiple maps/tiers |
| 100% Steam achievements | All 118 achievements | 1500 min | 5 | Full completionist |

### Content to Avoid for Short Tasks

- **Dicehead unlock (100 quests):** Requires 15+ hours of natural play
- **Ogre unlock (15K goblins):** Pure grind; 8-10+ hours
- **Amog unlock (50K poison kills):** Pure grind; 10+ hours  
- **100% achievements:** 20-30 hour commitment
- **Leaderboard scores (1M+ kills):** Multi-hour single runs
- **Extreme challenges (Fragile T3, etc.):** Require 50+ hours experience

---

## 🆕 DLC Inventory

| Update | Price | Content Added | Required for Base Tasks? |
|--------|-------|---------------|-------------------------|
| Base Game | $9.99 | Core game, Forest, Desert, 20 characters | Yes |
| Graveyard Update | Free | New map, achievements, items | No |
| Spooky Update | Free | New character, items, achievements | No |
| Mesa Update | Free | New map | No |
| Roots Update | Free | New dark forest biome | No |

*Megabonk receives free content updates. All DLC is included at no extra cost.*

---

## Completionist Summary

| Category | Total | Early (0-2hr) | Mid (2-5hr) | Late (5hr+) | Missable? |
|----------|-------|---------------|-------------|-------------|-----------|
| Characters | 21 | 5 | 10 | 6 | No |
| Maps | 5 | 1 (Forest) | 2 (Desert, Graveyard) | 2 (Mesa, Roots) | No |
| Tiers per Map | 3 | T1 | T2 | T3 | No |
| Items | 70+ | 20 | 30 | 20 | No |
| Tomes | 20+ | 5 | 10 | 5 | No |
| Challenges | 30+ per map | 5 | 15 | 10+ | No |
| Steam Achievements | 118 | 20 | 40 | 58 | No |
| Quests | 200+ | 20 | 60 | 120+ | No |

---

## Roguelike-Specific Notes for Task Generation

### How Progress Works in Megabonk

Unlike linear games, Megabonk uses **run-based progression**:

1. **Each run is 10-15 minutes** (timer-based)
2. **You WILL fail runs** — this is expected and part of the design
3. **Silver accumulates across ALL runs** (win or lose)
4. **Unlocks are permanent** — progress is never lost
5. **Skill + meta-unlocks both matter** — early runs are hard; late runs are easier

### Task Time Calculation for Roguelikes

When estimating cumulative time:
- **Include failed runs** (expect 2-3 failures per new tier)
- **Include learning time** (first clears take longer)
- **Account for RNG variance** (some runs get bad item luck)
- **Meta-unlocks speed up later content** (Toggler, better tomes)

### Why Times Seem "Long"

A "30 min to first Forest T1 clear" means:
- Run 1: Die at 5 minutes (5 min)
- Run 2: Die at 8 minutes (13 min total)
- Run 3: Almost beat boss, die (23 min total)
- Run 4: Clear successfully (30 min total)

This is **normal roguelike progression**, not slow play.

---

## Sources

- [Steam Store Page - Megabonk](https://store.steampowered.com/app/3405340/Megabonk/)
- [Megabonk Wiki (Fandom)](https://megabonk.fandom.com/wiki/Characters)
- [Megabonk.org - Community Guides](https://megabonk.org/)
- [Steam Community Achievement Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3579942583)
- [Dexerto - Character Unlock Guide](https://www.dexerto.com/wikis/megabonk/all-characters-how-to-unlock-them/)
- [GAM3S.GG - Character Guide](https://gam3s.gg/megabonk/guides/)
- [GamerBlurb - Difficulty Guide](https://gamerblurb.com/articles/megabonk-difficulty-and-duration-guide)
