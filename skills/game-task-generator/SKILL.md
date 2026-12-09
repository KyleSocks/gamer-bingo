---
name: game-task-generator
description: >
  Reads a game research report (produced by the game-research skill) and generates a structured
  list of 5–10 player tasks for that game. Designed for COMPETITIVE TASK RACING: players are
  skilled, playing for speed, and familiar with semi-optimized routes (but not speedrun strats).
  Trigger on phrases like "generate tasks", "make a task list", "create challenges", "give me
  things to do", "make a checklist for [game]", or "turn this report into tasks". Each task is
  designed to take between 30 minutes and 4 hours on a fresh save, rated by difficulty (1–5)
  and time required (1–5). Tasks must have clear, timed completion states suitable for racing.
---

# Game Task Generator Skill (Competitive Racing Edition)

This skill reads a game research report (produced by the `game-research` skill) and produces a
structured list of **5–10 player tasks** designed for **competitive task racing**: players
compete to complete tasks as quickly as possible on fresh save files.

---

## Target Player Profile

All tasks are designed for this specific player archetype:

| Attribute | Description |
|-----------|-------------|
| **Skill Level** | High — defeats most enemies/bosses on first or second attempt |
| **Game Knowledge** | Familiar with the game — knows area layouts, boss patterns, progression gates |
| **Route Awareness** | Aware of semi-optimized paths — not memorized speedrun strats, but knows "don't go left first, it's slower" |
| **Execution** | Clean but not frame-perfect — can perform intended mechanics reliably, no glitches |
| **Objective** | Speed — completing the task as fast as possible is the goal |
| **NOT** | A dedicated speedrunner — no expectation of glitches, skips, or deep route optimization |

**Think of this player as:** Someone who has played the game 2-3 times, watched a casual speedrun or two, and now wants to race their friends on fresh saves.

---

## Phase 1 — Locate and Read the Report

1. Check the conversation for a referenced or attached game research report.
2. If the report is on disk, use the `view` tool to read it from `/mnt/user-data/outputs/[Game Title].md`
   or `/mnt/project/[Game Title].md`.
3. If no report is found, tell the user and offer to run the `game-research` skill first to
   generate one, then return to this skill.

**Identify the game type from the report header:**
- `Game Type: Story-Driven` → follow **Story-Driven Task Rules**
- `Game Type: PvP / Competitive` → follow **PvP Task Rules**
- `Game Type: Roguelike` → follow **Roguelike Task Rules**
- `Game Type: Hybrid` → apply relevant rule sets and mix task types

---

## Phase 2 — Task Design Philosophy for Racing

Tasks must be designed with **competitive racing** in mind. This changes how we think about task design:

### What Makes a Good Racing Task

| Principle | Why It Matters |
|-----------|----------------|
| **Clear start, clear finish** | No ambiguity about when the clock starts (New Game) or stops (specific trigger) |
| **Route variety** | Multiple viable paths to completion — player choice matters, optimization is possible |
| **Skill expression** | Better players finish faster — the task should reward clean execution |
| **Minimal RNG** | Luck should not determine the winner — avoid heavy RNG dependencies |
| **Spectatable completion state** | A viewer/judge can see when the task is done (boss death, item pickup, cutscene trigger) |
| **Fresh save fairness** | No hidden knowledge advantages — anyone starting New Game has the same opportunity |

### What Makes a Bad Racing Task

| Anti-Pattern | Problem |
|--------------|---------|
| "Collect X random drops" | RNG determines winner, not skill |
| "Explore until you find..." | Vague endpoint, hard to verify |
| "Complete the story" | Too long, not a racing format |
| "Defeat any 5 bosses" | Ambiguous — which 5? Fastest route unclear |
| "Reach level 20" | Grind-based, not skill-based |
| "Achieve 50% completion" | Unclear endpoint, hard to verify |

---

## Phase 3 — Universal Task Rules

All tasks must obey these constraints **without exception**:

### Core Constraints

| Rule | Detail |
|------|--------|
| **Fresh save assumed** | Clock starts at "New Game" or equivalent. No prior progress. |
| **Semi-optimized play expected** | Time estimates assume the player knows a good (not perfect) route. |
| **Minimum session: 30 minutes** | No task completable in under 30 min by a skilled player with route knowledge. |
| **Maximum session: 4 hours** | No task requiring more than 4 hours even with clean execution. |
| **Verifiable completion state** | Task ends with an observable, binary trigger (boss death animation, item acquired, cutscene starts). |
| **No overlapping tasks** | Each task covers unique content — no two tasks share the same finish trigger. |
| **No paid DLC required** | Base game + free/bundled DLC only. |
| **Glitchless execution** | No glitches, OOB, or exploits. Intended mechanics only. |

### Time Estimates for Racing

Time ratings assume a **skilled player with semi-optimized route knowledge**:

| Rating | Skilled Player Time | Notes |
|--------|---------------------|-------|
| 1 | ~25-35 minutes | Tight, focused execution |
| 2 | ~45-70 minutes | Room for minor mistakes |
| 3 | ~80-120 minutes | Complex routing, some variance |
| 4 | ~130-180 minutes | Multi-section task, requires consistency |
| 5 | ~200-240 minutes | Long-form racing, marathon pacing |

