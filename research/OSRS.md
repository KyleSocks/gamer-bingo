# Old School RuneScape (OSRS) - Research Report

> **Platforms:** PC (Windows/Mac/Linux), iOS, Android
> **DLC Scope:** 🎮 F2P Base Game / 💰 Members Subscription (~$12.49/mo)
> **Game Type:** Sandbox MMORPG (Hybrid — story quests, open-world skilling, PvP)
> **Report Date:** 2026-03-02
> **Series:** RuneScape (also: RuneScape 3 💰, RuneScape Classic [discontinued])
> **Focus:** This report prioritizes 🎮 F2P content for task generation. 💰 Members content is documented in summary sections for reference.

---

## Overview

Old School RuneScape (OSRS) is a massively multiplayer online RPG developed and published by Jagex, launched in February 2013 as an officially maintained restoration of the 2007-era RuneScape codebase. The game features 15 F2P skills (23 total with Members), 22+ F2P quests (160+ total), and a vast open world called Gielinor. OSRS is uniquely community-driven — all major updates require 75% player approval via polls. The F2P portion is a fully self-contained experience with its own progression arc, culminating in Dragon Slayer I as the capstone quest.

**Key Design Note for Task Generation:** OSRS is a sandbox MMO with no enforced linear progression. Players can train any available skill, complete quests in nearly any order (subject to prerequisites), and pursue goals freely. "Main story" in this report refers to the **F2P quest progression** ending with Dragon Slayer I, as this is the most structured F2P goal. Skill training and bossing are documented as parallel progression tracks. Almost all content is technically optional — the dependency graph focuses on quest prerequisite chains and skill level gates rather than required/optional framing.

---

## Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| F2P All Quests (incl. training) | ~12 hours | Estimate (skilled player) |
| F2P Dragon Slayer I (capstone) | ~8 hours | Estimate (from Tutorial Island, incl. 32 QP + combat training) |
| F2P Max Total Level (15 skills to 99) | ~1,500 hours | Community estimates (F2P rates significantly slower than Members) |
| All Quests / Quest Cape (💰 Members) | ~250 hours | HowLongToBeat |
| Completionist — Max All 23 Skills (💰) | ~2,000+ hours | HowLongToBeat / community |
| Speedrun — Quest Cape Any% (💰) | ~45–55 hours | speedrun.com estimates |

**Note:** OSRS time estimates are highly variable. A "skilled, focused player" in OSRS means someone who uses efficient training methods, doesn't AFK, banks quickly, and knows quest guides. F2P training rates are 30–60% slower than Members rates for most skills due to fewer training methods and no access to best-in-slot gear/locations.

---

## Progression Dependency Graph

**Line notation:**
```
────────►  Solid = REQUIRED (must complete to access next content)
─ ─ ─ ─►  Dashed = OPTIONAL (can skip entirely)
· · · · ►  Dotted = SEQUENCE BREAK (efficient skip via quest XP rewards)
```

### F2P Quest Progression — Path to Dragon Slayer I 🎮

```
Tutorial Island (~10 min)
    │
    ▼
Lumbridge (Free roam begins)
    │
    ├──────► Cook's Assistant (1 QP, 15 min) ──────────────────────┐
    ├──────► The Restless Ghost (1 QP, 20 min) ────────────────────┤
    ├──────► X Marks the Spot (1 QP, 18 min) ──────────────────────┤
    ├──────► Rune Mysteries (1 QP, 25 min) ────────────────────────┤
    ├──────► Doric's Quest (1 QP, 20 min) ─────────────────────────┤
    ├──────► Sheep Shearer (1 QP, 15 min) ─────────────────────────┤
    ├──────► Witch's Potion (1 QP, 20 min) ────────────────────────┤
    │                                                               │
    ├──────► Goblin Diplomacy (5 QP, 25 min) ──────────────────────┤
    ├──────► Romeo & Juliet (5 QP, 22 min) ────────────────────────┤
    ├──────► Ernest the Chicken (4 QP, 28 min) ────────────────────┤
    ├──────► Imp Catcher (1 QP, 35 min) ───────────────────────────┤
    ├──────► Pirate's Treasure (2 QP, 30 min) ─────────────────────┤
    ├──────► Misthalin Mystery (1 QP, 30 min) ─────────────────────┤
    │                                                               │
    ├──────► Prince Ali Rescue (3 QP, 50 min) ─────────────────────┤
    │            └─ Unlocks: Free Al Kharid gate passage            │
    ├──────► Black Knights' Fortress (3 QP, 40 min)                │
    │            └─ Requires: 12 QP ────────────────────────────────┤
    ├──────► Shield of Arrav (1 QP, 45 min)                        │
    │            └─ Requires: Partner or 2nd account ───────────────┤
    │                                                               │
    ├──────► Demon Slayer (3 QP, 55 min) ──────────────────────────┤
    │            └─ Requires: ~15 combat recommended                │
    ├──────► Vampire Slayer (3 QP, 60 min) ────────────────────────┤
    │            └─ Requires: ~25 combat recommended                │
    │                                                               │
    ├──────► Corsair Curse (2 QP, 30 min) ─────────────────────────┤
    │            └─ Unlocks: Corsair Cove                           │
    ├──────► Below Ice Mountain (1 QP, 40 min) ────────────────────┤
    │                                                               │
    ├──────► The Knight's Sword (1 QP, 55 min) ────────────────────┤
    │            └─ Grants: 12,725 Smithing XP (1→29 Smithing)     │
    │            · · · · · ► SEQUENCE BREAK: Skips ~3 hours of     │
    │                        F2P Smithing training                  │
    │                                                               │
    ▼                                                               │
32 Quest Points accumulated ◄──────────────────────────────────────┘
    │
    ├── Requires: ~40+ combat stats (Attack, Strength, Defence)
    │   Training time: ~4 hours from fresh
    │   · · · · · ► SEQUENCE BREAK: Waterfall Quest (💰 Members)
    │               grants 30 Att/30 Str instantly — not available F2P
    │
    ▼
Dragon Slayer I (~8 hours cumulative) ◄── F2P CAPSTONE QUEST
    │
    ├── Rewards: Ability to equip Rune Platebody, 2 QP
    └── Requires: 32 QP, anti-dragon shield, 3 map pieces, combat ability
```

