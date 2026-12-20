# Crown Siege

A real-time lane-battle card game in 3D, rendered with [Three.js](https://threejs.org/). The whole game is one self-contained file, `index.html`: Three.js (MIT license) is embedded in it, so there's no build step and it works offline.

## Play

Open `index.html` in any modern browser with WebGL. On a laptop or desktop it switches to a widescreen layout automatically: the arena fills the screen and your cards sit in a sidebar. Press **F** (or ⛶) for fullscreen; Settings → Layout can force Phone or Desktop.

On a phone it plays in portrait or landscape. Turned sideways, it switches to a compact layout with the arena on the left and your cards in a narrow sidebar. Notched screens are handled. iPhone Safari has no fullscreen mode for web pages, so use **Share → Add to Home Screen** and launch it from there to play full screen.

- Pick 8 of the 12 cards for your deck, choose a difficulty and press **Battle**.
- Drag a card onto your (bottom) half of the arena, or tap a card and then tap where to deploy it. On a keyboard, `1`–`4` select cards, `Esc` deselects or pauses, and `F` toggles fullscreen.
- Mana refills over time. It refills twice as fast in the last minute and three times as fast in overtime.
- A side tower is worth 1 crown and the king tower is worth 3. Destroying a side tower lets you deploy deeper into that lane.
- When the 3:00 clock runs out, the player with the most crowns wins. A tie goes to a sudden-death overtime.

## Cards

| Card | Cost | Notes |
|---|---|---|
| Squire | 3 | Sturdy melee fighter |
| Rangers | 3 | Two archers that can hit air |
| Stone Golem | 5 | Huge tank that only attacks buildings |
| Goblin Pack | 2 | Three fast melee units |
| Pyromancer | 5 | Ranged splash attacks that hit air |
| Bat Swarm | 2 | Four flying units |
| Ember Drake | 4 | Flying, ranged splash |
| War Bull | 4 | Fast charger that only attacks buildings |
| Bone Horde | 3 | Eight fragile skeletons |
| Cannon | 3 | Defensive building that lasts 30s and hits ground only |
| Fireball | 4 | Heavy area damage spell |
| Shock | 2 | Light area damage plus a short stun |
| Frost | 4 | Freezes enemies (and towers) for 3.5s |
| Grove Mender | 4 | Heals nearby allied troops every second |
| Bomber | 3 | Lobs splash bombs, ground only |
| Arcane Spire | 5 | Building with a beam whose damage ramps up the longer it stays on one target |
| Elder Treant | 5 | Epic tank that splits into 3 saplings when it dies |
| Storm Caller | 4 | Legendary; lightning that chains to 3 enemies |
| Shadow Reaper | 4 | Legendary; fast melee that heals itself on every hit |
| Javelin Imps | 2 | Common; three ranged imps that hit air |
| Shield Wall | 3 | Common; two tough shield bearers |
| Ember Sprites | 1 | Common; three flyers that explode on contact |
| Pikemen | 3 | Common; long-reach spear squad |
| Arrow Volley | 3 | Common spell; wide rain of arrows |
| Watchtower | 3 | Common building; archer post that hits air |
| Battle Monk | 4 | Rare; punches knock enemies back |
| Lancer Knight | 4 | Rare; after moving 2s, charges for double damage |
| Healing Spring | 3 | Rare spell; heals your troops |
| Mortar | 4 | Rare building; very long-range splash, can't hit close targets |
| Gargoyle Trio | 4 | Rare; three stone flyers |
| Necromancer | 5 | Rare; raises 2 skeletons every 6s |
| Plague Cloud | 4 | Epic spell; poison zone that damages and slows for 5s |
| Quicksand | 3 | Epic spell; slows enemies for 5s |
| Bomb Balloon | 5 | Epic; flies to buildings, drops a bomb when it dies |
| Whirlwind Berserker | 4 | Epic; spin attack hits everything around |
| Frost Weaver | 4 | Legendary; ice bolts slow targets |
| Phoenix | 5 | Legendary; reborn from its egg once |
| Magma Wyrm | 7 | Legendary; flying tank that bursts into 6 wyrmlings |
| Blade Dancer | 4 | Champion; Whirling Dash ability hits up to 4 enemies |
| Frost Matriarch | 4 | Champion; Glacial Nova ability freezes everything nearby |
| Sun Paladin | 4 | Champion; tap the ability button for Radiant Aegis (2 mana: 3s invulnerable and heals). One champion per deck |

## Adventure & tournament

- **Adventure** (🗺️ tab): 6 chapters, one per arena, with 5 levels each on a map. Levels have themed enemy decks (swarm, flying, tank), special rules (modifiers or faster enemy mana) and a **boss** at the end of each chapter: Bramble King, Dune Devourer, Frost Colossus, Infernal Titan, Bog Hag and Star Sentinel. Each boss is a giant crowned unit with its own powers and a boss health bar. Earn 1–3 stars per level (by crowns); first clears give gold, gems and (for bosses) chests, and 8 or 15 stars in a chapter unlock star chests. Beating a boss unlocks the next chapter.
- **Royal Tournament** (Events tab): an 8-player single-elimination bracket against named rivals who get tougher each round. Rewards grow with every round, up to a Magical Chest, 600 gold and 50 gems for the champion. Free once a day.
- **Card lore:** every card has a flavour line in its details.
- New achievements for adventure and tournament progress.

## Randomness

- **Critical hits:** every attack has a chance to deal ×1.75 damage ("CRIT!"). The base chance is 8% (towers 5%), higher for Shadow Reaper (25%), Blade Dancer (20%) and Whirlwind Berserker (12%).
- **Arena events:** every 30–50 seconds, a **mana crystal** (+2 mana to whoever touches it) or a **treasure chest** (bonus gold and gems if your troop grabs it) appears near the river.
- **Chaos Battle** (Events tab): each match rolls 2 random modifiers from 9 (Giant Troops, Glass Cannons, Haste, Mana Storm, Fragile Towers, Spell Surge, Lucky Strikes, Twin Deploy, Bargain Day). Arena events come much more often and add meteors (with a warning circle), lightning storms and healing blooms.
- **Wild Card** (rare, 3 mana): summons a random troop at the card's level.
- **Wheel of Fortune** (Shop): one free spin a day, more for 15 gems. The jackpot is a Legendary Chest and 100 gems.
- **Critical Loot:** any chest has a 12% chance to double its gold and give +50% cards.

## Progression

- **Cards and rarities.** Cards are Common, Rare, Epic or Legendary. You start with 8 cards.
- **Upgrading.** Collect copies from chests and the shop, then spend gold to upgrade a card (up to level 10, +8% stats per level). Upgrading also earns King XP.
- **King Level.** Earn XP from battles, quests and upgrades. Each King Level makes your towers stronger, gives gold and gems, and unlocks new cards (levels 2–8).
- **Chests.** There are 12 types: Wooden, Silver, Golden, Lucky (rolls 1–5 stars for better loot), Giant, Magical, Epic, Legendary, Champion, Mega, Free and Crown. Winning earns a chest if one of your 4 slots is free. Chests take real time to unlock (one at a time), or you can open them right away with gems. There's also a free chest every hour, a Crown Chest after every 10 crowns, and Golden, Giant, Magical and Legendary chests in the shop. Higher arenas add new cards to the drops.
- **First win of the day.** Your first win each day pays bonus gold and 5 gems. The Battle tab shows it waiting, or counts down to the next one.
- **Win streaks.** Flames next to your name in battle (🔥, then 🔥🔥 at 5 and 🔥🔥🔥 at 10). The end screen shows the streak's trophy bonus, and streaks of 3, 5, 10, 15 and 20 pay gems.
- **Rematch.** After a ladder or event battle, Rematch starts the next one straight from the end screen.
- **Next-win teaser.** After a loss, the end screen shows what your next win would earn (a chest if a slot is free, and the first-win bonus if it's still waiting).
- **Chest ready alerts.** A dot on the Battle tab, a count in the browser tab title ("(2) 🎁 Crown Siege") and a toast when a chest finishes unlocking.
- **Card level-up ceremony.** Upgrading a card shows the level ticking over, each stat counting up and a "+8% power" stamp.
- **Daily.** 3 daily quests (with a bonus chest for finishing all three), a daily gift with a 7-day streak, and daily shop deals.
- **Trophy Road.** Rewards at trophy milestones.
- **Matchmaking.** The opponent's card and tower levels rise with your trophies.
- **Season Pass.** A monthly track of 30 tiers that fills with points from crowns and wins. It has free rewards, plus a premium track you unlock for 150 gems.
- **Events.** Triple Mana and Sudden Death, which don't change your trophies.
- **Challenges.** A Classic Challenge (free once a day) and a Draft Challenge (pick 1 of 2 cards, 8 times, everything at level 6). Each runs until 12 wins or 3 losses, with rewards at 3, 6, 9 and 12 wins.
- **Card mastery.** 4 reward tasks per card.
- **Tower troops.** Archer, Cannoneer (King Level 4) or Flame Keeper (King Level 6).
- **Decks and history.** 3 deck slots and a battle log of your last 20 matches.
- **Tiebreaker.** If overtime ends tied, every tower crumbles at the same rate and the first to fall loses.

## Features

- Title screen and a home screen with a live computer-vs-computer battle in the background
- Procedural background music (menu, battle and overtime tracks), toggled in Settings
- Six arenas, adding Murkmire Bog (1400 trophies) and Starfall Citadel (1800 trophies)
- Profile with name, avatar (more unlock with King Level) and lifetime stats
- 22 achievements with gem rewards
- Named opponents, and a battle HUD showing both players' names and King Levels
- A guided first battle for new players

- Themed arenas unlocked by trophies: Greenwood Meadow (0), Sunscorch Dunes (250), Frostpeak Pass (600), Ember Crater (1000, with a lava river), Murkmire Bog (1400) and Starfall Citadel (1800)
- Game modes: Classic, Mana Rush (double mana all match) and Random Decks
- Emotes (💬 button); the opponent sometimes replies or gloats
- End-of-match stats: cards played, mana spent, tower damage and troops defeated

- Synthesized sound effects (no audio files), screen shake, particles and death animations
- Game feel: hit-stop on big impacts, slow motion when a king tower falls, camera zoom punches, screen flashes, crowns that fly into the score, squash and stretch on landing, hit flinches, damage trails on health bars, big golden damage numbers, smoking and burning towers, footstep dust, cards that fly from your hand, affordable-card glints, an urgent timer, an overtime glow, confetti, chest light rays and rolling currency counters
- Multi-kill combos: kills within 1.6s of each other chain into TRIPLE KILL, QUAD KILL, RAMPAGE ×N and MASSACRE ×N callouts with a chime that climbs the scale (best combo shows in the end stats)
- Small random pitch drift on repeated sounds (hits, arrows, deaths, landings) so big fights don't sound like one sample on loop
- Phone vibration on deploys, big spells, tower falls and combos (Settings → Vibration; hidden where the browser doesn't support it)
- End screen that stamps in: the title slams down, crowns pop in one by one, reward rows slide in with a tick each, and a headline line calls out a flawless/comeback/clutch win or how close a loss was ("So close! Their king had only 360 HP left")
- 3-2-1 intro countdown, last-10-seconds countdown, and "2× Mana" / overtime banners
- Trophies, win/loss record and win streaks, saved in the browser
- Pause menu (button, `Esc` or `P`; the game also pauses automatically when the tab is hidden) with a surrender option
- Settings for sound on/off and High/Fast graphics (Fast turns off shadows for slower phones)
- Range ring shown while placing ranged troops and buildings

## Dev

`index.html?autoplay&speed=4` runs an AI-vs-AI match at 4× speed.
