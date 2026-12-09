# Brainstorm: getting players into new games

"New" = newly released, or older games a given player hasn't played before. Ideas are grouped by the lever they pull.

## Scoring levers

- **Rookie multiplier.** A tile in a game the claiming player has never played scores 1.5x–2x. Verify with a pre-event snapshot (Steam/console playtime or achievement profile, or an honor-system "played list" submitted before the board is revealed).
- **Familiarity tax.** The flip side: games a player has 20+ hours in score less for them, or they can only claim difficulty 3+ tiles there. Stops veterans farming comfort games.
- **Fresh Release spotlight.** One rotating tile per board from a game released in the last ~90 days, worth bonus points plus a first-to-claim bounty.
- **Genre passport.** Bonus for claiming tiles in N different genres. Pushes people sideways into genres they avoid.
- **Fresh Blood line.** Guarantee one row/column/diagonal made only of new-release or low-play-rate games; completing that line counts as a double bingo.

## Lowering the barrier

- **On-ramp tiles.** New-to-you games get difficulty 1–2 "first steps" tiles (clear the tutorial, reach the first hub, beat boss #1) so trying a game doesn't feel like a write-off. This also suits new releases, where speedrun data is thin and the skills can't calibrate late-game tasks well yet.
- **Study hall week.** Publish the research docs for new-game tiles a week before the event. Rookies get a route primer and a fairer shot against people who already know the game.
- **Cost control.** Favour free games, demos, free weekends, Game Pass/PS Plus catalog titles. Put a "≤$20 or free" tag on tiles, and consider a budget cap per event.
- **Prize loop.** Winners get keys for the next event's featured new game. Prizes then feed the next board.

## Team and social levers

- **Rookie card rule.** Every team member must claim at least one tile in a game new to them, or the team's bingo doesn't count.
- **Sherpa bonus.** A veteran can coach a rookie over voice but can't touch the controller. The rookie's claim earns a small bonus for both of them.
- **Community pick.** Players vote on which new release gets researched for the next board. People are more likely to play a game they voted for.
- **Stream the first hour.** Rookie runs are often the most fun to watch. Give a spectator "hype" vote or a small bonus.

## Board mechanics

- **Mystery tiles.** The game stays hidden until a tile is clicked or claimed, so players commit before they know whether it's familiar.
- **Unlock chains.** Claiming a tile in a new-to-you game unlocks a power-up: block an opponent's tile, steal a claim, or reveal a mystery tile.
- **Persistent passport.** Track distinct games/genres played per player across events, with badges or cosmetic board themes as rewards. This turns "try new games" into a season-long meta goal.

## Implementation notes (for the HTML board)

- Add `release_date`, `genre`, `cost_tier` fields per task/game, and a per-player `played` list loaded at event start.
- The multiplier, familiarity tax, Fresh Release, and genre passport ideas all hang off those four fields.
- The research skill could add a "Release & availability" header line (release date, price, subscription catalogs) to make this metadata cheap to collect.