**IMPORTANT:** These times are FASTER than casual play. A task that takes a casual player 3 hours might be rated Time 3 (80-120 min) for a racing context.

### Difficulty Calibration for Skilled Players

Since the target player is skilled, difficulty reflects **variance and reset risk**, not just raw challenge:

| Rating | Meaning | Reset Risk |
|--------|---------|------------|
| 1 | Trivial execution — won't lose time here | Near-zero |
| 2 | Minor execution checks — clean play expected | Low (<5%) |
| 3 | Skill checks present — mistakes lose time but are recoverable | Moderate (5-15%) |
| 4 | Tight execution required — deaths/resets likely cost the race | High (15-30%) |
| 5 | Execution-heavy — even skilled players may reset multiple times | Very high (30%+) |

---

## Phase 3.5 — Game-Type-Specific Rules

### Story-Driven Task Rules

- **Natural checkpoints as endpoints**: Boss deaths, ability acquisitions, area discoveries, NPC triggers
- **Specify exact bosses by name**: "Defeat Mantis Lords" not "defeat a mid-game boss"
- **Route-flexible where possible**: If multiple paths lead to the goal, note this as a "routing task"
- **Avoid percentage-based goals**: "Collect 10 grubs" not "collect 25% of grubs"
- **Consider ability gates**: Note if a task requires specific abilities to reach the endpoint

**Example Good Task:**
> "Acquire the Mantis Claw ability. Timer ends when the ability unlock text appears. Optimal route goes through Greenpath → Fungal Wastes. Estimated 50-70 min for skilled player."

**Example Bad Task:**
> "Explore the Fungal Wastes area thoroughly." (Vague endpoint, unverifiable)

### Roguelike Task Rules

- **Run-based completion states**: "Complete one successful run" or "Reach [boss] for the first time"
- **Account for expected failures**: Time estimates include 1-3 failed runs as learning/warmup
- **Specify build flexibility**: Note if certain weapon/character choices affect speed
- **Avoid grind-gated goals**: No "unlock character X that requires 50 runs"
- **Clear run boundaries**: Timer starts at run start, not at death

**Example Good Task:**
> "Defeat Hades for the first time on a fresh save file. Timer starts at 'New Game', ends when Hades death animation plays. Expect 3-8 run attempts. Estimated 90-150 min including failed runs."

**Example Bad Task:**
> "Unlock all six weapons." (Grind-based, not execution-based)

### PvP/Competitive Task Rules

- **Avoid rank-based goals**: No "reach Diamond rank" (matchmaking dependent)
- **Prefer skill-expression goals**: "Win 5 matches with [character]" or "Achieve 20 kills in a match"
- **Account for queue times**: Note if matchmaking adds variance
- **Consider game mode availability**: Some modes may be time-limited or require player counts

---

## Phase 4 — Validate Every Task (Racing Audit)

Before finalizing, run each task through this racing-specific validation:

### Racing Fairness Check
- [ ] **Clear start trigger?** Timer starts at New Game or explicit point
- [ ] **Clear end trigger?** Observable completion state anyone can verify
- [ ] **Minimal RNG?** Skill determines outcome, not luck
- [ ] **Route optionality?** Good players can optimize, but bad routes still finish
- [ ] **Spectatable?** A viewer can see when the task is complete

### Time Accuracy Check
- [ ] **Semi-optimized time used?** Not casual time, not WR time
- [ ] **Prerequisites included?** Time to REACH the task content is counted
- [ ] **Failure variance accounted?** Roguelikes include expected failed runs
- [ ] **Routing variance noted?** If route choice affects time significantly, mention it

### Invalid Combination Check
- [ ] **NOT** Difficulty 1-2 AND Time 1 (trivial warm-up, not a real race)
- [ ] **NOT** Difficulty 5 AND Time 5 (marathon grind, move to Bonus Challenges)
- [ ] **NOT** heavily RNG-dependent (luck-based completion)
- [ ] **NOT** vague or unverifiable endpoint

### If a Task Fails Validation
1. **Narrow the scope**: Reduce to a cleaner endpoint
2. **Specify the completion trigger**: Make it binary and observable
3. **Adjust time rating**: Ensure it reflects skilled play, not casual
4. **Replace entirely**: If unfixable, design a new task

---

## Phase 5 — Format and Output

Output the task list as a **Markdown table** with these columns:

`# | Task Name | Completion Trigger | Difficulty | Time | Routing Notes`

### Header Section

Include before the table:
- **Game title** as H2
- **Racing context statement**: "Tasks designed for competitive racing on fresh save files. Times assume skilled players with semi-optimized route knowledge."
- **Timer rules**: When does the clock start and stop (usually: New Game → completion trigger)
- **Any game-specific notes**: Difficulty modes, version differences, relevant settings

### Main Task Table

| # | Task Name | Completion Trigger | Difficulty | Time | Routing Notes |
|---|-----------|-------------------|------------|------|---------------|
| 1 | Descriptive name | Exact observable endpoint | 1-5 | 1-5 | Optional path, key decision points |

