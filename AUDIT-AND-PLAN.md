# Mainspring: audit and expansion plan

**What this repo does:** Mainspring is a single-file browser action game (`index.html`). You fight through a stopped clock tower as a wind-up knight. Every strike, dash, parry, wound and tick turns a gear train in your chest, and the gears drive the outputs you connect to them (flint, bellows, pendulum and so on). Version 1 was one climb of seven rooms and one boss, about 10 minutes long.
**Load assumed:** one player in one browser tab. Saves live in `localStorage`.

## Audit of version 1

### Must fix

1. **Timers keep firing while paused or after you leave a run** (every `setTimeout` in the game loop)
   - **What this is:** Delayed effects such as boss slams, spawns and room transitions.
   - **Problem:** They used `setTimeout`, which runs on the wall clock. Pause during a boss slam and the slam lands anyway. Quit to the title and a late spawn can still appear in the next run.
   - **Fix:** A small game-time scheduler, `later(t, f)`, ticked inside `update()` and cleared by `newRun()`. Every gameplay `setTimeout` now uses it.
   - **If we skip it:** Unfair hits during pause, and ghost enemies in fresh runs.

### Should fix

2. **A successful parry drives the parry row twice** (`parry()` and `hurtP()`)
   - **What this is:** Pressing parry turns the parry gear once. Catching a hit turns it again.
   - **Problem:** This was undocumented, so builds that hang outputs on the parry row behaved oddly in testing.
   - **Fix:** Kept as a deliberate reward for a clean parry, and noted here so later changes keep it on purpose.
   - **If we skip it:** Nothing breaks, but the next person to touch it will "fix" a feature.

3. **Seven rooms is all there is** (`WAVES`, room flow)
   - **Problem:** After two or three wins there is nothing new: same rooms, same boss, no choices between rooms.
   - **Fix:** The expansion below.

4. **Build codes could not grow** (`encode` / `decode`)
   - **Problem:** Codes were base 7, one digit per output. A seventh output would break every saved code.
   - **Fix:** New `MS2-` codes in base 10. Old `MS-` codes still load. `selfCheck` tests both.

Verdict: fix 1 first. It was fixed in this version.

## Expansion plan (built in version 2)

**Three acts, 21 rooms.** Act I the Clockworks, Act II the Belfry, Act III the Crown. Each act ends in its own boss: the Saint of the Last Minute, the Carillon (rings of sound with gaps you dash through) and Midnight (time-stop and bullet hell).

**A path between rooms.** After each room you pick a door: fight, elite (tougher enemies, two rewards), rest (repair tension), shop (spend cogs) or the boss.

**New enemies:** springs, oilers (haste nearby enemies), guards (block hits from the front), clock hands (sweeping beams) and cuckoos. Elites glow and drop more cogs.

**New outputs:** tesla coil (chain lightning), anvil (falling hammer) and mirror (reflects shots).

**New upgrades:** heat sink, whetstone, cog purse and more tinker cards.

**Longer meta game:** nine blueprints to unlock, act checkpoints you can start from, and **Overwind**, a difficulty ladder that unlocks after your first full climb.

**Estimated play time:** 35 to 50 minutes per full climb, and many more with Overwind levels.