### F2P Skill Progression Gates 🎮

```
Fresh Account (all skills level 1, except 10 Hitpoints)
    │
    ├── Level 1–20 (any skill): 15–45 min each
    ├── Level 20–40: 1–3 hours each
    ├── Level 40–60: 4–10 hours each (F2P rates)
    ├── Level 60–80: 15–40 hours each
    ├── Level 80–99: 50–200+ hours each
    │
    ▼
Key Unlock Gates:
    │
    ├── 40 Attack ──────► Rune weapons (best F2P melee) ── ~3 hours
    ├── 40 Defence ─────► Rune armor ── ~3 hours
    ├── 40 Ranged ──────► Green d'hide armor ── ~3 hours
    ├── 40 Mining ──────► Gold ore, gem rocks ── ~4 hours
    ├── 40 Smithing ────► Can smith rune items (requires 85+) ── ~4 hours
    │                     · · · · ► Knight's Sword skips to 29 instantly
    ├── 50 Firemaking ──► Best F2P logs (maple) ── ~6 hours
    ├── 50 Fishing ─────► Lobsters, swordfish ── ~6 hours
    ├── 59 Magic ───────► Fire Blast (strongest F2P combat spell) ── ~10 hours
    ├── 85 Smithing ────► Rune platebody smithing ── ~100 hours
    └── 99 (any) ───────► Skillcape (untrimmed if first 99) ── 50–250 hours
```

### Key Abilities and What They Unlock 🎮

| Ability/Item | How to Obtain | Unlocks | Required? |
|--------------|---------------|---------|-----------|
| Anti-Dragon Shield | Duke Horacio (Lumbridge Castle) | Dragon Slayer I, protection vs dragonfire | For DS1 |
| Rune Platebody | Complete Dragon Slayer I | Best F2P melee body armor | Optional |
| Free Al Kharid Gate | Complete Prince Ali Rescue | Free passage (otherwise 10gp toll) | Optional |
| Corsair Cove Access | Complete Corsair Curse | Ogress Warriors area (best F2P money-making) | Optional |
| Silverlight Sword | Complete Demon Slayer | Effective vs demons | Optional |
| Prayer Book | Complete The Restless Ghost | Begin training Prayer | Optional |
| Amulet of Accuracy | Complete Imp Catcher | Early +4 Ranged/Magic amulet | Optional |
| Runecrafting Access | Complete Rune Mysteries | Ability to train Runecrafting | For RC training |

---

## Sequence Breaks (Glitchless) 🎮

| Sequence Break | What It Skips | How to Execute | Difficulty | Time Saved |
|----------------|---------------|----------------|------------|------------|
| Knight's Sword XP Reward | ~3 hours of Smithing training (1→29) | Complete The Knight's Sword quest; grants 12,725 Smithing XP with no Smithing requirement | 1 | 180 min |
| Quest XP Stacking — Combat | ~1–2 hours of early combat training | Complete Witch's Potion (Magic XP), Restless Ghost (Prayer XP), and Vampire Slayer (Attack XP) to skip early level grinding | 1 | 60–120 min |
| Imp Catcher Bead Buying | ~20 min of bead collecting | Buy beads from other players on Grand Exchange instead of killing imps | 1 | 20 min |
| Stronghold of Security Rush | ~30 min of gold farming | Run through all 4 floors immediately after Tutorial Island for 10,000gp starting cash (requires food, risk of death) | 2 | 30 min |
| Ogress Warrior Farming (early) | Hours of slower money-making | Complete Corsair Curse early, kill Ogress Warriors in Corsair Cove for consistent F2P GP at low combat (~30+) | 2 | Ongoing GP advantage |
| Shield of Arrav — Alt Account | Waiting for a partner | Use a second account or alt to complete the partner-required quest immediately | 1 | Variable (avoids waiting) |

*Difficulty: 1=trivial, 2=easy, 3=moderate, 4=hard, 5=extreme*

**Note:** OSRS F2P has limited true "sequence breaks" because the game is so open-ended. The primary optimization is quest XP reward ordering — doing quests that give large XP drops to skip slow early training. The Knight's Sword is the most impactful F2P sequence break by far.

---

## Story Progression — F2P Quests 🎮

### Area/Chapter Breakdown with Timing

OSRS quests are non-linear, but they cluster by region and difficulty. Times are cumulative from Tutorial Island, assuming the player goes directly for each quest with minimal detours.