### Routing Notes Column

Use this column to add racing-relevant info:
- Key route decisions ("Greenpath first is faster")
- Build/weapon recommendations for speed
- Common time-loss points ("Boss X has long death animation")
- Execution-heavy sections ("Requires clean platforming in Area Y")

### Bonus Challenges Section

After the main table, include a **"Bonus Challenges"** section for:
- Difficulty 5 + Time 5 combinations
- Speedrun-style challenges with tight time targets
- "No-reset" or "deathless" variants

### Task Design Notes Section

End with bullet points explaining:
- Why specific tasks were scoped the way they were
- Prerequisite order if any tasks depend on each other
- Sources used for time estimates (speedrun.com, HowLongToBeat, etc.)
- Any tasks that have high variance and why

---

## Phase 6 — Save and Present

Save the output to `/mnt/user-data/outputs/[Game Title] - Racing Tasks.md`

Present to the user with `present_files` tool and a summary:
- Number of tasks generated
- Time range covered (shortest to longest)
- Difficulty spread
- Any notable routing considerations

---

## Quick Reference Checklist

Before finalizing, verify every task:

- [ ] Can be started on a completely fresh save file
- [ ] Has a clear, observable, binary completion trigger
- [ ] Takes 30-240 minutes for a skilled player with route knowledge
- [ ] Does NOT rely heavily on RNG
- [ ] Does NOT overlap with another task's completion state
- [ ] Does NOT require paid DLC
- [ ] Does NOT require glitches or exploits
- [ ] Time rating reflects SKILLED play, not casual
- [ ] Difficulty rating reflects VARIANCE/RESET RISK, not raw challenge
- [ ] Routing notes help racers optimize

---

## Example Output Format

```markdown
## Hollow Knight — Racing Tasks

**Racing Context:** Tasks designed for competitive racing on fresh save files. Times assume skilled players with semi-optimized route knowledge (not speedrun strats, but efficient play).

**Timer Rules:** Clock starts when "New Game" is selected and ends when the specified completion trigger occurs. Use in-game time if available, otherwise real-time.

**Game Notes:** No difficulty select. Default experience for all tasks.

| # | Task Name | Completion Trigger | Diff | Time | Routing Notes |
|---|-----------|-------------------|------|------|---------------|
| 1 | First Flight | Mothwing Cloak acquired (ability unlock text) | 2 | 2 | Optimal: Skip Gruz Mother. Hornet 1 is the gate. |
| 2 | Wall Walker | Mantis Claw acquired | 3 | 2 | Mantis Lords fight has reset risk. Fungal routing matters. |
| 3 | Dreamer Down | First Dreamer killed (any of the three) | 3 | 3 | Lurien is fastest if clean Watcher Knights. |
| 4 | Basic Ending | Hollow Knight defeated (credits trigger) | 4 | 4 | Three Dreamers required. Herrah is often fastest third. |

### Bonus Challenges

| Task | Completion Trigger | Diff | Time | Notes |
|------|-------------------|------|------|-------|
| True Ending Race | Radiance defeated | 5 | 5 | Requires Void Heart. 3.5-4 hr for skilled player. |

### Task Design Notes

- **Task 1 (First Flight):** Gruz Mother is optional and slow. Direct route to Hornet saves 3-5 min.
- **Task 3 (Dreamer Down):** Lurien (Watcher Knights) is fastest but Watcher Knights have high reset risk. Herrah route is safer but longer.
- **Time sources:** speedrun.com Any% NMG times + 40-50% buffer for non-speedrunner execution.
```

---

## Appendix: Time Conversion Reference

When using research report times (which assume "focused but not racing" play), apply this conversion for racing estimates:

| Report Time | Racing Time (Skilled + Semi-Optimized) |
|-------------|----------------------------------------|
| 30 min | 20-25 min |
| 60 min | 40-50 min |
| 90 min | 60-75 min |
| 120 min | 80-100 min |
| 180 min | 120-150 min |
| 240 min | 160-200 min |

Research reports assume efficient play but not racing urgency. Racing play is typically 20-35% faster due to:
- Skipping non-essential content intentionally
- Optimized movement between objectives  
- Pre-planned build/route decisions
- Urgency-driven execution

---

## Appendix: Verifiable Completion Triggers by Game Type

### Story-Driven Games
- Boss death animation completes
- Ability unlock text/animation appears
- Cutscene begins playing
- Achievement/trophy pops
- Area name displays on screen for first time
- NPC dialogue triggers (specific line)
- Item acquired (appears in inventory)

### Roguelikes
- Boss death animation on successful run
- "Run Complete" or equivalent screen
- Return to hub after boss defeat
- Specific unlock notification appears
- Achievement/trophy pops

### PvP/Competitive
- Victory screen displays
- Match end screen
- Specific stat achieved (shown in post-game)
- Achievement/trophy pops

**Avoid these as completion triggers:**
- "Feel like you've explored enough"
- Percentage-based counters (unless exact number specified)
- Reaching a specific time played
- Any player-interpreted state
