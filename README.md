# ManyMoreMobs
MMMmmmmmOD for Terraria to expand the NPC entity cap beyond the default hard 200-engine limit.

[[It's all AI-slop, slopped together. MIT-licensed, so go wild and do whatever.]]

# Architecture Overview
The whole mod exists to do one thing: lift Terraria's hard **200-NPC engine limit** to a configurable
total (tested up to 1500) without breaking the rest of the game.


## "The wall"
Terraria pins the NPC count at 200 in a few stubborn ways: `Main.maxNPCs` is a `static readonly int = 200`,
`Main.npc` is a 201-long array, dozens of engine loops are hardcoded as `for (i = 0; i < 200; i++)`, and a
pile of companion arrays (per-projectile hit immunity, melee cooldowns, etc.) are sized to 200. Just making
the array bigger does nothing on its own, the loops still stop at 200, and the per-NPC arrays throw the
moment anything touches slot 200+.


## Breaking through (two .NET gotchas)
- **You can't set `Main.maxNPCs` with reflection** - it's an init-only `readonly`, which throws. 
    We set it by emitting a tiny `stsfld` via `DynamicMethod` instead (`Engine/MaxNpcCapRaise`).
- **You can't trust reads of it either** — the JIT bakes the `readonly` 200 straight into compiled code,
    so even after writing 750 the old reads still see 200. So the real source is our own *mutable* field `EngineState.NpcCap`, and the IL patches inject reads of *that*, never `Main.maxNPCs`.


## The moving parts
- **Raise + resize** (`Engine/MaxNpcCapRaise`, `Engine/EngineArrayResizer`), set the cap,
    then grow `Main.npc` and every NPC-indexed companion array to match, so slot 200+ is safe to touch.
- **IL patches** (`Engine/EngineILPatcher`, via tModLoader's official `MonoModHooks`), rewrite the engine's hardcoded `200` loop bounds to read `EngineState.NpcCap`: the per-tick update, draw, spawn and combat loops.
- **Slot zoning** (`Spawning/SlotAllocator`) — the key trick. Town NPCs and boss heads are steered into the
  native **0–199** slots, while enemies and critters fill the **200+** "expanded" slots. Because every vanilla
  system that only scans the first 200 slots (housing, world save, boss health bars, the map, event checks)
  still finds Town/Boss exactly where it expects them, all of that keeps working with **no patching at all**.
- **Save safety** — saving/loading is deliberately pinned to 200. The expanded zone is session-only and never
  written to the world file, so your save stays 100% vanilla-compatible and the mod can't corrupt it.
- **Categories** (`Categorization/*`, `Spawning/NewNpcGate`) — every spawn in the game funnels through
  `NPC.NewNPC`, so that single chokepoint is where NPCs get sorted into **Town / Boss / Critter / Enemy** and
  per-category caps are enforced. It's source-aware, so boss segments and summons inherit their parent's category.
- **Despawn-to-make-room** (`Spawning/EntityEvictor`) — in Default mode the caps act as ceilings: a
  low-priority mob is despawned so Town NPCs and bosses can always get a slot.


## Two modes, and a clean exit
Everything above is gated behind the **Mode** setting. **Default** does *zero* engine patching (just the
category/spawn tuning within vanilla's 200), while **Expanded** turns on the full treatment. Every hook is
registered through `MonoModHooks`, so they all cleanly auto-undo when the mod unloads or is disabled.


## For other modders
It's all AI-slop, slopped together. MIT-licensed, so go wild and do whatever.

It's all managed IL (MonoMod + reflection) — no native code. If you're building a compatibility or "bridge"
mod, the spots that matter most are `Engine/EngineILPatcher` (what's patched), `Spawning/SlotAllocator`
(where NPCs land) and `Spawning/NewNpcGate` (the spawn chokepoint + categories). MIT-licensed, so go wild.










# Versioning History
## Version 0.7.8.5 - multi-segment hotfix
- Worms and other creatures built from linked parts should no longer turn up as a head with little or nothing behind it. Reported against a Wyvern and against a modded worm boss.
- Cause, confirmed from a dump of a broken Wyvern: the body was all there, but every part except one had an invalid position, which makes a part invisible, immovable and impossible to kill while it still holds its slot. The game steers each part by the distance to the one in front of it, and divides by that distance. Every part of a body is created on the same spot, so a part that takes its first step before the one in front of it has moved divides by zero and is ruined permanently. The game avoids this by always placing a new part in a slot after its head, so the head moves first; this mod sorts slots by category instead, and a body landing below its head ran in the wrong order.
- Parts are now created a fraction of a pixel apart, which is all it takes for that distance to never be zero. This covers bodies from other mods too, since it does not depend on knowing how they move.
- Parts are also placed after their head again whenever there is room, which restores the order the game expects and keeps a long body from trailing behind itself.
- Recognising a body no longer depends on the game's own worm behaviour id, which a mod that writes its own movement code does not use, and which never covered a boss assembled from limbs rather than segments. A body is now also recognised the way the game itself marks one: the parent asks for its new part to be placed starting from its own slot. That is what every worm, and every boss with hands, arms, hooks or tails, already does.
- Repaired the fallback the slot allocator uses if its own search ever fails. It handed the request back to the game, whose search stops at the old limit of 200 and so cannot work from any slot above it - which is exactly where a body is assembled.
- Diagnostics: `/mmm info` now reports NPCs stuck at an invalid position, `/mmmdebug dumpall` prints those coordinates as NaN instead of a plausible-looking number, lists every multi-part body with how many of its parts are broken, and flags a part that could not be placed at all.

## Version 0.7.8.4 - readable settings tooltips
- Setting descriptions no longer run off the edge of the screen. The game draws these with no line wrapping of its own, so a long line simply kept going past the screen edge and the start of it could not be read.
- Every description is now written short and pre-wrapped to a fixed width. The long explanations live here in the version history instead.
- Spread Out Spawn Positions is now called Spread Out Spawns, so the name fits its row.

## Version 0.7.8.3 - spread spawn patch testing
- Two new settings under Spawn Rate, both **experimental and off by default**, aimed at enemies appearing stacked on the same spot and moving as one. Reported as "typically 2 spawn right on top of each other and perfectly overlapping and almost perfectly move in sync until player intervention".
- Cause: the game places every natural spawn in a narrow ring around you, about 22 tile columns each side and just off-screen, picking one column at random and dropping the enemy on the ground there. That is sized for a spawn every few seconds. This mod asks for one nearly every frame, so the same column comes up about once a second, two enemies land on the identical tile, and identical enemies chasing the same player then move identically.
- Each switches on its own, and takes effect without a reload:
  - Spread Out Spawn Positions moves each newly spawned enemy up to two tiles sideways, and leaves it where the game put it whenever that would push it inside a wall.
  - Widen Spawn Area grows the ring in proportion to your spawn rate, giving the roll far more places to land. The inner edge never moves, so spawns still happen off-screen, and enemies stay inside the range where they remain loaded. No effect at 1x.
- They are opt-in because of how they play, not because anything is broken. Widening the ring also changes *which* enemies turn up: part of what the game picks is decided by the ground a spawn lands on, so a wide ring reaches into a neighbouring biome and brings its enemies with it, and enemies spawned further out take noticeably longer to arrive. The sideways nudge makes arrivals read as staggered and out of place.
- Left in for anyone who would rather have a horde spread along the horizon than a tidy one. Whether either setting actually clears up the stacking is not yet confirmed.

## Version 0.7.8.2 - Night's Edge and whips hitfix
- Weapons that hit each enemy only once per swing should no longer get stuck unable to hit particular enemies. That is whips, and the swords that swing as a projectile (Night's Edge, Excalibur, Terra Blade and their upgrades, and The Horseman's Blade). Reported as a whip leaving "3 or 4 of them [that] will never get hit, even after all the others die", and as Night's Edge hitting an enemy "once and then it stops".
- Suspected cause: these weapons keep a table of which enemies they have already hit, and the game wipes it at the start of every swing. This mod extends that wipe to the raised cap. In a session where the mod was enabled mid-game and reloaded without restarting, the wipe still skipped the enemies above the original 200 slots, though the log reported the change as applied. Those enemies could be hit once and never again.
- The mod now also wipes those tables itself, from its own code, whenever a projectile spawns and whenever a swing starts. It is meant to change nothing when the game's own wipe has already done the job. **`test confirmed by dev`**
- Not yet confirmed that this is what the reports were. The fault has only been reproduced by enabling the mod mid-session, and it is unknown whether the reports came about the same way.
- `/mmm info` now warns when the game's own wipe has missed. The same thing may affect other small parts of the game this mod adjusts, which this does not cover, so if the warning appears, a full game restart rather than Reload Mods is recommended.
- `/mmm info` also warns when the game has been silently deleting projectiles because their update threw an error, which looks exactly like a weapon doing nothing.
- `/mmmdebug track` rebuilt. It tested whips and projectile-swung swords against the wrong shape and could never show them missing; it now uses each weapon's real hit area, names the check that stopped every touch that did not hit, and writes a per-weapon summary when turned off.

## Version 0.7.8.1 - initial performance work
- Enemy projectiles no longer bring the game to a crawl in a crowd. Reported as "Ice Spike/Jungle Spike slimes and harpies shoot so many projectiles my game completely freezes up and I have to alt+f4".
- Cause: every enemy projectile searches the whole enemy list each tick looking for something to hit. The only thing an enemy projectile can actually damage is a town resident, so with the cap raised it was checking thousands of enemies it could never hurt, then throwing all of it away - once per projectile, every tick. Measured on a full screen of enemy fire, that single search was 95% of all time spent on projectiles.
- Enemy projectiles now stop searching past the last town resident. Your own weapons are untouched and still reach every enemy - that part of the search is real work and the whole point of the raised cap.
- Measured on the same scene before and after, at around 1150 enemies: total time per tick fell from 71ms to 9.6ms, and the projectile doing the damage went from 78 to 3.6 microseconds. The limit was temporarily lifted past its normal maximum to test this, and at 2800 enemies the game cost less than a sixth of what it used to at under half that many. The maximum itself is unchanged - that was a testing measure, and raising it for real is a decision for once these caps have more playtime behind them.
- Two things worth knowing about the shape of this. Spike-firing slimes were a worse case than harpies, because their spikes pierce endlessly and so never stopped searching early the way a feather does. And the fix only exists where the problem does - in Default cap mode the game is never modified in the first place.
- New setting, Fast Enemy Projectile Scan, on by default. Some mods let enemy projectiles damage other enemies, and this shortcut cannot tell that apart, so when such a mod is loaded it switches itself off by itself and names the mod in the log. Fast Scan Even With Other Mods forces it back on if you would rather have the frame rate.
- Player weapons that hit very large groups at once can still cause a brief stutter. Most of that is the actual work of damaging and killing dozens of enemies in a single tick rather than anything wasted, so it is left for a later pass.
- Added performance measuring tools behind Debug Mode, since none of the above should have been guessed at. `/mmmdebug perf` reports where a tick's time actually goes, split per projectile type and per phase of its update.

## Version 0.7.8.0 - engine-wide slot-assumption sweep
- Weapons that had stopped damaging enemies should work again. Reported three times now, most recently as "half of the whips and late game swords aren't hitting enemies with their true attacks even there's one or two enemies" - with a plain broadsword still working fine.
- Cause: the game keeps a table of "this weapon may hit this enemy slot again at tick N", and it clears that table on every world load - but only the first 200 entries. It also resets the tick counter to zero at the same moment. This mod puts ordinary enemies above slot 200, so those entries survive the world change and are then compared against a counter that just restarted. An enemy in one of those slots cannot be hit until the new session has run as many ticks as the old one did. Play for an hour, load another world, and those slots stay dead for about an hour.
- That is why it looked random. It only affects weapons whose projectiles use that particular table - a subset, hence "half" of them. It needs no crowding at all; one enemy is enough. Plain broadswords never touch the table, which is why one kept working. And it cannot happen in a freshly launched game, because the table starts empty - it needs a second world load in the same session, which is why it never showed up in testing.
- Bone Javelin and Daybreak should deal their damage-over-time again, and Tentacle Spike and Blood Butcherer with them. Their stuck-in-the-enemy projectiles were being destroyed on the frame they landed, and that damage is not a debuff - the enemy counts how many are stuck in it each tick, so none stuck meant no damage at all. Daybreak's counter is worth a hundred times the others, which is most of that weapon.
- Horseman's Blade should summon pumpkins again. They were spawning and vanishing on their first frame.
- Crystal Darts should curve toward enemies after bouncing off a wall again. They already did it after hitting an enemy, which is the kind of half-working behaviour that makes a fault hard to describe.
- Spectre armour's damage set bonus should work again. It was doing nothing whatsoever - the ghost bolts it is supposed to fire were never spawned, because the code that looks for something to fire at only ever checked the first two hundred enemy slots. The healing hood was unaffected and always worked, which would have made this odd to describe.
- Life Drain now costs mana again. It was channelling free forever, because the weapon charges you only at the moment it confirms it is touching an enemy, and that check could not see them.
- Dryad's Blessing applies its damage mark to enemies again. The half that buffs town residents always worked, since they occupy the low slots.
- Inferno Potion works again. It was applying nothing at all.
- Releasing a caught critter from a bug net or bucket now follows the raised cap rather than the original 200. The game refuses a release once the world is about three-quarters full, and it measured both the count and the limit against 200 - which, with ordinary enemies living in the upper slots, meant it was counting almost nothing and never refusing. Fixing this needed all three of its limits moved together; moving only the obvious one would have counted every slot against an unchanged limit and stopped releases working entirely.
- Swords that attack through a projectile - Night's Edge, Excalibur and their upgrades, Terra Blade, Horseman's Blade - now have their per-enemy hit cooldown counted down like every other melee weapon's. The game only runs that countdown for weapons that swing their own blade, and skips it for this whole family, leaving their cooldown to be cleared in one go at the start of the next swing. That is a single point of failure for six late-game swords: if the clear ever misses, the enemy stays unhittable by all of them while a plain broadsword keeps working. This is a safety measure and not a damage increase - the cooldown expires as the swing ends either way - but it means a stuck cooldown drains by swinging instead of persisting. It follows the "melee hits all in swing" setting, which previously could not affect these weapons at all.
- A pass over what a world change does and does not reset, since that was the fault behind the invulnerable-enemy reports and it was worth knowing whether it had siblings. It did:
  - Loading a world now rebuilds the whole enemy array rather than only its first two hundred entries, so nothing carries over from the world you just left. There was already a safeguard clearing the important part of this, which is why it was not causing visible trouble; the array is now rebuilt properly instead, and the safeguard kept as a second line.
  - Critters now count toward their Bestiary entries. The "seen nearby" check only looked at the first two hundred slots, and since critters are placed in the upper range, none of them ever registered. Entries could only be completed by killing or catching.
  - Cultists left over from the ritual are cleared when the Lunar Apocalypse begins, instead of lingering for the rest of it.
  - Lunar Pillars draw a health bar again when they land in a high slot. Ten of the eleven boss bars had been corrected; this one was missed because the game's own name for it is misspelled, so it never matched a search for the right word.
  - Teleporters move enemies in high slots, and no longer leave them permanently marked as mid-teleport.
  - The Mechanical Cart's laser can hit enemies past the two hundredth slot.
  - Mechdusa assembles correctly in the relevant seeds when its head occupies a high slot. This one was our own doing: a change we made let the game record a slot number that another part of the game still refused to accept, and its self-repair was stuck behind the same refusal.
- Boss summon items refuse to summon a second copy again. The item checks whether that boss is already alive by scanning the first two hundred slots, so once the space reserved for bosses overflows it finds nothing and lets you summon a duplicate on top of the first. Two simultaneous mechanical bosses is a louder failure than most things in this list.
- Bosses summoned into the first slot past the reserved boss space were being abandoned halfway through their own setup. The game marks a failed spawn with a specific slot number, and this mod moves where that marker sits; the boss summoner still compared against the old one, so a real boss landing on that number was mistaken for a failure and left without a target or its extended despawn timer. Only reachable once the boss space overflows, which the guaranteed-spawn path does deliberately.
- Windy Day balloons keep track of the slime tied to them at any slot. The balloon validated its partner's slot against the old limit, so above it the pair stopped behaving as a pair.
- Brain of Cthulhu's gravity inversion works when it occupies a high slot, and the game now forgets it correctly when it dies. The Brain records which slot it is in without limit, but both places that read that back ignored anything past the two hundredth, so the effect never applied and the record was never cleared - leaving it pointing at a slot something else had since taken. This only comes up when the space reserved for bosses overflows, which the guaranteed-spawn path deliberately does.
- Talking to a town resident in a high slot now registers in the Bestiary. Previously that entry could never be completed.
- Melee pass, from a sweep of every sword, spear, flail, yoyo, boomerang and melee accessory in the game. Nine separate things were only looking at the first two hundred enemy slots, and since this mod puts ordinary enemies above that, they were failing against nearly every enemy rather than occasionally:
  - Ghastly Glaive's ghast now has something to aim at. It picks a nearby enemy to spawn beside and fly through; finding none, it was spawning on top of the glaive and drifting off in a random direction. That ghast is most of the weapon's damage.
  - Volatile Gelatin works. It only fires when its search finds an enemy, and it never did, so the accessory was completely inert. It was also caught by the immunity-table fault above, so it had two independent reasons to do nothing.
  - Brain of Confusion confuses things again. Its defensive half - confuse everything nearby when you take a hit - applied to nothing.
  - Seedler's thorns aim again. The nut gathers nearby enemies when it bursts and points its thorns at them; with none found the thorns still spawned, but flew in random directions. The weapon appeared to be missing rather than broken, which is a harder thing to report.
  - Daybreak's spread works. Killing a marked enemy is supposed to re-apply the mark to everything close by, which is most of the weapon's value in a crowd.
  - Riding a minecart through enemies deals damage again. It was doing nothing to anything above the two hundredth slot, which is to say nearly everything.
  - Bosses made of several parts credit loot correctly when a part occupies a high slot. This one was dormant in ordinary play, because bosses are kept in the low slots - but the guaranteed-spawn path deliberately overflows that zone, and it was armed for exactly that case.
  - In multiplayer, enemy positions no longer go stale after a teleport for high slots, which could make melee swings test against a position the enemy had already left.
  - Spears stuck in a high-slot enemy draw in the right layer. Cosmetic only.
- Fixed a crash this mod was causing on its own, not one it inherited: widening a search loop let it overflow a fixed-size list the game keeps alongside it. It needed around two hundred enemies close together to trigger, so a Frost Moon at a high cap would find it. Loop widening now grows that list with the loop.
- The Coin Loss Revenge marker - the tombstone that gives your money back if you beat the enemy that killed you - works again. The enemy was always being spawned, but the game then decided the spawn had failed and skipped everything after it: no money-back ping in single-player, and in multiplayer no notification to anyone else, so on a server the revenge enemy existed only for the host and everyone else was fighting nothing. Same "did this spawn succeed?" check as the boss summoner above, in a place the earlier sweep had not looked.
- Enemies of the same type no longer stack on top of each other. A large amount of enemy AI is built around "if another of my kind is close, push away from it", and above the old limit they could not see each other at all, so they converged into a single point instead of spreading out. This was 34 separate places across the two largest enemy AI methods in the game.
- The King and Queen statues can teleport residents that sit in a high slot.
- Hitting one half of the Wall of Flesh now registers on both halves.
- Fixed a fault this mod introduced rather than inherited, in the fused mechanical boss seed. A part looks up which slot its parent occupies; we had widened the search that answers that question but not the check that accepts the answer, so it rejected a perfectly good slot, searched again, got the same answer, and repeated that every single frame - including flagging a network update each time, which on a server is a message per frame that nobody asked for.


## Version 0.7.7.1 - worm cleanup & updated diagnostic tools
- Worms should stop bursting into body parts. Reported as worms being audible for a second or two and then leaving only gore behind - no drops, no kill. Applies to every worm-shaped enemy, vanilla and modded, and to worm bosses.
- Cause: when a worm despawns naturally, its head is supposed to walk down its own body and switch every segment off silently. That walk stops at slot 200. This mod fills ordinary enemies from the top of the array downward, so for every worm it spawns the walk now matches nothing and cleans up nothing - the head vanishes and leaves a live body behind, which then tears itself apart one segment at a time. Each of those self-deletions runs the game's death-effect code, which is where the gore comes from, and none of them drop anything.
- Three more places had the same shape and were fixed with it: the worm AI's own biome-departure cleanup, the Destroyer counting its segments, and the lookup that walks a segment back to its head - the last of which is what a boss health bar asks when deciding what it is drawing.
- Not yet confirmed in play. The broken cleanup is certain from the game's own code; that it produces exactly the reported gore is inferred from it.
- These four were invisible to the loop audit this mod is developed against, which only recognised one of the two ways the game writes such a loop. It now recognises both. That is a tooling gap, not a new bug - the same four have been there since slot zoning was added.
- Worms in high slots also now avoid overlapping each other properly, which is a behaviour change and carries a cost that has not been measured.
- Worm bosses should draw their health bar in the right place when several are alive at once. The bar sits midway between head and tail, and the search for the tail stopped at slot 200 - which only matters once the reserved boss space overflows, as three Destroyers will.
- The audit this mod is developed against now also looks for the ways code assumes 200 slots WITHOUT writing a loop: a bare 200 used as an index or a "nothing here" marker, a fixed-size array, and slot numbers squeezed into a single byte. That last one is how a slot above 255 quietly becomes a different, valid slot. Nothing new turned up in the game itself - everything it flagged was already handled - but it is the shape behind more than one report and it was previously invisible.
- New `/mmm info` is the one to run if you are reporting a problem and don't want to learn the rest. It checks every part of the mod that can go wrong and prints OK or a warning for each - caps, engine patches, NPC arrays, hit-immunity arrays, other mods' arrays, and anything removed to make room - then names the command to run next for whichever one looks wrong. Four lines when nothing is wrong.
- New `/mmm blocked` answers "why is nothing spawning?" directly. Six lines: the game's own crowding budget, the free slot count, all four category ceilings with the one that is full called out, how many spawns have been refused and how many enemies were removed to make room, and a plain-language verdict naming whichever gate is actually shut. Refusals and removals are both silent by design, which is exactly why reports of enemies not spawning have been impossible to diagnose. `spawninfo` is unchanged.

## Version 0.7.7.0 - experimental content-mod compatibility
- Big content mods should mostly work now. With Calamity installed, no enemies spawned at all, that was a headline symptom, and it should be gone now.
- Cause, traced from logs: Calamity sizes two arrays to the game's NPC limit while it is loading, then checks that same limit before indexing them. Both are correct on their own. The limit was being raised after every mod had finished loading, so the arrays were built for 200 slots and the check later approved slot 400. Where that lands matters more than the crash itself - one of the two runs inside the spawn loop and the other inside the enemy update loop, so a single bad index took the whole spawn pass down with it. Hence no enemies rather than a visible error.
- The limit is now raised before any other mod loads, so mods size their own arrays against the real number and no longer need fixing individually. This should help any content mod that builds something per NPC slot, not just Calamity. Reload required; can be turned off.
- The previous per-mod code rewriting is kept as a fallback and now ships off. It could not fix an array a mod had already allocated, and pointing the check at the raised limit while the array stayed small made things worse rather than better.
- Shield of Cthulhu dash damage reaches enemies above slot 199 again, and the Solar Flare dash should too. One of this mod's own patches was failing silently whenever another mod had rewritten the same code first, and the failure took every other patch in that method with it. Traced 208 dash hits landing as high as slot 749 afterwards. **test confirmed by dev** (Shield of Cthulhu; Solar Flare shares the same code and is untested)
- The log is far quieter with a large mod list - roughly 1400 harmless stack traces per session are gone, which matters because real errors were getting buried in them. Loading time itself measured the same either way, so no promises there.
- The same silent-patch-failure fix now also covers the experimental multiplayer packet patches, which had the identical weakness and sit on methods other mods commonly rewrite. They apply on every load, single player included, so this was worth closing whether or not you play multiplayer.
- `/mmmdebug` now reports whether other mods got the real limit, which is the first thing to check if a content mod misbehaves. New `/mmmdebug modarrays` goes further and measures it - it reads back the actual sizes other mods built their NPC arrays at and names any that are still stuck at 200, so a compatibility report can be answered by looking instead of guessing.

## Version 0.7.6.7 - boss checklist compat & cap redistribution
- Bombs, dynamite and grenades should behave again alongside Boss Checklist. With both on they damaged one enemy, skipped the rest of the blast and left the ground intact - but only when something was in range to die. **test confirmed by dev**
- Cause: Boss Checklist sizes an internal array to the game's NPC limit and indexes it by slot number. That limit still reads 200 with this mod on, deliberately - the engine is redirected to the raised value while the number itself is left alone so nothing else misreads it. So any enemy dying above slot 199 ran off the end of that array. The error gets swallowed rather than crashing, and it takes the rest of the frame's work with it, which is why an explosion's damage pass stopped at the first kill and never reached the part that breaks tiles.
- That array is now kept at the raised size. It only does anything when Boss Checklist is loaded.
- The fault is on this side rather than theirs: they ask the documented question and get an honest answer, and raising the ceiling without moving that number is what breaks the assumption. Any mod that sizes something per NPC slot can hit the same thing, so keep reporting them - checking one takes minutes now.
- Checked every other mod installed here while in there. Cheat Sheet's Butcherer only clears the first 200 slots, so it leaves part of a horde standing; harmless, but you will notice it. Nothing else touched the NPC limit at all.
- Town and Boss slots are now 100 each, up from 40 and down from 160, and both sliders stop at 100 so the two can never oversubscribe the 0-199 zone they share. The Boss cut costs less than it looks: a worm's extra segments are exempt from that ceiling by design so it always spawns whole, and the overflow goes to the expanded slots - three Eaters of Worlds already ran about 204 against the old 160. Three Destroyers and three Eaters at 100: full length, map icons intact. **test confirmed by dev**

## Version 0.7.6.6 - segmented-enemies hotfix
- An Eater of Worlds was counting as one boss plus sixty-odd ordinary enemies, so a single fight could swallow most of the enemy budget while the boss budget sat idle. Other worms tag their segments to the head; the Eater doesn't, because it has to be able to split. It should now count as one boss, whole. **test confirmed by dev**
- Worms and Wyverns should no longer arrive chopped. Each segment is a separate spawn, and one turned away by a full enemy budget left a truncated worm, or a torso that promptly deleted itself. Segments now get first claim on a slot, despawning a low-priority mob if the world is completely full. **test confirmed by dev**
- Segments should no longer be despawned out from under a living worm either. Removing one link makes the game delete everything past it, so freeing a single slot could quietly cost twenty.
- Boss health bars should work above slot 200. The bar scanned only the first two hundred slots when picking a boss to follow and refused anything past that, so a boss in the expanded zone got no bar at all. The bars that total up a multi-part body (Eater, Twins, Golem, Moon Lord, Martian Saucer, Pirate Ship, Brain) stopped counting at the same line and could show a fraction of the real health.
- `/mmmdebug slot <i>` now reports an NPC's AI style and whether it belongs to a multi-part body.
- New `/mmmdebug dumpall` writes a full census to the log: every active NPC, its slot, its category, and which rule assigned it. **test confirmed by dev**

## Version 0.7.6.5
- Tier 1 of the Old One's Army should be completable again. Wave 5 sat frozen at 19% while the portals kept producing ordinary enemies and the Dark Mage never appeared, in single-player as much as online. **test confirmed by dev**
- The cause is the 'Old One's Army Wave Length' setting. It multiplies the kills a wave needs, which is right for waves 1 to 4 and wrong for the last one, since that wave ends on the miniboss dying rather than on a count. The game holds it open by parking progress at 139 of 140 and only releases the Dark Mage past half the requirement, so at the default 5x it wants 350 out of a possible 139. Hence 19%, which is 139 out of 700.
- The last wave of each tier now keeps its vanilla length; everything before it still scales as configured. This also covers tier 2 never wrapping up after the Ogre dies. **test confirmed by dev**
- No new world needed if you were stuck. Start the event again. **test confirmed by dev**
- `/mmmdebug event` now reports the wave maths while an event is running: the wave, the kill requirement in use, the progress counter, and whether the Dark Mage's spawn condition passes.

## Version 0.7.6.4 - experimental MP hotfix
- Eight of the server broadcast guards added in 0.7.6.1 were never actually applied. The patch finds them by shape rather than by line number, and its search window was one instruction too narrow to see past padding in the compiled code, so a batch of them was skipped in silence while the rest succeeded. Should match now.
- The ordinary natural-spawn broadcast was missed entirely in 0.7.6.1, and it is the widest-reaching of the family. Every naturally spawned enemy goes through it.
- Correcting 0.7.6.1, which overstated this: a missed spawn broadcast delays rather than erases. The enemy still reaches clients the next time its AI syncs itself, so it appears late, behaves oddly for a moment, or seems to take no damage while a client thinks it is elsewhere. How long that lasts depends on the enemy, which is why it reads as random.
- The Old One's Army gates no longer send a redundant packet on every tick where a portal spawns nothing.
- New `/mmm version`. In multiplayer it reports the **server's** version, which is the one that counts: tModLoader makes the server's mod list authoritative and switches clients to match it, so a server that hasn't updated silently downgrades everyone on it. Include this when reporting a bug from a server.
- A cap-raise bug present since the beginning, unrelated to multiplayer: vanilla uses slot 200 as a "nothing here" placeholder in the spawn routine, because unmodded that slot is permanently empty. With the cap raised it is an ordinary occupied slot, so whoever stood in it could be quietly turned into a Pinky on a rare roll. Rare, harmless, and unattributable if you ever saw it.
- Dev tooling: the loop audit now scans `DD2Event`, and only counts a method as covered when a patch actually widens its loops. It previously counted any patch at all, so a method hooked for an unrelated reason reported all of its loops as safe. That was hiding fourteen of them.

## Version 0.7.6.3 - hotfix
- Town NPCs that *become* town NPCs should now move into the low slots instead of staying put. Transforming changes an NPC where it stands and never picks a new slot, so the Copper Town Slime from 0.7.6.2 was born in an expanded slot and stayed there, invisible to the housing overlay and the townsfolk count until a world reload. It should sort itself out within half a second now. **test confirmed by dev**
- Same repair covers any town NPC that landed high because the low slots were full at the time, and any modded NPC that transforms into one.

## Version 0.7.6.2 - hotfix
- The Copper Town Slime should be obtainable again. A thrown Copper Shortsword looks for a slime to convert but only checked the first 200 slots, and slimes live in the expanded ones, so the pet was simply unobtainable. Not a multiplayer bug, this one was broken in single-player too. **test confirmed by dev**
- Enemies picking up dropped coins had the same cause.
- Checked the other town pet and slime unlocks while in there: the Elder Slime and the bound slimes already work, and the licensed pets were never affected since they arrive as town NPCs.
- Dev tooling: the loop audit now scans `Terraria.Item`. It previously only looked at Player, Projectile, Main and NPC, which is exactly why the Copper Slime loop sat unnoticed until someone reported it.

## Version 0.7.6.1 - experimental MP hotfix
Still **not supported**, still experimental, soft-tested by dev on local host dedicated server.

- The Old One's Army Dark Mage should appear in multiplayer. It was spawning all along, but the server only announces a new NPC to clients when it lands in the first 200 slots, so expanded-slot spawns were announced to nobody. The Dark Mage existed server-side and was invisible to every player, so the wave could never be cleared.
    - False, fixed in v0.7.6.5 **test confirmed by dev**
- Same silence addressed for adds summoned by enemy AI, on-hit spawns, enemies that split when killed, Queen Slime's minions and Faelings. Twenty places, all the same shape, all server-only, so single-player is untouched.
- Old One's Army minibosses (Dark Mage, Ogre, Betsy) now count as Bosses, with the same guaranteed slot as any other boss. Vanilla gives them no boss flag at all, so they were capped alongside regular enemies and despawnable to make room, and a full enemy cap when the wave triggered meant the miniboss never spawned. Applies in single-player too. **test confirmed by dev**

## Version 0.7.6 - experimental multiplayer testing
Multiplayer is still **not supported**. Best-effort fixes for symptoms reported by players who turned out to be in multiplayer. Treat any multiplayer session as a bug-prone test run, and please report what breaks.

- Critters should be catchable in multiplayer. A client can't catch anything itself, it hides the critter locally and asks the server to do the real catch, and the server was throwing that request away above slot 200. The critter then reappeared on the next sync, which is exactly the reported "goes into the net and right back out of it". **test confirmed by dev**
- Enemy invulnerability frames should now sync for expanded-slot enemies. The packet carrying them was being applied to a throwaway NPC and lost, so clients never learned the real window. A plausible cause of the "enemy takes no damage" reports that only ever showed up in multiplayer.
- Debuffs can be cleared from expanded-slot enemies, coin value pings arrive, and a joining player is sent the whole NPC list rather than just the first 200.
- Neutralised an anti-cheat check that could kick a player for referencing a high NPC slot.
- All of it lives in `MMMultiplayer/` behind 'Experimental Multiplayer Fixes' (Debugging & Experimental, ON by default, applies live). Switch it off for untouched vanilla netcode. Single-player is unaffected either way.
- `/mmmdebug` now answers the player who typed it rather than the server console, so it's usable when reporting a multiplayer problem. `/mmmdebug track` says outright that it's single-player only instead of quietly logging nothing. **test confirmed by dev**

## Version 0.7.5
- King Slime should stop ambushing you near the world edges, and a Prismatic Lacewing should stop reappearing seconds after the Empress dies. Neither comes from the normal spawn pool; they roll dice on every spawn attempt, so a raised spawn rate multiplied how often they fired. Their odds now widen by the same factor, keeping them at vanilla frequency at any setting. New 'Normalize Rare Spawns' toggle, ON by default; summoning items are unaffected. **test confirmed by dev**
- The Lacewing is a deliberate exception, since hunting one down shouldn't be a chore. 'Lacewing Spawn Boost' keeps it a few times more common than vanilla (5x by default), dropping to full vanilla rarity for two minutes after the Empress spawns or dies so you don't walk straight into re-summoning her.
- `/mmm spawninfo` now reports the rare-spawn odds actually in effect. **test confirmed by dev**

## Version 0.7.4
- "Weapons randomly stop working" should be resolved. It was never a missed hit; vanilla shaves ~30% damage off a piercing projectile for every enemy it goes through, which is a fair tax over 5 enemies and compounds to 1 damage across a horde. A traced Cool Whip went 33 → 23 → 16 → 11 across four Mimics. **test confirmed by dev**
- The 'No Pierce Falloff' toggles from 0.6 now default ON for Melee / Ranged / Magic, since the whole point of the mod is fighting crowds. Turn them off for literal vanilla behaviour. Extra Pierce and Anti-Tunnel stay off. **test confirmed by dev**
- Whips got their own 'Summon No Pierce Falloff' toggle, also ON by default. Whips count as summon damage rather than melee, so the Melee toggle never covered them, and each carries its own steep decay: a traced Cool Whip hit literal zero from the ninth enemy of a single swing onward. **test confirmed by dev**
- Broadswords should stop connecting only a couple of enemies per swing. In 1.4.4 the big swords swing as a projectile with a hard target cap baked in: Night's Edge stops after 2, Excalibur and Terra Blade after 3, and the rest of the swing deals nothing. A traced Night's Edge landed on exactly 4 enemies per swing in a crowd of hundreds. 'Melee Extra Pierce' now defaults to 5, matching Ranged. **test confirmed by dev**
- Debug tooling: the hit tracker now covers swung weapons, splits the melee gates by low and high slot, and no longer burns its whole log budget on idle bystanders.

## Version 0.7.3
- Rare critters (Prismatic Lacewing, Truffle Worm, gold/gem critters) should no longer be squeezed out by a full Critter cap. This could be why Empress "wouldn't spawn": the Lacewing that summons her is a critter, and at high spawn rates the critter cap sits permanently full of bunnies. Same fix keeps Duke Fishron's Truffle Worm spawnable, and rare critters are never despawned to make room. **test confirmed by dev**

## Version 0.7.2
- Bug nets should catch critters again. The catch scan only looked at slots 0-199, and critters live in the expanded ones, so nets caught literally nothing in Expanded mode. **test confirmed by dev**
- The invasion progress bar should show up again. The "is an invasion happening near me" check was slot-limited too, so invasions looked endless. **test confirmed by dev**
- Lunatic Cultist ritual and statue spawn limits also patched for the expanded slots.
- New dev tool `tools/audit-npc-loops.sh` audits the game's hardcoded 0-199 NPC loops against the mod's patch list, so remaining gaps are a checklist instead of guesswork. New `/mmmdebug event` reports invasion, moon and pillar state plus the low-vs-high slot split.

## Version 0.7.1
- In-game enemy counters can count past 255. They were stored in a single byte. **test confirmed by dev**
- Lifeform Analyzer works past slot 200. It scanned only 0-199 and stored the found NPC's slot in a byte, so rare creatures higher up were invisible or misidentified. It now also prioritises rescuable NPCs over golden critters and rare enemies. **test confirmed by dev**
- Rescue NPCs are recognised as town NPCs and live in the low slots in Expanded mode. **test confirmed by dev**
- Worm-segment guard: in a packed world the slot-replace fallback no longer overwrites a multi-segment boss's own segments.

## Version 0.7
- New Mode setting: Default (vanilla 200 limit, no engine patching) vs Expanded (raised cap). **test confirmed by dev**
- Despawn-to-make-room in Default mode: low-priority mobs are despawned to free slots for town NPCs and bosses, including multi-slot ones. Visible 'pop-out' of despawned enemies. **test confirmed by dev**
- First-pass config overhaul: pages reordered and grouped, tooltips rewritten to state what each setting does, its effect, which mode it applies to, and how settings interact.

## Version 0.6
- Multi-hit melee projectiles (Terra Blade beam, flails, Terraprisma, Night's Edge) should damage enemies in the expanded slots again. **test confirmed by dev**
- New Horde Combat config page: per-class Extra Pierce, Anti-Tunnel, and No Pierce Falloff (stops piercing shots cratering to near-zero damage across a crowd).

## !! Post v0.5 has been entirely vibe coded, pre had a fair amount of oversight & correction
## Version 0.5
- Old One's Army should work end-to-end at the raised cap (crystal renders, waves, loot, victory). Tested a couple of times in isolation, not during a full playthrough.
- New Old One's Army controls: spawn-rate ramp, wave length, and normal mob-spawn suppression.
- All sentries should auto-target enemies in the expanded slots (Frost Hydra, Rainbow Crystal, Houndius Shootius, Queen Spider, Lunar Portal).

## Version 0.4
- Moon-event minibosses should stop over-spawning. The per-type "max N" limits now count the full NPC range.
- Frost Moon wave-20 boss counts limited to avoid slowdown. (Lag was absolutely horrible with 500+ bosses.)
- New Event Length page: invasion size and moon wave-length multipliers. Invasions, eclipses, blood moons and Lunar Pillars checked at the 750 cap.

## Version 0.3
- Minions, homing projectiles and whip targeting should reach and damage enemies in the expanded slots.
- Projectile hit-cooldowns clear for expanded slots again. They never did, which made mobs up there un-hittable.

## Version 0.2
- Foundation: four-category NPC reservation and the experimental engine cap raise (default 750), save/reload-safe, with the first General / Biome / Spawn Item config pages and debug tooling.

## Version 0.1
- At this stage it was a simple spawn-rate modifier mod, inspired by **youtuber @wildlmao's** 30X spawn-rate challenge run.


# Credits & Acknowledgements
- **[tml-NPCUnlimiter](https://github.com/DarioDaF/tml-NPCUnlimiter)** by DarioDaF, original reference this mod's cap-raising groundwork was reverse-engineered and learned from, before being reimplemented here.