| Quest | Region | Difficulty | Est. Time | Prerequisites | Key Rewards | QP |
|-------|--------|------------|-----------|---------------|-------------|-----|
| Cook's Assistant | Lumbridge | 1 | 15 min | None | 300 Cooking XP | 1 |
| The Restless Ghost | Lumbridge | 1 | 20 min | None | 1,125 Prayer XP (1→9 Prayer) | 1 |
| Sheep Shearer | Lumbridge | 1 | 15 min | None | 150 Crafting XP, 60gp | 1 |
| Witch's Potion | Rimmington | 1 | 20 min | None | 325 Magic XP (1→5 Magic) | 1 |
| X Marks the Spot | Lumbridge/Varrock | 1 | 18 min | None | 200 XP (4 skills), antique lamp | 1 |
| Doric's Quest | Falador area | 1 | 20 min | None | 1,300 Mining XP (1→10 Mining) | 1 |
| Rune Mysteries | Lumbridge/Varrock | 1 | 25 min | None | Runecrafting access | 1 |
| Misthalin Mystery | Lumbridge Swamp | 1 | 30 min | None | 600 Crafting XP, uncut sapphire | 1 |
| Romeo & Juliet | Varrock | 1 | 22 min | None | 5 QP (high value for no reqs) | 5 |
| Goblin Diplomacy | Goblin Village | 1 | 25 min | None | 200 Crafting XP, gold bar | 5 |
| Ernest the Chicken | Draynor Manor | 1 | 28 min | None | 300gp, 4 QP | 4 |
| Pirate's Treasure | Port Sarim/Karamja | 1 | 30 min | None | Gold ring, emerald, 450gp | 2 |
| Corsair Curse | Port Sarim/Corsair Cove | 1 | 30 min | None | Corsair Cove access, 800 XP across skills | 2 |
| Imp Catcher | Wizard's Tower | 1 | 35 min | None (collect 4 beads) | 875 Magic XP, Amulet of Accuracy | 1 |
| Shield of Arrav | Varrock | 2 | 45 min | Partner or alt account | 600gp, 1 QP | 1 |
| Below Ice Mountain | Ice Mountain | 2 | 40 min | None | 2,000 XP across skills | 1 |
| Prince Ali Rescue | Draynor/Al Kharid | 2 | 50 min | Items to craft disguise | Free Al Kharid gate, 700gp | 3 |
| Black Knights' Fortress | Falador area | 2 | 40 min | 12 QP | 2,500gp | 3 |
| Demon Slayer | Varrock | 2 | 55 min | ~15 combat recommended | Silverlight sword, 100 XP across combat skills | 3 |
| The Knight's Sword | Falador/Port Sarim | 2 | 55 min | 10 Mining (or Doric's Quest skip) | **12,725 Smithing XP (1→29)** | 1 |
| Vampire Slayer | Draynor | 2 | 90 min | ~25 combat recommended | 4,825 Attack XP | 3 |
| **Dragon Slayer I** | **Crandor Island** | **3** | **~8 hours** | **32 QP, ~40+ combat, anti-dragon shield** | **Rune Platebody access, 18,650 XP** | **2** |

*Note: Dragon Slayer I's 8-hour estimate includes ~4 hours of combat training and ~3+ hours of prerequisite quests to reach 32 QP. The quest itself takes ~45–60 minutes.*

### F2P Quest Summary

