# CLIPERNATOR — Design Reference

## Contents

- [Project and design notes](#project-and-design-notes)
- [Desktop and Task Manager](#desktop-and-task-manager)
- [Item rules](#item-rules)
- [Status effects](#status-effects)
- [Item pools](#item-pools)
- [Glowsticks and melee](#glowsticks--melee)
- [Enemy behaviors](#enemy-behaviors)
- [Offscreen windows](#offscreen-windows)
- [Sound effects](#sound-effects)

---

## Project and Design Notes

### Game and workflow

- "Entities" usually refers to both the player and enemies, but can also refer to bosses or projectiles
- Goal is to make floor 1 & 2 as good as possible before adding more floors
- But right now focusing on floor 1
- I am trying to make this a good game, I do not want to cut corners
- When suggesting changes, tell me what part of the code to add or change, do not remake entire files unless necessary
- This document should be updated after any signifcant changes
- Sometimes game states are modified for play testing. I'm not playing 30 minutes until wave 19 to see if mirror maze is reflectable with bowling balls.
- Healing is currently the most basic and untouched mechanic. Any enemy you kill heals 8 HP.
- I think a good sound design philosphy is that you should be able to generally know what is happening with your eyes closed. Implimenting idle sound for enemies hopefully does this, and makes them feel more alive. Idle sounds choose randomly between all existing idle sounds for an enemy, and plays that sound when the enemy is only moving or doing nothing (eg, not attacking). Under those conditions, they will play under a random timer of 2-6 seconds. These sounds should only be heard from enemies that are near CLippy; the farther away the enemy the quieter the idle sounds, until they cannot be heard. These idle sound should also be given a random pitch shift for added varience.

### Difficulty

- **Easy:** 150 starting health, 12 ammo, enemies move at 0.85x speed and deal 0.7x damage; no opening item picks, then an in-game item choice every 3 completed waves.
- **Normal:** 100 starting health, 8 ammo, enemies move at 1.1x speed and deal normal damage; 1 opening item pick, then an in-game item choice every 4 completed waves. Opening item picks are retained when retrying after death.
- **Hard:** 70 starting health, 6 ammo, enemies move at 1.4x speed and deal 1.5x damage; 2 opening item picks, then an in-game item choice every 5 completed waves. Ordinary enemy chip-drop chance is doubled (20%, up from 10%). Opening item picks are retained when retrying after death.
- Difficulty does not alter enemy HP. Wave progression still increases enemy HP and speed independently. Email chip rewards retain their separate difficulty modifiers (0.75x / 1x / 1.5x). Boss-transition waves retain their special flow instead of opening a normal wave item choice.
- **Damage invincibility:** After a direct hit, invincibility duration is based on actual health lost relative to maximum health. On Easy, losing less than 50% grants 0.66 seconds; losing 50% or more grants 1 second. On Normal and Hard, those durations are 0.33 and 0.5 seconds, respectively. Damage-over-time ticks do not grant invincibility. The Utensil knife's bleed application uses its 5%-of-max-health tick amount to choose the lower duration.

- **Enemy attack tuning:** Easy retains the existing pace. On Normal and Hard, Utensil attacks and COR attacks are 1.3x faster; Water Balloon and Party Hat attack cadence is unchanged. Gift Boxes wind up for 2 seconds before proximity detonation on Normal and Hard (3 seconds on Easy); their separate thrown fuse is unchanged. Utensil and Party Hat predict player movement with low accuracy on Easy, medium accuracy on Normal, and high accuracy on Hard. These difficulty adjustments do not scale with wave level.

### Desktop

- Use MS Sans Serif for most UI, and Fixedsys sparingly for code-like or legacy text areas. 
- Keep the humorous minimize behavior: the game closes down to a tiny tab in the middle of the screen.
- The MGW (main game window) and the simulated offscreen windows are part of the game world, not separate OS windows or separate game simulations.
- **Hotbar** means the Windows-style taskbar along the bottom edge of the full-screen desktop (Start, app buttons, active-window button, audio/settings controls, and clock). It does not mean the MGW's bottom bar; that is only a thin window border/status strip.
- The post-boot desktop and its taskbar are HTML UI. The BIOS, loading, bluescreen, and other intro sequences continue to use canvas for their animation.
- Desktop icons and error dialogs are HTML elements so their text, buttons, and click targets are independent of canvas drawing.

### Desktop applications

- WonderWeb opens a resizable, draggable local browser window with Home and ChipShop tabs. Its Home shortcuts open Email and Trash as tabs; selecting an already embedded app from its shortcut detaches it into an individual window. Dragging any tab, including ChipShop, outside the browser detaches it into a bounded, resizable window placed around the drop cursor.
- ChipShop is WonderWeb's retro software store. Listings are added to a cart first; installing one charges its chips and applies it to the current run. Customer Profile lists installed listings for that run, and Help explains the shop flow; either replaces the content below the navigation while the masthead and links remain visible. Health, damage, and speed upgrades use floppy-disk art (blue, red, and amber respectively); other listings use item art or placeholders.
- ChipShop's catalog displays random part numbers and occasional discounts. Listings for items acquired as wave rewards or field pickups are removed from stock after a brief red fade. Each of two banner slots independently has a 50% chance to show an ad at restock, and each successful installation has a 50% chance to generate another ad. Ads show the promoted item's or upgrade's sprite; clicking a normal ad applies its discount, while 20% of ads instead open one moving, Virus-sprite window that replicates from each existing window every 3 seconds on Easy, 2 seconds on Normal, or 1 second on Hard, up to 15 at once. Each Virus window has its own Task Manager entry and can be ended individually; its audio stops when it closes. The store uses one repeating gift-box wallpaper, tinted purple on Floor 2.
- When Email or Trash is open in a WonderWeb tab, the tab page is white around the centered app. Tabs have no close buttons; drag a tab outside the WonderWeb window to detach it into its own window. Enemy entities under the Email repair effect pulse green for its duration.
- Opening-sequence item-draft selections use the BIOS confirmation sound; `ItemConfirm` is reserved for in-game item choices, pickups, and relic unlocks.
- Email is a draggable inbox window when opened from the desktop and does not pause an active run. Opening it from WonderWeb embeds it in a browser tab. Offers expire after 20–60 seconds of active gameplay; random mail is checked once per active minute with a 50% chance.
- New email plays a notification chime, bounces the Email hotbar icon briefly, and shows a blinking unread count. Hovering the icon shows the unread total; opening the inbox plays its open cue.
- The inbox lists messages by soonest expiry, with unread messages bolded, an expiry bar, a preview, and up to two message-specific actions. Selecting a message is always safe.
- Bounties and terms agreements count complete waves, starting with the next full wave. Bounties fail without penalty if their accepted condition is broken; terms must be scrolled to the bottom before acceptance and apply their stated modifier.
- Spam consequences happen only through its link button; reporting spam rewards a chip, while reporting a real offer only deletes it. Opening spam has a 25% chance to make all enemies pulse green and heal 5% of their maximum health per second for 5 seconds (up to 25% total). System notices provide information without rewards.
- The desktop Trash icon opens a draggable item-uninstall window without pausing the run; opening it from WonderWeb embeds it in a browser tab. It lists owned items as sprite-only tiles, previews the selected item above the grid, and shows its value/action in a full-height side panel. Items are worth 2 chips by default; Triple Layered Cake, Popcorn Bowl, and Full Clown Mode are worth 4, while Quadruple Layered Cake is worth 8. Uninstalling removes an item from the available loadout and clears its persistent effect; an already-running timed effect finishes normally. Dependent upgrades are removed with their parent, and lower cake tiers do not return after uninstalling an upgrade.
- Trash opening and successful item uninstall play the dedicated `TrashOpen` and `TrashUse` sound effects.
- Opening-sequence item-draft selections use the BIOS confirmation sound; `ItemConfirm` is reserved for in-game item choices, pickups, and relic unlocks.

---

## Desktop and Task Manager

The Task Manager is a draggable HTML desktop window opened from its hotbar icon. It does not pause gameplay and has three tabs:

- **Applications** lists Email, WonderWeb, Trash, Virus Pop-ups, and Task Manager with a Running/Not running status. Click rows to select them; Ctrl/Cmd-click, Shift-click, and dragging support multi-selection. **End Task** closes selected applications. The game window, enemies, and world objects are intentionally not endable from this tab.
- **Processes** shows one row per active enemy type, plus Clippy and active system objects (Chippy, chips, and field items). Rows include a single-sprite icon, program name, user category, and damage attributed to Clippy's health loss where the source enemy is known. Enemies are `LOCAL`, CORs and objects are `SYSTEM`, and Clippy is `USER`.
- **Performance** reports current health, chips, active enemy count, and the next process-patch cost.

Selecting an enemy process enables **Damage Process** when enough chips are available. Each enemy type can be patched once per run: the patch costs 7 chips initially, then the price increases by 7 chips after each successful patch. It reduces that type's movement, damage to Clippy, and maximum/current health by 30%; future spawns of that type also receive reduced health and movement. The patch state and escalating price reset when a new run starts. CORs do not have a health pool, so their patch affects movement and damage only.

---

## Item Rules
1. Items can be permanent or temporary
2. Items can affect the player, enemies, environment, or a combination
3. Items can have only positive effects, or both positive and negative effects (never only negative, unless the negative effect can be positive when combined with another item)
4. Items can and should interact with each other
5. Item names should be at least loosely related to their effect

---

## Status Effects
- **Leaking** — applied by the Utensil's knife; deals 5% of the entitiy's max health once per second for 3 seconds. Reapplications add another 3 seconds. Affected entities are tinted grey, and active player status is shown in the pause menu.
- Repairing - heals 5% of an entity's max health once per second for 5 seconds. Reapplications add another 5 seconds. Affected entities pulse green, and active player status is shown in the pause menu.
---
## Item Pools

### Floor 1 Items (ALL_ITEM_IDS)
- **Birthday Party** 🎂 — all enemies lose movement for 3 seconds. Temporary, field pickup, 
- **Golden Cookie** 🍪 — 7x speed + 7x reload speed for 7 seconds. Temporary, field pickup
- **Double Layered Cake** 🍰🍰 — every bullet: 40% dud, 60% 2x damage. Permanent
- **Triple Layered Cake** 🍰🍰🍰 — every bullet: 45% dud, 55% 3x damage. Replaces Double. Permanent
- **Quadruple Layered Cake** 🍰🍰🍰🍰 — every bullet: 50% dud, 50% 4x damage. Replaces Triple. Permanent
- **Bouncy House** 🏠 — bullets, enemies, and player all bounce off walls. Permanent
- **Party Popper** 🎉 (Dash) — SHIFT to dash, damages enemies on contact, 3 charges. Permanent
- **Shake Fizzle Pop** 🥤 — meter fills over time; when full, Clippy has a dramatic stretch-and-snap-back animation over a 1-second effect window; while full: +speed +damage; on hit: shockwave burst and meter resets. Permanent
- **Flawless Baking** 🧁 — complete a wave without taking damage: +2 max ammo. Permanent
- **Cursed Candles** 🕯️ — 5 candles orbit player, drain 5 HP/sec, each lit candle adds +2 bullets/shot. Candles relight over time. Permanent

### Floor 2 Items (FLOOR2_ITEM_IDS)
- **Mirror Maze** 🪞 — one shard orbits player; shoot the shard to redirect bullets toward nearest enemy or shard; kills spawn new shards. Permanent
- **Popcorn Bucket** 🍿 — enemies drop kernels on death; collect 5 for a 4-second bullet explosion frenzy. Permanent
- **Raging Rings** 💫 — player bullets that touch the player begin orbiting at 3x damage, max 16 rings; Permanent
- **Bowling Balls** 🎳 — Pierces enemies, damages each one it passes through (no b.life = 0 on hit)
   - Explodes on expiry/too many bounces
   - Reflectable by glowstick (already handled since tickMeleeWindow iterates gs.bullets — just needs to not skip isBowlingBall)
   - Mirror shard hit → redirected ball + spawn second ball toward nearest enemy
   - Grey preview circle at gun tip while queued
   - Always uses full cake multiplier, never dud
   
- **Tightrope Boots** 👢 — +200% move speed. Permanent
- **Clownish** 🔵 — a nose grows over time; when fully grown and near an enemy it honks, emitting two expanding sound waves that confuse all enemies they pass through. Permanent

### General Items (any floor, ~20% chance, GENERAL_ITEM_IDS)
- **Paper Cuts** 📄 — any enemy that has taken damage loses 1 HP per second until dead. Permanent
- **Extra Clips** 📎 — +15% max HP and +15% max ammo, full heal on pickup. Stacks. Permanent
- *(needs at least 5 more items in this pool — office/technology/retro theme)*



---

## Glowsticks / Melee
- Right-click or F to activate
- everything reflected is explosive
- Activates an instant hitbox box in front of the player for `MELEE_ACTIVE_FRAMES` frames
- Zero delay between button press and hitbox being live
- Reflects enemy bullets and raging ring bullets toward the player's cursor as explosive shots
- Cannonball enemies can be redirected by glowstick at any time (not just while charging)
- **No cooldown on successful reflect** — cooldown only applies on miss
- Brief game freeze (explosionFreezeTimer) on successful reflect
- Melee also damages enemies in front for baseDamage * 3

---

## Enemy Behaviors

### Floor 1
- **Utensil** (fork/knife/spoon) — body drifts toward player; orbiting utensil launches at player on a timer; knife bleeds, spoon knocks back, fork grabs and slows. The ForkGrab2 sound effct should play when the fork grabs Clippy; when it grabs anything else, ForkGrab should play.
- **Water Balloon** — wanders but steers back toward Clippy when beyond its leash distance; periodically fires tears at Clippy. In Hard mode, a balloon ridden by a Party Hat occasionally circles quickly toward Clippy while firing a red homing volley.
- **Gift Box** — slow wind-up explosion on proximity; player can grab and throw it
- **Party Hat** — fast, periodically speed-dives at player
- **AntiPie** (wave 11) — the desktop program expands the MGW arena before the boss appears. AntiPie enters with a three-layer sequence: the first layer reaches its stacked position by the 11th fall frame and bounces in place through the remaining fall frames; the upper layers use their own fall timing. Each completed layer immediately begins its spin animation as the next layer falls into position. During combat, all layers follow AntiPie's shared movement with small, desynchronized circular offsets of their own. The middle layer's spin sheet has 44 frames in a 4-column, 11-row grid. Combat phases are temporarily disabled while the appearance is refined.

### Floor 2


- **Cannonball** — telegraphs then charges across arena; can be reflected by glowstick at any time into an explosion
- **Ringmaster** — flees player, buffs nearby enemies (speed, size, damage, HP); enemies in aura long enough reach Critical Mass (immune to explosives, 3x damage, explode on contact)
- **Juggler** — captures nearby enemies and juggles them; throws arc balls and captured enemies at player; orbits ringmaster if one is nearby
- Clown car - drives around and throws clowns
- Clowns - chases enemies, gives them extra speed when on them
- **Boss 2** (wave 26) — spiral, summon, and volley phases; phase 2 at 50% HP

---

## Offscreen Windows

- Enemies that move beyond the MGW's world bounds get an in-page floating window that renders the shared game scene around them. Enemies still update and interact through the normal simulation; the window is another camera/view, not a separate arena.
- Nearby offscreen enemies can share a window. Their title lists the enemy types, and the camera frames the group. Enemy windows can be dragged; dragging moves the contained enemies and their world positions together.
- The MGW can be dragged only while its full window remains inside the browser viewport. Entities and world objects inside it travel with the window; offscreen objects keep their desktop position and are rebased into MGW coordinates as the window moves over them.
- Enemy windows show distance beyond the physical viewport edge, shrink, and gray progressively with distance. Non-boss enemies more than 500 screen pixels beyond an edge take 3 damage per second until they return or are defeated.
- Chip drops outside the MGW get their own small camera window, so they remain visible after their source enemy is gone.
- When an enemy window overlaps the MGW, its enemies merge back into the MGW.
- Clippy gets a non-draggable window while outside the MGW. Clippy remains controllable and can aim/shoot using the offscreen view. Remaining outside costs 3 HP per second.

The basic window, dragging, and off-screen-distance behaviors are implemented. Cross-window gameplay is still experimental:

- The utensil's launched attacks can travel beyond the MGW boundary, and fork-thrown enemies are not immediately clamped back into it. These changes are scoped to utensil attacks and fork throws; they do not yet guarantee that every projectile or enemy mechanic works seamlessly across all window boundaries.
- Mini-window canvases have a black background. The grid is still drawn only over the MGW's world bounds; it does not extend across the full mini-window view.
- Mechanics that assume the MGW bounds are hard arena walls (projectile culling, collision, enemy cleanup, knockback, boss attacks, and merge positioning) still need review before relying on cross-window interactions for balance.

---

## Sound Effects

Sound effects are registered in `jsstuff/sounds.js`. “Wired” means the sound is currently triggered by the listed game event; “unused” means the file is present but has no gameplay hook yet.

### Player

| File | Intended event / status |
|---|---|
| `PlayerDamage.mp3` | Wired: player takes damage from enemy contact or a hostile projectile. |
| `ClippyDamage.mp3` | Wired: Clippy takes damage; used alongside `PlayerDamage` on relevant hits. |
| `ClippyDeath.mp3` | Wired: game over. |
| `ClippySpeak.mp3` | Wired: plays with Clippy’s randomized reaction whenever paying Chippy’s health cost. |
| `NotAllowed.mp3` | Wired: plays when an attempted interaction cannot succeed under current conditions, such as Chippy rejecting a health payment, Chippy being out of range or busy, Glowsticks being on cooldown, or using the prize wheel on the wrong floor or without enough tickets. |
| `Shoot1.mp3`–`Shoot4.mp3` | Wired: randomized player shot sounds. |
| `ReloadStart1.mp3`–`ReloadStart3.mp3` | Wired: randomized reload-start cue. |
| `ReloadFinish.mp3` | Wired: reload completes. |
| `SpeedUp.mp3` | Unused for now; reserved for a future speed-up event. |
| `RelicAquire.mp3` | Wired: Glowsticks, the current permanent relic/upgrade, are unlocked. Filename spelling matches the asset. |

### Bullets

| File | Intended event / status |
|---|---|
| `NormalHit1.mp3`, `NormalBulletHit.mp3` | Wired: ordinary player bullet hits an enemy; randomized between the two available impact sounds. |
| `2xHit.mp3`, `3xHit.mp3`, `4xHit.mp3` | Wired: player bullets hit with the corresponding damage multiplier. |
| `BowlingBallBounce.mp3` | Wired: bowling ball bounces. |
| `BowlingBallHit.mp3` | Wired: bowling ball hits an enemy. |
| `DudHit.mp3` | Wired: dud player bullets hit an enemy. |
| `WaterTearHit.mp3`, `BloodTearHit.mp3` | Wired: water or red tear bullets hit Clippy, respectively. |
| `BouncyBullet.mp3` | Wired: a bullet ricochets from a wall while Bouncy House is active. |
| `bullets/Shoot1.mp3` | Unused: player firing already uses the four files under `player/`; this duplicate is not layered over them. |

### Enemies

| File | Intended event / status |
|---|---|
| `Utensil/UtensilSpawn.mp3` | Wired: a Utensil spawns. |
| `Utensil/UtensilIdle1.mp3` | Wired: plays while a Utensil is idle or recovering; randomized 2–6 second interval, volume falls with distance, and pitch shifts slightly. `UtensilIdle2.mp3` is not present in the repository yet. |
| `Utensil/Fork/ForkHit.mp3` | Wired: a fork makes contact with its target. |
| `Utensil/Fork/ForkAttack.mp3` | Wired: a fork launches toward its target, separate from the hit and grab sounds. |
| `Utensil/Fork/ForkThrow.mp3` | Wired: a fork throws a grabbed enemy. |
| `Utensil/Fork/ForkGrab.mp3`, `ForkGrab2.mp3` | Wired: randomized cue when the fork grabs the player. |
| `Utensil/Spoon/SpoonDamage.mp3` | Wired: a spoon damages the player. |
| `PartyHat/PartyHatSpawn.mp3` | Wired: a Party Hat spawns. |
| `PartyHat/PartyHatIdle1.mp3`, `PartyHatIdle2.mp3` | Wired: randomly selected while a Party Hat is idle, recovering, or riding; randomized 2–6 second interval, distance falloff, and pitch shift. |
| `PartyHat/PartyHatAttack.mp3` | Wired: a Party Hat begins its dive attack. |
| `PartyHat/PartyHatRecover.mp3` | Wired: plays as the Party Hat starts its recovery bounce after a dive. |
| `PartyHat/PartyHatRide.mp3`, `PartyHatRide2.mp3` | Wired: randomized cue when a Party Hat rides an enemy. |
| `PartyHat/PartyHatDrop.mp3` | Wired: a Party Hat loses its ride target. |
| `PartyHat/PartyHatDie.mp3` | Wired: a Party Hat entity is destroyed. |
| `GiftBox/GiftBoxWindUp.mp3` | Wired: winds forward while the player is in range and reverses as its fuse winds down out of range; silence when fully unwound. |
| `GiftBox/GiftBoxSpawn.mp3` | Wired: a Gift Box spawns. |
| `WaterBalloon/BalloonSpawn.mp3` | Wired: a Water Balloon enemy spawns. |
| `WaterBalloon/WaterBalloonIdle1.mp3`, `WaterBalloonIdle2.mp3` | Wired: randomly selected while roaming or turning back to roam; randomized 2–6 second interval, distance falloff, and pitch shift. |
| `WaterBalloon/WaterBalloonWindUp.mp3`, `WaterBalloonDeath.mp3` | Wired: shooting animation begins / Water Balloon is destroyed. |
| `CakeBoss/FrostingLaunch.mp3` | Wired: the Cake Boss launches frosting projectiles. |
| `CakeBoss/FrostingHit.mp3` | Wired: a frosting projectile lands. |

### Chippy, Chips, and Items

| File | Intended event / status |
|---|---|
| `Chippy/ChippyUse.mp3` | Wired: first Chippy interaction, when the health payment starts production. |
| `Chippy/ChippyClick.mp3` | Wired: repeated spin cue during Chippy’s long spin; cues become progressively farther apart as it slows. No sound is used during Produce until a separate sound is available. |
| `Chippy/ChippyFinish.mp3` | Wired: the long spin reaches its final frame and stops. |
| `Chips/ChipPickup.mp3` | Wired: a normal chip is collected. |
| `Chips/GoldenChipTarget.mp3` | Wired as a loop: plays while at least one golden chip is magnetized and homing toward the player. |
| `Chips/GoldenChipPickup.mp3` | Wired: a golden chip is collected, including from Chippy. |
| `items/ItemConfirm.mp3` | Wired: confirms an in-game item choice, plays when an item is picked up, and plays when Glowsticks are unlocked. Opening-sequence item drafts use `opening/confirm.mp3`. |
| `items/ShakeFizzlePop/ShakeFizzlePopBuildUp.wav` | Wired as a loop while Shake Fizzle Pop charges; pauses and resumes with the game, and stops/resets when interrupted or when the charge completes. |
| `items/ShakeFizzlePop/ShakeFizzlePopExplosion.mp3` | Wired: plays when an incomplete Shake Fizzle Pop charge is lost; volume scales with charge progress. |
| `items/ShakeFizzlePop/ShakeFizzlePopSeal.mp3` | Wired: plays when Shake Fizzle Pop reaches full charge. |
| `items/BirthdayParty/BirthdayParty.mp3` | Wired: intended to play when the Birthday Party item effect activates and freezes enemy movement. The current file is 1 byte and needs valid audio data to be audible. |
| `items/ItemReveal.mp3` | Wired: plays at normal speed when in-game item choices appear; cards reveal immediately, at about +0.67 seconds, and at about +1.33 seconds, each with a 1.5-second impact-scale animation. The fourth Floor 2 card reveals with the third. |
| `misc/CandleLight.mp3` | Wired: plays whenever one of the player's Cursed Candles relights. Reuse this cue for future boss-candle lighting events. |
| `misc/Explosions/PartyExplosion.mp3` | Wired: plays on explosive projectiles, Gift Box explosions, and the full Shake Fizzle Pop shockwave, with slight randomized pitch variation. |
| `misc/Virus.mp3` | Wired as an independent loop for each Virus-ad pop-up; each loop stops when its window closes. |

### Interface and Opening Sequence

| File | Intended event / status |
|---|---|
| `UI/PauseSound.mp3` | Wired: entering the pause menu. Starts directly from the pause key event; pausing the game loop does not prevent audio playback. |
| `UI/Transition/MGWShake.mp3`, `MGWExpand.mp3` | Wired: play as the MGW shake and expansion phases begin during the ANTIPIE transition. |
| `UI/Email/EmailNotification.mp3` | Wired: a new message arrives. |
| `UI/Email/EmailOpen.mp3` | Wired: opening the inbox or selecting an unread message. |
| `UI/Email/EmailAccept.mp3`, `EmailReject.mp3` | Wired: accepting/rejecting an offer. |
| `UI/Trash/TrashOpen.mp3` | Wired: opening the Trash window. |
| `UI/Trash/TrashUse.mp3` | Wired: successfully uninstalling an item. |
| `misc/Waves/WaveComplete.mp3` | Wired: a wave is completed. |
| `misc/CreepySound.mp3`, `misc/OMINI.mp3` | Unused, as requested; reserved for later. |
| `opening/bluescreen.mp3` | Wired: opening sequence blue-screen effect. |
| `opening/click.mp3` | Wired: opening/interface click. |
| `opening/confirm.mp3` | Wired: opening-sequence confirmation outside item selection. |
| `opening/fixing.mp3` | Wired: opening sequence repair effect. |
| `opening/startup1.mp3`, `startup2.ogg`, `startup3.mp3` | Wired: opening computer startup sequence. |
| `opening/startup2.mp3` | Unused duplicate; the opening sequence uses `startup2.ogg`. |
| `opening/switch.mp3` | Wired: opening-sequence selection navigation. |
| `opening/typing1.mp3`–`typing3.mp3` | Wired: randomized opening-sequence typing sounds. |

---

A utility slot on the top right, on the bottom right, and the top left. 

Top Left (3rd slot): Yellow Border + Yellow Background
Top Right (Primary slot): Gray Border + Yellow Background
Bottom Right (2nd slot): Gray Border + Gray Background