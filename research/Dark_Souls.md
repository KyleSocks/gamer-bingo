# Dark Souls - Research Report

> **Platforms:** PC (Steam), PlayStation 3/4, Xbox 360/One, Nintendo Switch (Remastered)
> **DLC Scope:** 🎮 Base game + 🆓 Artorias of the Abyss DLC (included in Prepare to Die Edition / Remastered)
> **Game Type:** Story-Driven / Action RPG
> **Report Date:** 2026-02-28
> **Series:** Soulsborne / FromSoftware

---

## Overview

Dark Souls (2011) is an action RPG developed by FromSoftware, directed by Hidetaka Miyazaki. Set in the dying kingdom of Lordran, players control an Undead cursed to resurrect endlessly. The game is famous for its punishing difficulty, interconnected open world, cryptic environmental storytelling, and deeply rewarding combat. It is the spiritual successor to Demon's Souls and spawned the "Soulslike" genre. Dark Souls Remastered (2018) includes improved graphics and the Artorias of the Abyss DLC.

---

## 🆕 Timing Overview

| Metric | Time | Source |
|--------|------|--------|
| Main Story | 29 hr | HowLongToBeat |
| Main + Extras | 45 hr | HowLongToBeat |
| Completionist | 70 hr | HowLongToBeat |
| Artorias DLC Only | 6 hr | Community estimates |
| Speedrun (Any% Glitchless) | 50 min | speedrun.com |
| Speedrun (Any% Glitched) | 20 min | speedrun.com |
| Speedrun (All Bosses) | 58 min | speedrun.com |

---

## Character Creation

### Starting Classes

| Class | Level | VIT | ATT | END | STR | DEX | RES | INT | FAI | Best For |
|-------|-------|-----|-----|-----|-----|-----|-----|-----|-----|----------|
| **Warrior** | 4 | 11 | 8 | 12 | 13 | 13 | 11 | 9 | 9 | Melee beginners |
| **Knight** | 5 | 14 | 10 | 10 | 11 | 11 | 10 | 9 | 11 | High HP start |
| **Wanderer** | 3 | 10 | 11 | 10 | 10 | 14 | 12 | 11 | 8 | DEX builds |
| **Thief** | 5 | 9 | 11 | 9 | 9 | 15 | 10 | 12 | 11 | Master Key free |
| **Bandit** | 4 | 12 | 8 | 14 | 14 | 9 | 11 | 8 | 10 | STR builds |
| **Hunter** | 4 | 11 | 9 | 11 | 12 | 14 | 11 | 9 | 9 | Ranged start |
| **Sorcerer** | 3 | 8 | 15 | 8 | 9 | 11 | 8 | 15 | 8 | Magic builds |
| **Pyromancer** | 1 | 10 | 12 | 11 | 12 | 9 | 12 | 10 | 8 | Lowest level; pyro |
| **Cleric** | 2 | 11 | 11 | 9 | 12 | 8 | 11 | 8 | 14 | Faith/Miracles |
| **Deprived** | 6 | 11 | 11 | 11 | 11 | 11 | 11 | 11 | 11 | Challenge runs |

### Starting Gifts

| Gift | Effect | Recommendation |
|------|--------|----------------|
| **Master Key** 🔑 | Opens many locked doors; sequence breaks possible | **Best for experienced players** |
| **Tiny Being's Ring** | +5% HP | Decent early boost |
| **Firebombs (x10)** | Ranged fire damage | Good for Asylum Demon |
| **Black Firebombs (x10)** | Stronger firebombs; can kill Asylum Demon early | Niche |
| **Twin Humanities** | 2 Humanity | Minor souls boost |
| **Pendant** | Does nothing (or does it?) | Meme item |
| **Old Witch's Ring** | Lets you talk to the Fair Lady | Required for lore |

**Note:** Thief class gets Master Key free, allowing a different gift pick.

---

## Core Systems

### Estus Flask & Kindling

| Mechanic | Details |
|----------|---------|
| **Starting Estus** | 5 charges (heals ~50% HP each) |
| **Kindling** | Spend 1 Humanity at bonfire → +5 Estus (max 10) |
| **Rite of Kindling** | From Pinwheel; allows kindling to 15/20 Estus |
| **Firekeeper Souls** | Upgrade flask potency at Firekeepers (3 in base game) |

### Humanity System

| Mechanic | Details |
|----------|---------|
| **Soft Humanity** | Counter in top-left (0-99); increases Item Discovery |
| **Hard Humanity** | Consumable item in inventory |
| **Reverse Hollowing** | Spend 1 Humanity at bonfire → Human form |
| **Human Form Benefits** | Can summon help; can be invaded; can kindle |

### Soul Level & Stats