| Statistic | Value |
|-----------|-------|
| Total F2P Quests | 22 |
| Total F2P Quest Points | ~44 QP |
| Time to Complete All F2P Quests | ~12 hours (including skill training) |
| Capstone Quest | Dragon Slayer I (32 QP + combat stats required) |
| Quests with Zero Requirements | 16 |
| Quests Requiring Combat | 3 (Demon Slayer, Vampire Slayer, Dragon Slayer I) |
| Quests Requiring Other Quests | 1 (Black Knights' Fortress needs 12 QP) |

---

## Bosses 🎮

### F2P Bosses

*Times are cumulative from Tutorial Island, including skill training and quest prerequisites.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| Elvarg | Crandor Island | 3 | 480 min | Dragon Slayer I (32 QP, ~40 combat) | Quest completion, Rune Platebody access | 🎮 |
| Obor (Hill Giant Boss) | Edgeville Dungeon | 2 | 180 min | Giant key drop (1/128 from Hill Giants), ~50 combat | Hill Titan club, Obor's head | 🎮 |
| Bryophyta (Moss Giant Boss) | Varrock Sewers | 2 | 180 min | Mossy key drop (1/150 from Moss Giants), ~50 combat | Bryophyta's essence, nature runes | 🎮 |
| Count Draynor | Draynor Manor | 2 | 90 min | Vampire Slayer quest, ~25 combat, garlic + stake | 4,825 Attack XP, 3 QP | 🎮 |
| Delrith | Varrock | 1 | 55 min | Demon Slayer quest, ~15 combat, Silverlight | 3 QP, 100 XP | 🎮 |

**Boss Notes:**
- **Obor and Bryophyta** are the only repeatable F2P bosses. Keys are uncommon drops, so farming them is part of the time investment. Expect ~30–60 min per key on average.
- **Elvarg** is a one-time quest boss. She uses dragonfire — the anti-dragon shield is mandatory or she will deal massive unavoidable damage.
- **Count Draynor** and **Delrith** are one-time quest bosses that cannot be refought.

### 💰 Members Bosses (Summary Reference)

All bosses below require active Members subscription.

| Boss | Difficulty | Est. Time (from fresh) | Key Prerequisites | Notable Drops |
|------|------------|----------------------|-------------------|---------------|
| Giant Mole | 2 | 120 min | Dharok's set or decent melee, light source | Mole claws/skin → Bird nests | 💰 |
| King Black Dragon | 3 | 300 min | Anti-dragon shield, 70+ Ranged, Wilderness access | Dragon pickaxe, KBD heads | 💰 |
| Barrows Brothers | 3 | 240 min | 50+ Magic, Iban's staff (Underground Pass quest) | Barrows armor sets | 💰 |
| TzTok-Jad (Fight Caves) | 4 | 600 min | 70+ Ranged, 43+ Prayer, endurance | **Fire Cape** (iconic) | 💰 |
| Zulrah | 4 | 900 min | Regicide quest, 80+ Ranged/Magic | Tanzanite/Magma fang, Zulrah's scales | 💰 |
| Vorkath | 3 | 1200 min | Dragon Slayer II (Grandmaster), 90+ Ranged | Dragonfire ward, Skeletal visage | 💰 |
| God Wars Dungeon (4 bosses) | 4 | 900 min | 70+ in multiple combat stats, GWD attunement | Bandos/Armadyl/Saradomin/Zamorak gear | 💰 |
| Alchemical Hydra | 4 | 3000+ min | 95 Slayer, Karuulm Slayer Dungeon | Hydra leather, Hydra's claw | 💰 |
| Chambers of Xeric (Raid) | 5 | 1500+ min | High combat stats, team, quest reqs | Twisted bow, Ancestral robes | 💰 |
| Theatre of Blood (Raid) | 5 | 2000+ min | Very high stats, team coordination | Scythe of Vitur, Justiciar armor | 💰 |
| Tombs of Amascut (Raid) | 4 | 1500+ min | High stats, scalable difficulty | Tumeken's Shadow, Masori armor | 💰 |
| TzKal-Zuk (Inferno) | 5 | 3000+ min | 90+ Ranged, 90+ Magic, extensive prep | **Infernal Cape** (hardest F2P+Members challenge) | 💰 |

---

## Skills Breakdown 🎮

### F2P Skills — Full Detail (15 Skills)

*All times are cumulative from fresh account. Estimates assume efficient F2P methods (not AFK) for a skilled player.*

| Skill | F2P? | Difficulty (to 99) | Est. Time to 40 | Est. Time to 70 | Est. Time to 99 | Best F2P Method | DLC |
|-------|------|-------------------|-----------------|-----------------|-----------------|----------------|-----|
| Attack | 🎮 | 3 | 3 hr | 20 hr | 120 hr | Hill/Moss Giants, Ogresses | 🎮 |
| Strength | 🎮 | 3 | 3 hr | 20 hr | 120 hr | Hill/Moss Giants, Ogresses | 🎮 |
| Defence | 🎮 | 3 | 3 hr | 20 hr | 120 hr | Trained alongside Att/Str | 🎮 |
| Hitpoints | 🎮 | 3 | Passive | Passive | ~120 hr | Trained via all combat | 🎮 |
| Ranged | 🎮 | 3 | 3 hr | 18 hr | 80 hr | Ogresses with iron knives/mithril arrows | 🎮 |
| Magic | 🎮 | 2 | 2 hr | 12 hr | 60 hr | Splashing (low attention), High Alchemy (55+) | 🎮 |
| Prayer | 🎮 | 3 | 4 hr | 25 hr | 100 hr | Burying big bones/dragon bones (expensive) | 🎮 |
| Mining | 🎮 | 4 | 4 hr | 25 hr | 150 hr | Power-mine iron (15–40), iron/gold (40–99) | 🎮 |
| Fishing | 🎮 | 3 | 3 hr | 20 hr | 100 hr | Fly fishing (20–40), lobsters (40+), swordfish (50+) | 🎮 |
| Woodcutting | 🎮 | 3 | 3 hr | 18 hr | 100 hr | Oaks (15–30), willows (30–60), yews (60+) | 🎮 |
| Cooking | 🎮 | 2 | 2 hr | 10 hr | 50 hr | Shrimp/trout/lobster/swordfish, wines (35+) | 🎮 |
| Firemaking | 🎮 | 2 | 2 hr | 10 hr | 50 hr | Normal→oak→willow→maple→yew logs | 🎮 |
| Smithing | 🎮 | 4 | 1 min* | 30 hr | 120 hr | *Knight's Sword→29 instantly; then superheat/anvil | 🎮 |
| Crafting | 🎮 | 3 | 3 hr | 20 hr | 80 hr | Leather→pottery→gold jewelry→gems | 🎮 |
| Runecrafting | 🎮 | 5 | 5 hr | 40 hr | 250 hr | Air→mind→body→cosmic runes; very slow F2P rates | 🎮 |

**Skill Training Key Notes:**
- **Knight's Sword (*):** Completing this quest grants 12,725 Smithing XP (level 1→29), making it the single most efficient early training in F2P.
- **Prayer** costs significant GP in F2P because the only viable method is buying and burying bones. No F2P altar exists for bonus XP.
- **Runecrafting** is the slowest F2P skill by far. F2P has no access to Ourania Altar, Zeah Runecrafting, or any of the Members shortcuts.
- **Magic** is relatively fast because High Alchemy (level 55) provides decent XP and is semi-AFK. Splashing (casting combat spells on NPCs with negative Magic bonus) works from level 1.

### F2P Skill Milestone Timing

| Milestone | Skills Involved | Est. Time | Difficulty | Notes |
|-----------|----------------|-----------|------------|-------|
| All F2P skills to 10 | All 15 | 3 hr | 1 | Basic sampling of every skill |
| All combat to 40 | Att/Str/Def/Rng/Mag | 12 hr | 2 | Ready for Dragon Slayer I |
| Total level 500 | Mixed | 20 hr | 2 | ~33 average across 15 skills |
| Total level 750 | Mixed | 60 hr | 3 | ~50 average |
| Total level 1000 | Mixed | 150 hr | 3 | ~67 average |
| First 99 (Cooking/FM) | 1 skill | 50 hr | 3 | Fastest F2P 99s; earns skillcape |
| Combat level 70 | Combat skills | 30 hr | 3 | Competent for all F2P PvM |
| Combat level 100 | Combat skills ~80+ | 150 hr | 4 | Near-endgame F2P combat |
| Combat level 126 (Max) | 99 Att/Str/Def/HP/Rng/Mag, 99 Prayer | 600+ hr | 5 | Extreme F2P grind |
| All F2P skills to 99 | All 15 | ~1,500 hr | 5 | F2P max; rarest achievement |

### 💰 Members-Only Skills (8 Skills)

| Skill | Category | Notable Unlock | Est. Time to 99 | DLC |
|-------|----------|---------------|-----------------|-----|
| Agility | Support | Graceful outfit, run energy regen | 80 hr | 💰 |
| Herblore | Artisan | All potions (super combat, brews) | 30 hr (expensive) | 💰 |
| Thieving | Gathering | Pickpocketing, Wall safes | 60 hr | 💰 |
| Fletching | Artisan | Craft bows/arrows/bolts | 30 hr | 💰 |
| Slayer | Support | Boss unlocks (Cerberus, Hydra, Sire) | 200 hr | 💰 |
| Farming | Gathering | Herb runs (primary money maker) | 40 hr (passive) | 💰 |
| Construction | Artisan | Player-owned house, altar, portals | 20 hr (very expensive) | 💰 |
| Hunter | Gathering | Chinchompas (Ranged training) | 60 hr | 💰 |

---

## F2P World / Regions 🎮

| Region | Key Locations | Access Requirements | Est. Time to Reach | Key Content | DLC |
|--------|--------------|--------------------|--------------------|-------------|-----|
| Lumbridge | Castle, swamp, farms, cow field | None (starting area) | 10 min | Tutorial Island exit, Cook's Assistant, Restless Ghost | 🎮 |
| Varrock | Grand Exchange, Palace, Sewers | None (walk north) | 15 min | Grand Exchange (trading hub), Demon Slayer, Bryophyta | 🎮 |
| Draynor Village | Manor, Wizards' Tower, market | None (walk west) | 12 min | Ernest the Chicken, Vampire Slayer, Imp Catcher | 🎮 |
| Falador | White Knights' Castle, park, mines | None (walk west) | 20 min | Black Knights' Fortress, Doric's Quest, Mining Guild (60 Mining) | 🎮 |
| Edgeville | Bank, dungeon entrance, Wilderness border | None (walk north) | 18 min | Hill Giants/Obor, Wilderness access | 🎮 |
| Barbarian Village | Fishing spot, Stronghold of Security | None (walk north from Lumbridge) | 15 min | Stronghold of Security (10,000gp), fly fishing | 🎮 |
| Port Sarim | Docks, jail, Thurgo's hut | None (walk south) | 18 min | Pirate's Treasure, Knight's Sword, boat to Karamja | 🎮 |
| Al Kharid | Palace, mine, furnace, tannery | 10gp toll OR Prince Ali Rescue | 15 min | Crafting (tannery), Mining, Prince Ali Rescue | 🎮 |
| Corsair Cove | Ogress Warriors, dungeon | Corsair Curse quest | 35 min | Best F2P money-making (Ogress Warriors) | 🎮 |
| Crandor Island | Elvarg's lair | Dragon Slayer I (in progress) | 480 min | Elvarg boss fight, lesser demons | 🎮 |
| Northern Karamja | Banana plantation, volcano, fishing | 30gp boat from Port Sarim | 20 min | Pirate's Treasure, lobster/swordfish fishing | 🎮 |
| Wilderness (F2P areas) | Various levels 1–55 | Walk north past Edgeville ditch | 20 min | PvP, Chaos Temple, greater demons | 🎮 |
| Ice Mountain | Dwarven mines nearby | None | 22 min | Below Ice Mountain quest | 🎮 |

---

## Collectables by Accessibility Tier 🎮

### Quest Points (F2P)

| Accessibility Tier | QP Available | Requirements | Time to Unlock | Time to Complete | Cumulative Total |
|--------------------|-------------|--------------|----------------|-----------------|------------------|
| Zero-req quests | ~30 QP | None | 0 min | 180 min | 180 min |
| Low combat quests (~15 combat) | ~3 QP | Demon Slayer combat level | 60 min | 15 min | 255 min |
| 12 QP gate quests | ~3 QP | 12 QP (Black Knights' Fortress) | Included above | 15 min | 270 min |
| Mid combat quests (~25 combat) | ~3 QP | Vampire Slayer combat level | 120 min | 20 min | 410 min |
| Dragon Slayer I | 2 QP | 32 QP + ~40 combat | 300 min (training) | 60 min | 480 min |
| **All F2P QP** | **~44 QP** | All reqs met | **—** | **—** | **~12 hours** |

### Skillcapes 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock | Time to Train | Cumulative Total |
|--------------------|-------|--------------|----------------|---------------|------------------|
| Fast 99s (Cooking, Firemaking) | 2 | Level 99 in skill | 0 min | 50 hr each | 50 hr |
| Medium 99s (Magic, Crafting, Ranged) | 3 | Level 99 in skill | 0 min | 60–80 hr each | 70 hr avg |
| Slow 99s (Fishing, WC, Mining, Smithing, melee combat) | 7 | Level 99 in skill | 0 min | 100–150 hr each | 120 hr avg |
| Extreme 99s (Prayer, Runecrafting) | 2 | Level 99 in skill | 0 min | 100–250 hr each | 175 hr avg |
| Hitpoints 99 | 1 | Passive from combat | Alongside combat | Implicit | ~120 hr |
| **All 15 F2P Skillcapes** | **15** | All skills 99 | **—** | **~1,500 hr** | **~1,500 hr** |

*Note: First skillcape earned is "untrimmed" — a rare cosmetic. Most F2P players target Cooking or Firemaking as their first 99 due to speed and low cost.*

### F2P Boss Unique Drops

| Accessibility Tier | Items | Requirements | Time per Key | Avg. Kills for Unique | Cumulative Total |
|--------------------|-------|--------------|-------------|----------------------|------------------|
| Obor uniques | Hill Titan club, Obor's head | ~50 combat, Giant key | ~45 min/key | ~10–20 kills | 10–15 hr |
| Bryophyta uniques | Bryophyta's essence | ~50 combat, Mossy key | ~45 min/key | ~10–20 kills | 10–15 hr |
| **All F2P boss uniques** | **4 items** | **~50 combat** | **—** | **—** | **~25 hr** |

---

## Side Content 🎮

| Content | Est. Time | Difficulty | Prerequisites | Rewards | DLC |
|---------|-----------|------------|---------------|---------|-----|
| Stronghold of Security (all 4 floors) | 30 min | 2 | Food recommended, low-level enemies | 10,000gp, Fancy/Fighting boots | 🎮 |
| Champions' Guild access | 480 min | 3 | 32 QP | Access to Dragon Slayer I start, blue cape | 🎮 |
| Mining Guild access | 600 min | 3 | 60 Mining | Extra ores, invisible +7 Mining boost | 🎮 |
| Cooking Guild access | 300 min | 2 | 32 Cooking, chef's hat | Range, sink, food supplies | 🎮 |
| Crafting Guild access | 600 min | 3 | 40 Crafting, brown apron | Gold/silver ore, crafting supplies | 🎮 |
| Grand Exchange usage | 15 min | 1 | None (walk to Varrock) | Player trading hub, buy/sell items | 🎮 |
| Ogress Warrior farming | 35 min | 2 | Corsair Curse, ~40 combat | ~50–80k GP/hour (best F2P money) | 🎮 |
| Hill Giant farming | 30 min | 1 | Brass key or Edgeville Dungeon access | Big bones + limpwurt roots, Giant keys (1/128) | 🎮 |
| Lesser Demon farming (Crandor) | 480 min | 2 | Dragon Slayer I access | Rune med helm drops, combat XP | 🎮 |
| F2P Wilderness PKing | 120 min | 3 | ~40+ combat, risk items | Other players' items, adrenaline | 🎮 |
| Clan Wars | 20 min | 1 | None | Free stat restore (portal), clan fun | 🎮 |
| Last Man Standing | 30 min | 3 | None | Cosmetic points, PvP practice | 🎮 |

---

## Achievements 🎮

OSRS uses an Achievement Diary system. Most diaries require 💰 Members skills, but some Easy diary tasks are completable in F2P. However, **completing any full diary tier requires Members**.

### F2P-Accessible Achievement Content

| Achievement Type | Description | Difficulty | Est. Time | Missable? | DLC |
|------------------|-------------|------------|-----------|-----------|-----|
| Quest Cape (F2P quests only) | Complete all 22 F2P quests | 3 | 12 hr | No | 🎮 |
| First Skillcape (any 99) | Reach level 99 in one skill | 3–5 | 50–250 hr | No | 🎮 |
| Max F2P Combat (126) | 99 in all combat skills | 5 | 600+ hr | No | 🎮 |
| Max F2P Total Level | 99 in all 15 F2P skills | 5 | ~1,500 hr | No | 🎮 |
| Obor Defeated | Kill Obor at least once | 2 | 3 hr | No | 🎮 |
| Bryophyta Defeated | Kill Bryophyta at least once | 2 | 3 hr | No | 🎮 |
| Dragon Slayer I Complete | Slay Elvarg | 3 | 8 hr | No | 🎮 |
| 100 Total Level | Average ~7 per F2P skill | 1 | 1 hr | No | 🎮 |
| 500 Total Level | Average ~33 per F2P skill | 2 | 20 hr | No | 🎮 |
| 750 Total Level | Average ~50 per F2P skill | 3 | 60 hr | No | 🎮 |
| 1000 Total Level | Average ~67 per F2P skill | 3 | 150 hr | No | 🎮 |

### 💰 Members Achievement Diaries (Reference)

Each of the 12 regional diaries has 4 tiers. All require Members-only skills or content.

| Diary Region | Easy (Est. Time) | Medium (Est. Time) | Hard (Est. Time) | Elite (Est. Time) | DLC |
|-------------|-----------------|-------------------|-----------------|-------------------|-----|
| Lumbridge & Draynor | 5 hr | 40 hr | 150 hr | 400 hr | 💰 |
| Varrock | 5 hr | 40 hr | 150 hr | 400 hr | 💰 |
| Falador | 8 hr | 50 hr | 200 hr | 500 hr | 💰 |
| Ardougne | 10 hr | 60 hr | 200 hr | 500 hr | 💰 |
| Wilderness | 10 hr | 50 hr | 200 hr | 500 hr | 💰 |
| All 12 Diaries (Easy) | — | — | — | — | ~60 hr 💰 |
| All 12 Diaries (Elite) | — | — | — | — | ~1,000+ hr 💰 |

*Note: Diary times are cumulative from a fresh Members account and include all skill training needed to meet requirements. Elite diaries typically require level 80–91+ in multiple skills.*

### 💰 Combat Achievements (Reference)

| Tier | Tasks | Difficulty | Est. Time | DLC |
|------|-------|------------|-----------|-----|
| Easy | ~30 tasks | 2 | 20 hr | 💰 |
| Medium | ~50 tasks | 3 | 100 hr | 💰 |
| Hard | ~60 tasks | 4 | 300 hr | 💰 |
| Elite | ~50 tasks | 4 | 500 hr | 💰 |
| Master | ~40 tasks | 5 | 800 hr | 💰 |
| Grandmaster | ~20 tasks | 5 | 1,000+ hr | 💰 |

---

## DLC Inventory

OSRS has no traditional DLC. Instead, content access is gated by subscription status:

| Access Tier | Price | Content Summary | Skills | Quests | Bosses | Areas |
|-------------|-------|----------------|--------|--------|--------|-------|
| 🎮 F2P (Base Game) | Free | Full game with limited content | 15 skills | 22 quests (~44 QP) | 3 repeatable + 2 quest bosses | ~30% of world map |
| 💰 Members (Subscription) | ~$12.49/mo or bonds (in-game) | Full game | 23 skills (+8 exclusive) | 160+ quests (295+ QP) | 50+ bosses + 3 raids | 100% of world map |

**Bond Alternative:** Members access can be purchased with in-game gold via "Bonds" (~6–8M GP per 14 days of membership). A skilled F2P player earning ~80k GP/hour would need ~80–100 hours to buy a bond. This is impractical for new F2P players but relevant for long-term goals.

**Content Tagging Throughout This Report:**
- 🎮 = Free-to-Play content (no subscription needed)
- 💰 = Members content (active subscription or bond required)

---

## PvP Systems 🎮

### F2P PvP Content

| PvP Mode | Access | Difficulty | Est. Time to Participate | Notes | DLC |
|----------|--------|------------|------------------------|-------|-----|
| Wilderness PvP | Walk north of Edgeville ditch | 3 | 120 min (~40 combat) | Risk losing items on death. Skull system: attackers lose all on death. | 🎮 |
| PvP Worlds (F2P) | Log into designated worlds | 3 | 120 min (~40 combat) | All non-safe areas become PvP. Higher risk, more targets. | 🎮 |
| Last Man Standing | Ferox Enclave | 3 | 30 min | Battle royale with provided gear (no risk). Good PvP practice. | 🎮 |
| Clan Wars | Ferox Enclave | 1 | 20 min | Safe PvP in dedicated arenas. Free stat restoration portal. | 🎮 |

### F2P PvP Account Builds

| Build Type | Stats | Est. Time to Build | Difficulty | Notes |
|------------|-------|-------------------|------------|-------|
| Range 2H | 40 Ranged, 40 Strength, 1 Defence | 8 hr | 2 | Classic F2P PKing build; range into melee KO |
| Melee Pure | 40 Attack, 50+ Strength, 1 Defence | 10 hr | 2 | Low combat level, high damage output |
| F2P Tank | 40 Attack, 40 Strength, 40 Defence | 15 hr | 2 | Rune armor + rune scimitar, survival-focused |
| Mage Pure | 59 Magic, 1 Defence | 12 hr | 3 | Fire Blast combos; expensive in runes |
| Max F2P PKer | 99 all combat, 1 or 99 Defence | 600+ hr | 5 | Dominant in F2P Wilderness |

---

## Minigames 🎮

### F2P Minigames

| Minigame | Type | Difficulty | Est. Time (for reward) | Prerequisites | Key Rewards | DLC |
|----------|------|------------|----------------------|---------------|-------------|-----|
| Last Man Standing | PvP Battle Royale | 3 | 30 min (per match) | None | Cosmetic points | 🎮 |
| Clan Wars | PvP/Team Combat | 1 | 20 min | None | Free stat restore portal | 🎮 |
| Stronghold of Security | Dungeon Crawl | 2 | 30 min | Food for monsters | 10,000gp, Fancy/Fighting boots | 🎮 |

### 💰 Members Minigames (Reference)

| Minigame | Type | Difficulty | Est. Time (for key reward) | Key Rewards | DLC |
|----------|------|------------|--------------------------|-------------|-----|
| Fight Caves (TzTok-Jad) | Wave Survival | 4 | 90 min (per attempt) | **Fire Cape** | 💰 |
| Inferno (TzKal-Zuk) | Extreme Wave Survival | 5 | 120 min (per attempt, many failures) | **Infernal Cape** | 💰 |
| Pest Control | Co-op Defense | 2 | 15 hr (full Void set) | Void Knight armor | 💰 |
| Barbarian Assault | Co-op Waves | 3 | 5 hr | Fighter Torso | 💰 |
| Gauntlet / Corrupted Gauntlet | Solo Mini-Raid | 4/5 | 10–15 min per run | Crystal armor, Blade of Saeldor | 💰 |
| Barrows | PvM Chest Run | 3 | 10 min per run | Iban's staff, 50+ Magic | Barrows armor sets | 💰 |
| Nightmare Zone | Combat Grinding | 2 | Ongoing | 5+ quest bosses defeated | Imbue points, herb boxes | 💰 |
| Castle Wars | Capture the Flag | 2 | 20 min per match | None | Castle Wars cosmetics | 💰 |

---

## Task Generation Quick Reference

### Recommended Early-Game Tasks (0–2 hours in) 🎮

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Complete Tutorial Island + 5 starter quests | 5 QP earned | 60 min | 1 | Cook's Assistant, Restless Ghost, Sheep Shearer, Witch's Potion, X Marks the Spot |
| Clear all 4 floors of Stronghold of Security | Fancy boots + 10,000gp | 40 min | 2 | Bring food; good early cash injection |
| Reach total level 100 | Total level display | 60 min | 1 | ~7 average across 15 skills; sample everything |
| Complete Corsair Curse + kill 10 Ogress Warriors | Corsair Cove unlocked + GP earned | 90 min | 2 | Unlocks best F2P money-making area |
| Complete The Knight's Sword | 29 Smithing from 1 | 55 min | 2 | Biggest single XP reward in F2P |
| Earn 15 Quest Points (any combination) | 15 QP | 90 min | 1 | Focus on high-QP zero-req quests (Romeo & Juliet=5, Goblin Diplomacy=5, Ernest=4) |

### Recommended Mid-Game Tasks (2–6 hours in) 🎮

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Reach 32 Quest Points | Champions' Guild access | 4 hr | 2 | Required for Dragon Slayer I; combine quest runs efficiently |
| Reach combat level 40 | All F2P combat options available | 3 hr | 2 | Rune weapons/armor usable (40 Att/Def) |
| Complete Dragon Slayer I | Rune platebody equipped | 8 hr | 3 | F2P capstone quest; final boss Elvarg |
| Complete all zero-requirement quests (16 quests) | ~30 QP | 3 hr | 1 | Efficient quest run — no training needed |
| Reach total level 500 | Mid-game milestone | 5 hr (if focused) | 2 | Average ~33 across all 15 F2P skills |
| Kill Obor for the first time | Obor defeated | 3 hr | 2 | Farm Hill Giants for Giant key, then fight |
| Kill Bryophyta for the first time | Bryophyta defeated | 3 hr | 2 | Farm Moss Giants for Mossy key, then fight |

### Recommended Late-Game Tasks (6+ hours in) 🎮

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Complete ALL 22 F2P quests | Quest log complete | 12 hr | 3 | Includes all skill training for Dragon Slayer I |
| Reach total level 750 | ~50 average per skill | 60 hr | 3 | Significant investment in multiple skills |
| Earn first 99 (Cooking or Firemaking) | Skillcape equipped | 50 hr | 3 | Fastest F2P 99s; major visible achievement |
| Reach combat level 70 | Competent for all F2P content | 30 hr | 3 | Can comfortably farm Obor/Bryophyta |
| Earn 1,000,000 GP from Ogress Warriors | 1M GP in bank | 15 hr | 2 | ~80k GP/hour sustained; tests money-making efficiency |
| Build a PvP account and get 5 kills | 5 PvP kills in Wilderness | 15 hr | 4 | Requires specific build, PvP knowledge, risk management |

### Content to Avoid for Tasks 🎮

- **Any Members-only content (💰)** — requires active subscription
- **99 in slow skills for short tasks** — Runecrafting 99 (~250 hr), Prayer 99 (~100 hr + massive GP) are not feasible in racing windows
- **Max F2P total level** — ~1,500 hours; far exceeds task window
- **Rare boss drops** — Obor/Bryophyta unique drops are RNG-dependent (10–20+ kills); not reliably timed
- **Max combat level (126)** — ~600+ hours of F2P training
- **Bond purchase via GP** — 80–100 hours of F2P money-making; not a good racing task
- **Shield of Arrav** (requires partner) — dependency on another player makes timing unpredictable

---

## Completionist Summary

### F2P Completionist 🎮

| Category | Total | Early (0–2 hr) | Mid (2–10 hr) | Late (10+ hr) | Missable? |
|----------|-------|----------------|---------------|---------------|-----------|
| Quests | 22 | 16 (zero-req) | 5 (low-req) | 1 (Dragon Slayer I) | No |
| Quest Points | ~44 | ~30 | ~42 | 44 | No |
| F2P Skills (99) | 15 | 0 | 0 | 15 (50–250 hr each) | No |
| F2P Bosses (unique kills) | 5 | 0 | 3 (Delrith, Draynor, Obor) | 2 (Elvarg, Bryophyta) | No |
| F2P Minigames | 3 | 2 (Clan Wars, LMS) | 1 (Stronghold) | 0 | No |
| Skillcapes | 15 | 0 | 0 | 15 (each takes 50–250 hr) | No |

### Full Game Completionist (💰 Members)

| Category | Total | F2P Accessible | Members Only | Est. Time (All) | Missable? |
|----------|-------|---------------|-------------|-----------------|-----------|
| Skills (99) | 23 | 15 | 8 | ~2,000 hr | No |
| Quests | 160+ | 22 | 138+ | ~250 hr | No |
| Quest Points | 295+ | ~44 | ~251 | ~250 hr | No |
| Achievement Diary Tiers | 48 | 0 complete | 48 | ~1,000 hr | No |
| Combat Achievement Tasks | 500+ | 0 | 500+ | ~1,500 hr | No |
| Bosses | 50+ | 5 | 45+ | ~500 hr (first kills) | No |
| Raids | 3 | 0 | 3 | ~100 hr (first clears) | No |
| Pets | 50+ | 0 | 50+ | ~5,000+ hr (RNG) | No |
| Max Combat Level | 126 | Achievable | Faster with Members | ~200 hr (Members) / ~600 hr (F2P) | No |

---

## Sources

- [Old School RuneScape Wiki](https://oldschool.runescape.wiki) — Primary source for all game data (skills, quests, bosses, items)
- [OSRS Official Site](https://oldschool.runescape.com) — Official game information and news
- [OSRS Wiki — Quest List](https://oldschool.runescape.wiki/w/Quests) — Complete quest database with requirements
- [OSRS Wiki — Achievement Diary](https://oldschool.runescape.wiki/w/Achievement_Diary) — Diary requirements and rewards
- [OSRS Wiki — Free-to-play](https://oldschool.runescape.wiki/w/Free-to-play) — F2P content overview
- [OSRS Wiki — Bosses](https://oldschool.runescape.wiki/w/Boss) — Boss statistics, drops, and strategies
- [HowLongToBeat — Old School RuneScape](https://howlongtobeat.com) — Completion time estimates
- [Speedrun.com — OSRS](https://www.speedrun.com/osrs) — Speedrun categories and records
- [OSRS Wiki — Skill Training Guides](https://oldschool.runescape.wiki/w/Skill_training_guides) — XP rates and methods per skill

---

*Report generated with F2P focus. All F2P content tagged 🎮; Members content tagged 💰 and documented in summary sections for completeness. Time estimates assume a skilled, focused player using efficient F2P methods (not AFK) without glitches or exploits.*