| Stat | Effect | Soft Cap |
|------|--------|----------|
| **Vitality (VIT)** | HP | 40 |
| **Attunement (ATT)** | Spell slots | 50 |
| **Endurance (END)** | Stamina + Equip Load | 40 |
| **Strength (STR)** | Weapon damage (heavy) | 40 |
| **Dexterity (DEX)** | Weapon damage (fast) + cast speed | 40 |
| **Resistance (RES)** | Poison/toxic resist | N/A (don't level) |
| **Intelligence (INT)** | Sorcery damage | 50 |
| **Faith (FAI)** | Miracle damage | 50 |

---

## 🆕 Progression Dependency Graph

**Line notation:**
```
────────►  Solid = REQUIRED
─ ─ ─ ─►  Dashed = OPTIONAL  
· · · · ►  Dotted = SEQUENCE BREAK
```

```
GAME START (Northern Undead Asylum)
    │
    ▼
Asylum Demon ────────────────────► Escape to Firelink Shrine [REQUIRED]
    │
    ▼
FIRELINK SHRINE (Central Hub)
    │
    ├──► Undead Burg (main path) [REQUIRED]
    │        │
    │        ▼
    │    Taurus Demon ───────────► Access to Undead Parish [REQUIRED]
    │        │
    │        ▼
    │    Undead Parish [REQUIRED]
    │        │
    │        ▼
    │    Bell Gargoyles ─────────► RING FIRST BELL [REQUIRED]
    │
    ├ ─ ─ ─► Darkroot Garden ──── ─ ─► Moonlight Butterfly [OPTIONAL]
    │            │
    │            ├ ─ ─► Darkroot Basin ─ ─► Sif [REQUIRED for Four Kings]
    │            │
    │            └ ─ ─► Sif Arena (via Crest of Artorias) [REQUIRED for Abyss Ring]
    │
    ├ ─ ─ ─► Catacombs (accessible early, not recommended) [OPTIONAL early]
    │            │
    │            └──► Pinwheel ──► Rite of Kindling [OPTIONAL but recommended]
    │
    └ · · · · ► Valley of Drakes (Master Key) [SEQUENCE BREAK]
                 │
                 · · · · ► Blighttown back entrance [SEQUENCE BREAK — skips Capra + Depths]
    
AFTER FIRST BELL
    │
    └──► Lower Undead Burg [REQUIRED without Master Key]
             │
             ▼
         Capra Demon ────────────► Key to The Depths [REQUIRED without Master Key]
             │
             ▼
         The Depths [REQUIRED without Master Key]
             │
             ▼
         Gaping Dragon ──────────► Key to Blighttown [REQUIRED without Master Key]
             │
             ▼
         Blighttown [REQUIRED]
             │
             ▼
         Quelaag ────────────────► RING SECOND BELL [REQUIRED]
    
BOTH BELLS RUNG → Sen's Fortress Opens
    │
    ▼
Sen's Fortress (trap gauntlet) [REQUIRED]
    │
    ▼
Iron Golem ──────────────────────► Transport to Anor Londo [REQUIRED]
    │
    ▼
ANOR LONDO [REQUIRED]
    │
    ├──► Ornstein & Smough ──────► Lordvessel (warping enabled) [REQUIRED]
    │
    ├ ─ ─ ─► Dark Sun Gwyndolin [OPTIONAL]
    │
    └ ─ ─ ─► Painted World (requires Peculiar Doll) [OPTIONAL]
                 └ ─ ─► Crossbreed Priscilla [OPTIONAL]
    
PLACE LORDVESSEL (choice: Frampt or Kaathe)
    │
    ▼
ACQUIRE 4 LORD SOULS (any order): [ALL REQUIRED]
    ├──► Catacombs → Tomb of the Giants → Gravelord Nito
    ├──► Duke's Archives → Crystal Cave → Seath the Scaleless
    │        └ ─ ─► Broken Pendant → Oolacile DLC [OPTIONAL - 🆓 DLC]
    │                   ├──► Sanctuary Guardian → Artorias → Manus
    │                   └ ─ ─► Black Dragon Kalameet [OPTIONAL]
    ├──► New Londo Ruins → Four Kings (requires Abyss Ring from Sif)
    └──► Demon Ruins → Ceaseless → Firesage → Centipede → Lost Izalith → Bed of Chaos
    
ALL LORD SOULS → Kiln of the First Flame Opens [REQUIRED]
    │
    ▼
Gwyn, Lord of Cinder [REQUIRED]
    │
    ▼
ENDING (Link Fire or Dark Lord)
```

### Key Abilities and What They Unlock

| Ability/Item | How to Obtain | Unlocks | Required? |
|---|---|---|---|
| Lordvessel | Defeat O&S in Anor Londo (480 min) | Warping between bonfires; access to Lord Soul areas | Yes |
| Covenant of Artorias | Defeat Great Grey Wolf Sif (180 min) | Entry to the Abyss for Four Kings fight | Yes |
| Orange Charred Ring | Defeat Centipede Demon (600 min) | Walking through lava in Lost Izalith | Yes |
| Rite of Kindling | Defeat Pinwheel (420 min) | Kindle bonfires to 15/20 Estus | No (but highly recommended) |
| Master Key | Starting gift OR Thief class default | Valley of Drakes, Blighttown backdoor, Havel's tower, New Londo shortcut | No (sequence break enabler) |
| Peculiar Doll | Return to Undead Asylum (300 min) | Access to Painted World of Ariamis | No (optional area) |
| Broken Pendant | Crystal Golem in Duke's Archives (660 min) | Access to Oolacile / Artorias of the Abyss DLC | No (🆓 DLC access) |
| Crest of Artorias | Buy from Andre for 20,000 souls (90 min) | Shortcut through Darkroot to Sif arena | No (convenience) |
| Key to Depths | Defeat Capra Demon (120 min) | Opens The Depths | Yes (without Master Key) |
| Blighttown Key | Defeat Gaping Dragon (150 min) | Opens Blighttown front entrance | Yes (without Master Key) |

---

## 🆕 Sequence Breaks (Glitchless)

| Sequence Break | What It Skips | How to Execute | Difficulty | Time Saved |
|---|---|---|---|---|
| Master Key → Blighttown backdoor | Capra Demon, Depths, Gaping Dragon | Select Master Key as starting gift. From Firelink, descend to New Londo Ruins, take elevator to Valley of Drakes, enter Blighttown from the back entrance near Quelaag | 2 | 90 min |
| Master Key → Valley of Drakes early | Lower Undead Burg traversal | Use Master Key from New Londo entrance to reach Valley of Drakes, then climb up to Darkroot Basin | 1 | 30 min |
| Master Key → Havel's Tower shortcut | Walking through Darkroot Basin the long way | Use Master Key to unlock Havel's tower door from Undead Burg side, defeat Havel, exit to Darkroot Basin directly | 2 | 15 min |
| Early Pinwheel / Rite of Kindling | Normal late-game Pinwheel timing | Go to Catacombs from Firelink immediately; rush past skeletons to Pinwheel (very easy boss). Return via homeward bone | 3 | N/A (reorder; gains Rite of Kindling ~400 min early) |
| Quelaag before first bell | Normal Burg → Parish → Gargoyles route | Master Key → Valley of Drakes → Blighttown back → Quelaag. Ring second bell before first | 2 | Reorders progression (ring bells in either order) |
| Early Darkroot via Master Key + Basin | Normal route through Parish to Garden | Master Key → Havel's Tower → Darkroot Basin → Darkroot Garden. Access Sif, Moonlight Butterfly, and Forest Hunters early | 2 | 30 min |

*Difficulty: 1=trivial, 2=easy, 3=moderate, 4=hard, 5=extreme (near frame-perfect)*

**Note:** The Master Key starting gift is the single most impactful sequence break enabler in Dark Souls. It allows skipping roughly 30-40% of the early-to-mid game required path. Thief class gets Master Key free, allowing a second gift selection.

---

## Story Progression

### Area/Chapter Breakdown with Timing

| Area | Est. Time | Difficulty | Prerequisites | Key Content | Required? | DLC |
|------|-----------|------------|---------------|-------------|-----------|-----|
| Northern Undead Asylum | 15 min | 1 | None | Tutorial; Asylum Demon | Yes | 🎮 |
| Firelink Shrine | 30 min | — | Escape Asylum | Hub; NPCs; bonfire | Yes | 🎮 |
| Undead Burg | 45 min | 2 | None | First real area; Taurus Demon | Yes | 🎮 |
| Undead Parish | 90 min | 2 | Defeat Taurus | Andre the Blacksmith; Bell Gargoyles; First Bell | Yes | 🎮 |
| Lower Undead Burg | 120 min | 3 | Parish access OR Master Key | Capra Demon; Key to Depths | Yes (skippable with Master Key) | 🎮 |
| Darkroot Garden | 120 min | 3 | Undead Parish OR Master Key + Basin | Forest Hunters; Moonlight Butterfly arena | No | 🎮 |
| Darkroot Basin | 150 min | 3 | Garden OR Valley of Drakes | Havel; Hydra; Sif arena | Yes (for Sif/Abyss Ring) | 🎮 |
| The Depths | 150 min | 3 | Key to Depths (Capra) | Gaping Dragon; Blighttown Key; Laurentius | Yes (skippable with Master Key) | 🎮 |
| Blighttown | 240 min | 4 | Depths Key OR Master Key backdoor | Quelaag; Quelana; Power Within | Yes | 🎮 |
| Sen's Fortress | 330 min | 4 | Both Bells rung | Trap gauntlet; Iron Golem | Yes | 🎮 |
| Anor Londo | 480 min | 4 | Iron Golem defeated | Lordvessel; O&S; Giant Blacksmith | Yes | 🎮 |
| Painted World of Ariamis | 540 min | 3 | Peculiar Doll (return to Asylum) | Crossbreed Priscilla; Dark Ember; Souvenirs | No | 🎮 |
| The Catacombs | 420 min | 3 | None (accessible from Firelink) | Pinwheel; Rite of Kindling; Vamos | Yes (path to Nito) | 🎮 |
| Tomb of the Giants | 570 min | 4 | Catacombs cleared; Lordvessel | Very dark; Patches; Gravelord Nito | Yes (Lord Soul) | 🎮 |
| New Londo Ruins | 570 min | 4 | Lordvessel; Covenant of Artorias (Sif) | Drain water; Four Kings; Very Large Ember | Yes (Lord Soul) | 🎮 |
| Demon Ruins | 540 min | 3 | Quelaag defeated | Ceaseless Discharge; Demon Firesage; Centipede Demon | Yes (path to Izalith) | 🎮 |
| Lost Izalith | 660 min | 3 | Centipede Demon; Orange Charred Ring | Bed of Chaos; Solaire quest | Yes (Lord Soul) | 🎮 |
| Duke's Archives | 630 min | 4 | Lordvessel | Big Hat Logan; Crystal Cave; Seath | Yes (Lord Soul) | 🎮 |
| Kiln of the First Flame | 840 min | 4 | All 4 Lord Souls | Black Knights; Gwyn, Lord of Cinder | Yes | 🎮 |
| 🆓 Oolacile (DLC) | 720 min | 5 | Broken Pendant (Duke's Archives) | 4 DLC bosses; new spells/weapons; PvP arena | No (DLC) | 🆓 |

*Note: Est. Time is cumulative from fresh save. Times for required areas contribute to main story progression. Optional areas are documented but NOT included in main story time.*

### Story Summary

Dark Souls follows the Chosen Undead, an undead warrior who escapes the Northern Undead Asylum and arrives in the decaying kingdom of Lordran. The central quest is to succeed Lord Gwyn by linking the First Flame or ushering in an Age of Dark. To reach the Kiln of the First Flame, the player must ring two Bells of Awakening (one above in Undead Parish, one below in Blighttown), traverse Sen's Fortress to reach Anor Londo, defeat Ornstein & Smough to obtain the Lordvessel, then collect four Lord Souls from Gravelord Nito, Seath the Scaleless, the Four Kings, and the Bed of Chaos. The story is told almost entirely through item descriptions, environmental details, and sparse NPC dialogue.

### Endings

| Ending | Trigger | Difficulty to Achieve |
|--------|---------|----------------------|
| Link the Fire | Touch the bonfire after defeating Gwyn | 1 (default ending) |
| Dark Lord | Walk out of the arena after defeating Gwyn; or place Lordvessel with Kaathe | 2 (must find Kaathe or know to leave) |

---

## Bosses

### Required Story Bosses

*Times are cumulative from fresh save and included in main story progression.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| Asylum Demon | Northern Undead Asylum | 1 | 15 min | None | Big Pilgrim's Key | 🎮 |
| Taurus Demon | Undead Burg | 2 | 45 min | None | 3000 souls; Homeward Bone | 🎮 |
| Bell Gargoyles | Undead Parish | 3 | 90 min | Taurus Demon | First Bell rings | 🎮 |
| Capra Demon | Lower Undead Burg | 3 | 120 min | Parish access OR Master Key | Key to Depths | 🎮 |
| Gaping Dragon | The Depths | 2 | 150 min | Key to Depths | Blighttown Key | 🎮 |
| Great Grey Wolf Sif | Darkroot Garden | 3 | 180 min | Crest of Artorias OR backdoor | Covenant of Artorias (Abyss Ring) | 🎮 |
| Chaos Witch Quelaag | Blighttown | 3 | 240 min | Depths Key or Valley of Drakes access | Soul of Quelaag; Second Bell | 🎮 |
| Iron Golem | Sen's Fortress | 2 | 330 min | Both Bells rung | Core of Iron Golem; Anor Londo access | 🎮 |
| Ornstein & Smough | Anor Londo | 5 | 480 min | Sen's Fortress cleared | Lordvessel; Leo Ring OR Soul | 🎮 |
| Pinwheel | Catacombs | 1 | 420 min | None | Rite of Kindling; Mask | 🎮 |
| Gravelord Nito | Tomb of the Giants | 3 | 570 min | Lordvessel | Lord Soul | 🎮 |
| Ceaseless Discharge | Demon Ruins | 2 | 510 min | Quelaag defeated | Gold-Hemmed Set access | 🎮 |
| Demon Firesage | Demon Ruins | 2 | 530 min | Ceaseless Discharge | Path forward | 🎮 |
| Centipede Demon | Demon Ruins | 3 | 550 min | Demon Firesage | Orange Charred Ring | 🎮 |
| Bed of Chaos | Lost Izalith | 3 | 660 min | Centipede Demon; Orange Charred Ring | Lord Soul | 🎮 |
| Seath the Scaleless | Duke's Archives | 3 | 630 min | Lordvessel | Bequeathed Lord Soul Shard | 🎮 |
| Four Kings | New Londo Ruins | 4 | 570 min | Covenant of Artorias (from Sif); drain water | Bequeathed Lord Soul Shard | 🎮 |
| Gwyn, Lord of Cinder | Kiln of First Flame | 4 | 840 min | All 4 Lord Souls | Soul of Gwyn; triggers ending | 🎮 |

*Note: Capra Demon and Gaping Dragon are skippable with Master Key (sequence break), but are required on the standard path.*

### Optional Bosses

*Times are cumulative from fresh save but NOT included in main story time.*

| Boss | Location | Difficulty | Est. Time | Prerequisites | Rewards | DLC |
|------|----------|------------|-----------|---------------|---------|-----|
| Moonlight Butterfly | Darkroot Garden | 2 | 120 min | Undead Parish access | Divine Ember; Soul of the Moonlight Butterfly | 🎮 |
| Stray Demon | Northern Undead Asylum (return) | 3 | 360 min | Return via crow from Firelink | Titanite Slab | 🎮 |
| Dark Sun Gwyndolin | Anor Londo | 2 | 540 min | Darkmoon Seance Ring OR kill Gwynevere | Brass Set; Soul of Gwyndolin | 🎮 |
| Crossbreed Priscilla | Painted World of Ariamis | 2 | 540 min | Peculiar Doll (return to Asylum) | Priscilla's Dagger/Soul | 🎮 |
| Sanctuary Guardian | Royal Wood (DLC) | 4 | 700 min | Broken Pendant (Duke's Archives) | Guardian Soul | 🆓 |
| Knight Artorias | Oolacile Colosseum (DLC) | 5 | 750 min | Sanctuary Guardian | Soul of Artorias | 🆓 |
| Manus, Father of the Abyss | Chasm of the Abyss (DLC) | 5 | 810 min | Knight Artorias | Soul of Manus | 🆓 |
| Black Dragon Kalameet | Royal Wood (DLC) | 5 | 810 min | Gough shoots Kalameet down | Calamity Ring; Obsidian GS (tail cut) | 🆓 |

### Boss Difficulty Breakdown
- **Difficulty 1:** Pinwheel, Asylum Demon
- **Difficulty 2:** Moonlight Butterfly, Gaping Dragon, Iron Golem, Ceaseless Discharge, Gwyndolin, Priscilla, Taurus, Demon Firesage
- **Difficulty 3:** Bell Gargoyles, Capra Demon, Sif, Quelaag, Nito, Seath, Stray Demon, Centipede, Bed of Chaos
- **Difficulty 4:** Four Kings, Gwyn, Sanctuary Guardian
- **Difficulty 5:** Ornstein & Smough, Artorias, Manus, Kalameet

---

## Key Items

### Progression-Critical Items

| Item | Location | Time to Acquire | Effect | DLC |
|------|----------|-----------------|--------|-----|
| Lordvessel | Anor Londo (after O&S) | 480 min | Enables warping; required for Lord Souls | 🎮 |
| Covenant of Artorias | Sif drop | 180 min | Allows entry to Abyss (Four Kings) | 🎮 |
| Orange Charred Ring | Centipede Demon | 550 min | Allows walking in lava | 🎮 |
| Peculiar Doll | Undead Asylum (return) | 300 min | Access to Painted World | 🎮 |
| Key to Depths | Capra Demon | 120 min | Opens Depths door | 🎮 |
| Blighttown Key | Gaping Dragon | 150 min | Opens Blighttown door | 🎮 |
| Crest of Artorias | Andre (20,000 souls) | 90 min | Opens Darkroot shortcut to Sif | 🎮 |
| Broken Pendant | Duke's Archives (Crystal Golem) | 660 min | Access to DLC | 🆓 |
| Rite of Kindling | Pinwheel | 420 min | Kindle bonfires past 10 Estus | 🎮 |

### Embers (Blacksmith Ascension)

| Ember | Location | Time | Unlocks | DLC |
|-------|----------|------|---------|-----|
| Large Ember | The Depths | 150 min | +6 to +10 Standard | 🎮 |
| Very Large Ember | New Londo Ruins | 550 min | +11 to +15 Standard | 🎮 |
| Divine Ember | Moonlight Butterfly | 120 min | Divine path | 🎮 |
| Large Divine Ember | Tomb of Giants | 570 min | Divine +6 to +10 | 🎮 |
| Dark Ember | Painted World | 540 min | Occult path | 🎮 |
| Large Magic Ember | Duke's Archives | 630 min | Magic +6 to +10; Enchanted | 🎮 |
| Large Flame Ember | Demon Ruins | 540 min | Fire +6 to +10 | 🎮 |
| Chaos Flame Ember | Demon Ruins | 510 min | Chaos path | 🎮 |
| Crystal Ember | Duke's Archives | 630 min | Crystal path | 🎮 |

---

## Blacksmiths

| Blacksmith | Location | Time to Reach | Specialization |
|------------|----------|---------------|----------------|
| **Andre of Astora** | Undead Parish | 60 min | Standard, Raw, Divine, Occult |
| **Giant Blacksmith** | Anor Londo | 450 min | Lightning, Crystal, Boss Weapons |
| **Rickert of Vinheim** | New Londo (no drain) | 30 min | Magic, Enchanted |
| **Vamos** | Catacombs | 420 min | Fire, Chaos |

---

## Weapons and Upgrades

### Upgrade Paths

| Path | Blacksmith | Material | Max | Effect |
|------|------------|----------|-----|--------|
| **Standard** | Andre | Titanite | +15 | Pure physical scaling |
| **Raw** | Andre | Large Titanite | +5 | High base, no scaling |
| **Divine** | Andre | Green Titanite | +10 | Faith scaling; kills skeletons |
| **Occult** | Andre | White Titanite | +5 | Faith scaling; bonus vs gods |
| **Magic** | Rickert | Green Titanite | +10 | INT scaling |
| **Enchanted** | Rickert | Blue Titanite | +5 | Higher INT scaling |
| **Fire** | Vamos | Green Titanite | +10 | Fire damage, no scaling |
| **Chaos** | Vamos | Red Titanite | +5 | Fire + humanity scaling |
| **Lightning** | Giant | Titanite Chunks | +5 | Lightning damage, no scaling |
| **Crystal** | Giant | Titanite Chunks | +5 | High damage, cannot repair |
| **Boss Weapons** | Giant | Boss Soul + weapon | Unique | Unique movesets |

### Boss Soul Weapons

| Boss Soul | Weapons Created | Notes |
|-----------|-----------------|-------|
| Soul of Quelaag | Quelaag's Furysword, Chaos Blade | Need 2 souls for both (NG+) |
| Soul of Sif | Greatsword of Artorias, Cursed GS, Greatshield | Need 3 souls for all (NG++) |
| Soul of Gwyndolin | Darkmoon Bow, Tin Darkmoon Catalyst | Need 2 souls |
| Soul of Priscilla | Lifehunt Scythe | 1 soul |
| Soul of Ornstein | Dragonslayer Spear | Must kill Smough first |
| Soul of Smough | Smough's Hammer | Must kill Ornstein first |
| Core of Iron Golem | Golem Axe, Dragon Bone Fist | Need 2 souls |
| Soul of Moonlight Butterfly | Moonlight Butterfly Horn, Crystal Ring Shield | Need 2 souls |
| Soul of Gwyn | Great Lord Greatsword, Sunlight Spear (covenant) | 1 soul |

### Tail-Cut Weapons

| Boss | Tail Weapon | Difficulty to Obtain |
|------|-------------|---------------------|
| Bell Gargoyles | Gargoyle Tail Axe | 2 |
| Gaping Dragon | Dragon King Greataxe | 2 |
| Crossbreed Priscilla | Priscilla's Dagger | 3 |
| Seath the Scaleless | Moonlight Greatsword | 4 |
| Sanctuary Guardian | Guardian Tail | 3 |
| Black Dragon Kalameet | Obsidian Greatsword | 5 |

---

## Magic Systems

### Sorceries (24 Total for Achievement) 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early (Rickert/Griggs) | 8 | Free Griggs from Lower Burg; visit Rickert in New Londo | 30 min | 30 min | 60 min |
| Mid (Logan — Sen's Fortress) | 6 | Free Big Hat Logan from Sen's cage | 330 min | 30 min | 360 min |
| Late (Logan — Duke's Archives) | 6 | Logan relocates to Duke's Archives study | 630 min | 70 min | 700 min |
| Post-Logan (drops) | 4 | Logan goes hollow; kill him in Crystal Cave | 700 min | 50 min | 750 min |
| **Total** | **24** | All above | **700 min** | **180 min** | **~12.5 hours** |

### Miracles (23 Total for Achievement) 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early (Petrus) | 4 | Firelink Shrine; talk to Petrus | 0 min | 30 min | 30 min |
| Mid (Rhea — Undead Parish) | 6 | Rescue Rhea from Tomb of Giants; buy before Petrus kills her | 540 min | 60 min | 600 min |
| Covenant (Warriors of Sunlight +2) | 2 | 80 Sunlight Medals (co-op or farming) | 60 min | 600+ min | 10+ hours |
| Covenant (Blade of the Darkmoon) | 1 | 10 Souvenirs of Reprisal (PvP or farming) | 540 min | 300+ min | 5+ hours |
| Covenant (Gravelord Servant) | 1 | 10 Eyes of Death | 420 min | 180+ min | 3+ hours |
| Boss Soul (Gwyn) | 1 | Soul of Gwyn + Warriors of Sunlight covenant | 840 min | 60 min | 900 min |
| **Total** | **23** | All covenants maxed + Gwyn soul | **840 min** | **1200+ min** | **20+ hours** |

*Note: Miracles require the most grinding of any spell category due to covenant rank requirements.*

### Pyromancies (20 Total for Achievement) 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early (Laurentius) | 6 | Free Laurentius from Depths barrel | 120 min | 30 min | 150 min |
| Mid (Quelana — Blighttown) | 8 | Upgrade Pyromancy Flame to +10; Quelana appears | 240 min | 60 min | 300 min |
| Covenant (Chaos Servant +2) | 2 | Give 30 Humanity to the Fair Lady | 240 min | 180+ min | 3+ hours |
| Eingyi (egg head) | 2 | Get Egg Head status via Egg Vermifuge | 240 min | 60 min | 300 min |
| **Total** | **20** | All above | **240 min** | **330+ min** | **8-10 hours** |

---

## Covenants (9 Total)

| Covenant | Location | Time | Leader | Join Requirement | Max Rank Reward | Grinding? | DLC |
|----------|----------|------|--------|------------------|-----------------|-----------|-----|
| Way of White | Asylum/Parish | 30 min | Petrus | Talk to Petrus | Co-op priority | No | 🎮 |
| Princess's Guard | Anor Londo | 480 min | Gwynevere | Talk to Gwynevere | Bountiful Sunlight | No | 🎮 |
| Warrior of Sunlight | Undead Burg | 60 min | Altar | 25 Faith (or -5 per co-op) | Great Lightning Spear | Yes (medals) | 🎮 |
| Darkwraith | New Londo | 570 min | Kaathe | Place Lordvessel with Kaathe | Dark Hand; Red Eye Orb | Yes (humanity) | 🎮 |
| Blade of the Darkmoon | Anor Londo | 540 min | Gwyndolin | Darkmoon Seance Ring | Darkmoon Blade miracle | Yes (souvenirs) | 🎮 |
| Forest Hunter | Darkroot Garden | 120 min | Alvina | Speak to Alvina | Cat Covenant Ring | No | 🎮 |
| Chaos Servant | Quelaag's Domain | 250 min | Fair Lady | Give humanity | Chaos Storm; Shortcut | Yes (30 humanity) | 🎮 |
| Gravelord Servant | Catacombs | 420 min | Nito's coffin | Lie in coffin with Eye | Gravelord Sword Dance | Yes (eyes) | 🎮 |
| Path of the Dragon | Ash Lake | 360 min | Everlasting Dragon | Reach Ash Lake | Dragon Torso/Head Stone | Yes (dragon scales) | 🎮 |

---

## 🆕 Collectables by Accessibility Tier

### Titanite Slabs 🎮 (Per Playthrough)

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Mid-Game (Stray Demon) | 1 | Return to Asylum via Firelink crow | 300 min | 60 min | 360 min |
| Late-Game (Siegmeyer quest) | 1 | Complete full Siegmeyer questline through Ash Lake | 540 min | 60 min | 600 min |
| Late-Game (Kalameet arena) 🆓 | 1 | Access Oolacile DLC; reach Kalameet's arena | 780 min | 60 min | 840 min |
| Farming (Darkwraiths) | ∞ | New Londo Ruins drained; 10 Humanity for Item Discovery | 550 min | 60+ min per slab (~0.3% drop) | 610+ min |
| **Guaranteed Total** | **3** | All above | **780 min** | **180 min** | **~14 hours** |

### Firekeeper Souls (5 Total) 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early Game | 1 | Undead Parish accessible | 60 min | 30 min | 90 min |
| Mid-Game | 1 | Blighttown accessible | 210 min | 30 min | 240 min |
| After Lordvessel | 3 | Anor Londo, New Londo, Duke's Archives accessible | 480 min | 180 min | 660 min |
| **Total** | **5** | Lordvessel + all Lord Soul areas | **480 min** | **240 min** | **~11 hours** |

*Note: Each Firekeeper Soul upgrades Estus Flask potency when given to a Firekeeper. Using one to reverse hollowing wastes it permanently.*

### Unique Rings 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early Game (Burg/Parish/Basin) | 3 | Havel's Ring, Ring of FaP, Bellowing Dragoncrest | 60 min | 60 min | 120 min |
| Mid-Game (Forest/Blighttown) | 1 | Dark Wood Grain Ring (Shiva's bodyguard) | 150 min | 50 min | 200 min |
| After O&S | 2 | Leo Ring, Hawk Ring (Anor Londo) | 450 min | 30 min | 480 min |
| **Key Rings** | **6** | All above | **450 min** | **140 min** | **~8 hours** |

### Embers 🎮

| Accessibility Tier | Count | Requirements | Time to Unlock Tier | Time to Collect Tier | Cumulative Total |
|--------------------|-------|--------------|---------------------|---------------------|------------------|
| Early Game (Divine, Standard) | 2 | Undead Parish / Moonlight Butterfly | 90 min | 30 min | 120 min |
| Mid-Game (Large, Chaos Flame, Large Flame) | 3 | Depths, Demon Ruins | 150 min | 390 min | 540 min |
| After Lordvessel (Very Large, Dark, Large Divine, Large Magic, Crystal) | 4 | New Londo drained; Painted World; Tomb; Duke's | 480 min | 150 min | 630 min |
| **Total** | **9** | All Lord Soul areas accessible | **480 min** | **570 min** | **~10.5 hours** |

---

## Achievements (41 Total)

### Story Achievements (16)

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| Enkindle | Light bonfire flame | 1 | 5 min | No | 🎮 |
| Estus Flask | Acquire Estus Flask | 1 | 10 min | No | 🎮 |
| Reach Lordran | Arrive in Lordran | 1 | 30 min | No | 🎮 |
| Ring the Bell (Undead Church) | Ring first bell | 2 | 90 min | No | 🎮 |
| Ring the Bell (Quelaag's Domain) | Ring second bell | 3 | 240 min | No | 🎮 |
| Reach Anor Londo | Arrive in Anor Londo | 3 | 420 min | No | 🎮 |
| Lordvessel | Acquire the Lordvessel | 4 | 480 min | No | 🎮 |
| Rite of Kindling | Acquire Rite of Kindling | 2 | 420 min | No | 🎮 |
| Art of Abysswalking | Acquire Covenant of Artorias | 3 | 180 min | No | 🎮 |
| Defeat Seath the Scaleless | Defeat Seath | 3 | 630 min | No | 🎮 |
| Defeat Bed of Chaos | Defeat Bed of Chaos | 3 | 660 min | No | 🎮 |
| Defeat Gravelord Nito | Defeat Nito | 3 | 570 min | No | 🎮 |
| Defeat the Four Kings | Defeat Four Kings | 4 | 570 min | No | 🎮 |
| Defeat Gwyn, Lord of Cinder | Defeat Gwyn | 4 | 840 min | No | 🎮 |
| To Link the Fire | Link the Fire ending | 4 | 840 min | Yes (per playthrough — one ending per run) | 🎮 |
| Dark Lord | Dark Lord ending | 4 | 840 min | Yes (per playthrough — one ending per run) | 🎮 |

### Covenant Achievements (9)

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| Way of White | Discover covenant | 1 | 30 min | No | 🎮 |
| Princess's Guard | Discover covenant | 3 | 480 min | Yes (killing Gwynevere locks it) | 🎮 |
| Warrior of Sunlight | Discover covenant | 2 | 60 min | No | 🎮 |
| Darkwraith | Discover covenant | 4 | 570 min | Yes (must place Lordvessel with Kaathe) | 🎮 |
| Blade of the Darkmoon | Discover covenant | 3 | 540 min | Yes (killing Gwyndolin locks it) | 🎮 |
| Forest Hunter | Discover covenant | 2 | 120 min | Yes (killing Alvina locks it) | 🎮 |
| Chaos Servant | Discover covenant | 3 | 250 min | No | 🎮 |
| Gravelord Servant | Discover covenant | 3 | 420 min | No | 🎮 |
| Path of the Dragon | Discover covenant | 3 | 360 min | No | 🎮 |

### Collection Achievements (4)

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| Knight's Honor | Acquire all rare weapons | 5 | 70+ hours | Yes (boss souls are one-time per NG cycle; need 2.5 playthroughs) | 🎮 |
| Wisdom of a Sage | Acquire all sorceries | 3 | 14 hours | Yes (Logan can die/go hostile; Griggs can die) | 🎮 |
| Bond of a Pyromancer | Acquire all pyromancies | 3 | 10 hours | Yes (Laurentius/Quelana can die; Chaos Servant rank needed) | 🎮 |
| Prayer of a Maiden | Acquire all miracles | 4 | 20+ hours | Yes (Rhea can be killed by Petrus; covenant grinding required) | 🎮 |

### Upgrade Achievements (10)

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| Estus Reinforce | Reinforce Estus Flask | 2 | 90 min | No | 🎮 |
| Weapon Reinforce | Reinforce weapon to +5 | 1 | 60 min | No | 🎮 |
| Weapon Reinforce +10 | Reinforce weapon to +10 | 2 | 180 min | No | 🎮 |
| Magic Weapon | Acquire magic weapon | 2 | 120 min | No | 🎮 |
| Enchanted Weapon | Acquire enchanted weapon | 3 | 630 min | No | 🎮 |
| Divine Weapon | Acquire divine weapon | 2 | 150 min | No | 🎮 |
| Fire Weapon | Acquire fire weapon | 3 | 420 min | No | 🎮 |
| Chaos Weapon | Acquire chaos weapon | 3 | 510 min | No | 🎮 |
| Lightning Weapon | Acquire lightning weapon | 3 | 450 min | No | 🎮 |
| Crystal Weapon | Acquire crystal weapon | 3 | 630 min | No | 🎮 |

### Combat Achievements (2)

| Achievement | Description | Difficulty | Est. Time | Missable? | DLC |
|-------------|-------------|------------|-----------|-----------|-----|
| Defeat the Dark Sun Gwyndolin | Defeat Gwyndolin in Anor Londo | 2 | 540 min | No (available every NG cycle) | 🎮 |
| Defeat Crossbreed Priscilla | Defeat Priscilla in Painted World | 2 | 540 min | No (available every NG cycle) | 🎮 |

**Missable Content:** Covenants can be missed by killing NPCs; NPC questlines have specific triggers and fail states. All collection achievements (spells, weapons) require careful NPC management across 2.5 playthroughs.
**Minimum Playthroughs:** 2.5 (need Sif's soul 3 times for Knight's Honor)
**Time to 100%:** 70 hours

---

## Side Content

### Key NPC Questlines

| Content | Est. Time | Difficulty | Prerequisites | Rewards | Missable? | DLC |
|---------|-----------|------------|---------------|---------|-----------|-----|
| Solaire questline (save him) | 840 min | 4 | Chaos Servant +2 (30 humanity); reach Lost Izalith shortcut | Summon for Gwyn fight | Yes | 🎮 |
| Siegmeyer questline | 600 min | 4 | Multiple encounters in correct order through Anor Londo → Lost Izalith → Ash Lake | Titanite Slab | Yes | 🎮 |
| Sieglinde questline | 630 min | 3 | Rescue from Duke's Archives crystal golem; complete Siegmeyer first | Titanite Slab | Yes | 🎮 |
| Big Hat Logan questline | 750 min | 3 | Free from Sen's cage; buy all spells in Duke's; find hollow Logan | All sorceries (for achievement) | Yes | 🎮 |
| Laurentius questline | 150 min | 2 | Free from Depths barrel; don't tell him about Quelana | Pyromancy Flame; basic pyromancies | Yes | 🎮 |
| Quelana questline | 300 min | 2 | Upgrade Pyro Flame to +10; find in Blighttown swamp | Advanced pyromancies | Yes | 🎮 |
| Rhea questline | 600 min | 3 | Meet at Firelink; rescue from Tomb; buy miracles quickly before Petrus kills her | All buyable miracles | Yes | 🎮 |
| Lautrec questline | 480 min | 3 | Free from Parish; let him kill Firekeeper; invade in Anor Londo | Ring of Favor and Protection; Firekeeper Soul recovery | Yes | 🎮 |
| Patches encounter | 420 min | 2 | Meet in Catacombs/Tomb; survive his trap; forgive him | Humanity items; merchant | Yes | 🎮 |
| Griggs rescue | 120 min | 2 | Free from Lower Burg with Residence Key/Master Key | Basic sorceries; drops spells when hollow | Yes | 🎮 |
| Eingyi (egg-bearer) | 250 min | 2 | Get Egg Head status in Quelaag's Domain | Toxic pyromancies | Yes | 🎮 |

### Solaire Questline Detail (Save or Kill)

| Step | Location | Trigger | Result if Missed |
|------|----------|---------|------------------|
| 1 | Undead Burg (bridge) | Talk; get White Sign Soapstone | Can't progress |
| 2 | Anor Londo | Summon for O&S (optional) | — |
| 3 | Lost Izalith (before Bed of Chaos) | Kill Sunlight Maggot BEFORE Solaire reaches it | Solaire goes hostile |
| 4 | Kiln of First Flame | Summon sign appears | Can summon for Gwyn |

**Critical:** Reach Lost Izalith via Chaos Servant +2 shortcut (30 humanity) to kill maggot before Solaire

---

## Online/Multiplayer 🎮

| Feature | Requirement | Effect |
|---------|-------------|--------|
| Summoning (Co-op) | Human form; White Sign Soapstone | Bring phantoms to help with bosses |
| Invasion (PvP) | Human form (target); Red Eye Orb (invader) | PvP combat |
| Messages | Orange Guidance Soapstone | Leave/rate hints |
| Bloodstains | Automatic | See other players' deaths |
| Phantoms | Automatic | See ghosts of other players |

**Note:** Servers for original PTDE were shut down. Remastered has active multiplayer.

---

## New Game+ System

| NG Cycle | Enemy HP | Enemy Damage | New Items |
|----------|----------|--------------|-----------|
| NG | 1.0x | 1.0x | — |
| NG+ | ~1.5x | ~1.5x | — |
| NG++ | ~1.6x | ~1.6x | — |
| NG+6 (Max) | ~2.0x | ~2.0x | Caps here |

**Carries Over:** Equipment, souls, levels, spells, most items, covenant rank
**Resets:** Keys, Orange Charred Ring, Covenant of Artorias, Lordvessel, story progress

---

## 🆕 DLC Inventory

| DLC | Price | Key Content | Required for 100%? |
|-----|-------|-------------|-------------------|
| Artorias of the Abyss | 🆓 Free (included in Remastered and Prepare to Die Edition) | 4 bosses (Sanctuary Guardian, Artorias, Manus, Kalameet), Oolacile Township area, Royal Wood, Chasm of the Abyss, new spells (Dark Bead, Pursuers, Dark Orb), new weapons (Obsidian Greatsword, Abyss Greatsword), PvP Battle of Stoicism arena, 1 guaranteed Titanite Slab | No (base game achievements don't require DLC), but needed for full content completion |

**Note:** Dark Souls Remastered (the recommended modern version) includes all DLC content by default. There is no paid DLC for Remastered. All content in this report tagged 🆓 is accessible in any copy of Remastered or Prepare to Die Edition at no additional cost.

---

## 🆕 Task Generation Quick Reference

### Early-Game Tasks (0-3 hours from fresh save)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Escape Undead Asylum | Reach Firelink Shrine | 30 min | 1 | Tutorial complete |
| Defeat Taurus Demon | First Burg boss | 45 min | 2 | Learn dodge timing |
| Get Havel's Ring | Kill Havel in Darkroot | 60 min | 3 | Major equip load boost |
| Ring First Bell | Bell Gargoyles defeated | 90 min | 3 | Major milestone |
| Reach Andre | Undead Parish blacksmith | 60 min | 2 | Weapon upgrades available |
| Get Drake Sword | Shoot dragon's tail | 45 min | 2 | Strong early weapon |

### Mid-Game Tasks (3-8 hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Ring Second Bell | Quelaag defeated | 240 min | 3 | Opens Sen's Fortress |
| Defeat Sif | Covenant of Artorias obtained | 180 min | 3 | Required for Four Kings |
| Clear Sen's Fortress | Iron Golem defeated | 330 min | 4 | Trap gauntlet |
| Reach Anor Londo | Transport from Sen's | 330 min | 4 | Midpoint of game |
| Defeat O&S | Lordvessel acquired | 480 min | 5 | Major skill check |
| Join all early covenants | 5+ covenants joined | 300 min | 2 | Achievement progress |

### Late-Game Tasks (8+ hours)

| Task | End Point | Est. Time | Difficulty | Notes |
|------|-----------|-----------|------------|-------|
| Get all Lord Souls | 4 Lord bosses defeated | 660 min | 4 | Endgame unlocked |
| Complete DLC | Manus defeated | 810 min | 5 | After Duke's Archives |
| Defeat Gwyn | First ending | 840 min | 4 | Complete main story |
| NG+ to Anor Londo | Second Sif soul | 30 hr | 4 | For Knight's Honor |
| All achievements | The Dark Soul | 70 hr | 5 | 2.5 playthroughs |

### Content to Avoid for Short Tasks
- Knight's Honor achievement (requires 2.5 playthroughs, 70+ hours)
- Covenant max ranks for spells (heavy grinding: 80 Sunlight Medals, etc.)
- All upgrade path achievements in one playthrough (need multiple slabs)
- Farming rare drops (Titanite Slabs from Darkwraiths: 0.3%)

---

## 🆕 Soulslike-Specific Notes for Task Generation

### How Progress Works
1. Death loses souls and humanity; one chance to retrieve from bloodstain
2. Bonfires are checkpoints; resting respawns all non-boss enemies
3. Souls are currency for leveling AND purchasing (choose wisely)
4. Shortcuts unlock permanently once found (ladders, elevators, doors)
5. Boss souls can be consumed OR made into weapons (one-time choice per soul)
6. World is interconnected—multiple routes available from early game
7. Master Key starting gift enables significant sequence breaks

### Time Estimate Context
All times assume a skilled, focused player (not a speedrunner). Actual times may vary due to:
- Player skill variance is enormous in Souls games
- Build choice drastically affects boss difficulty
- Optional exploration adds significant time
- Getting lost in the interconnected world is common
- Invasions can slow progress (online play)

### Build Impact on Difficulty

| Build | Early Game | Late Game | Best Bosses | Worst Bosses |
|-------|------------|-----------|-------------|--------------|
| Strength | Moderate | Easy | Most | Bed of Chaos |
| Dexterity | Moderate | Moderate | Fast bosses | High poise enemies |
| Sorcery | Hard | Trivial | Everything (late) | Magic-resistant |
| Pyromancy | Easy | Easy | Everything | Fire-resistant |
| Faith | Hard | Moderate | Undead enemies | Four Kings |
| SL1 | Expert only | Expert only | — | Everything |

---

## Series Context: Dark Souls

### FromSoftware Soulsborne Timeline

| # | Title | Year | Difficulty | Time to Beat |
|---|-------|------|------------|--------------|
| 1 | Demon's Souls | 2009 | 4 | 25-35 hr |
| 2 | **Dark Souls** | 2011 | 4 | 30-45 hr |
| 3 | Dark Souls II | 2014 | 3 | 40-50 hr |
| 4 | Bloodborne | 2015 | 4 | 30-40 hr |
| 5 | Dark Souls III | 2016 | 4 | 30-45 hr |
| 6 | Sekiro | 2019 | 5 | 25-35 hr |
| 7 | Elden Ring | 2022 | 4 | 50-80 hr |

### Dark Souls Trilogy
- **Dark Souls (2011):** Interconnected world; foundation of the formula
- **Dark Souls II (2014):** Different director; most content; Scholar of First Sin edition
- **Dark Souls III (2016):** Miyazaki returns; fastest combat; series finale

---

## 🆕 Completionist Summary

| Category | Total | Accessible Early (0-3 hr) | Accessible Mid (3-8 hr) | Accessible Late (8+ hr) | Missable? |
|----------|-------|---------------------------|-------------------------|-------------------------|-----------|
| Required Bosses 🎮 | 18 | 4 (Asylum, Taurus, Gargoyles, Capra) | 6 (Gaping, Sif, Quelaag, Iron Golem, O&S, Pinwheel) | 8 (Nito, Seath, 4 Kings, Ceaseless, Firesage, Centipede, Bed of Chaos, Gwyn) | No |
| Optional Bosses 🎮 | 4 | 1 (Moonlight Butterfly) | 1 (Stray Demon) | 2 (Gwyndolin, Priscilla) | No |
| DLC Bosses 🆓 | 4 | 0 | 0 | 4 (Guardian, Artorias, Manus, Kalameet) | No |
| Covenants 🎮 | 9 | 3 (Way of White, Warrior of Sunlight, Forest Hunter) | 3 (Chaos Servant, Gravelord, Path of Dragon) | 3 (Princess's Guard, Blade of Darkmoon, Darkwraith) | Yes (some NPC-dependent) |
| Sorceries 🎮 | 24 | 8 | 6 | 10 | Yes (Logan/Griggs can die) |
| Miracles 🎮 | 23 | 4 | 6 | 13 | Yes (Rhea dies; covenant grinding) |
| Pyromancies 🎮 | 20 | 6 | 8 | 6 | Yes (Laurentius/Quelana can die) |
| Embers 🎮 | 9 | 2 | 3 | 4 | No |
| Firekeeper Souls 🎮 | 5 | 1 | 1 | 3 | No (but can be wasted) |
| Titanite Slabs 🎮/🆓 | 3 guaranteed | 0 | 1 | 2 | No |
| Achievements 🎮 | 41 | 6 | 12 | 23 | Yes (endings, covenants, collections) |

---

## Sources
- [Dark Souls Wiki (Fandom)](https://darksouls.fandom.com)
- [Dark Souls Wiki (Fextralife)](https://darksouls.wiki.fextralife.com)
- [HowLongToBeat](https://howlongtobeat.com)
- [Speedrun.com - Dark Souls](https://www.speedrun.com/darksouls)
- [PSNProfiles Trophy Guide](https://psnprofiles.com/guide/1656-dark-souls-trophy-guide)
- [TrueAchievements](https://www.trueachievements.com/game/Dark-Souls-Remastered)
- [Steam Community Achievement Guides](https://steamcommunity.com/app/570940/guides/)
