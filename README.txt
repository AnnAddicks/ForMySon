MAGNET SMP PLUGIN 1.0.0  (Paper 1.21.11, Java 21)
=================================================

INSTALL
1. Stop the server.
2. Put MagnetSMP-1.0.0.jar in plugins/.
3. Remove the ImpaledPaper and NetheriteGhastHarness jars from plugins/
   (Magnet SMP contains both now; Impaled tridents, the Sincere Loyalty registry,
   netherite harnesses, summoned ghasts and harness cooldowns all carry over).
4. Remove these datapacks from <world>/datapacks/:
   bucket_of_steak, bundle_of_potions, duck_bane, farlands_tp, left_arm_pack,
   lifesteal_spear, nano_suits, russian_roulette, silk_touch_shriekers,
   sun5et_disguise, terminator_shortbow, the_sun_5et, warden_crossbow, zephyrs_grasp
   (Running them alongside the plugin would trigger every ability twice.)
5. Start the server. Check plugins/MagnetSMP/config.yml (owners, nano suits,
   disguise, Far Lands coordinates) and run /magnet reload after edits.

Old datapack items in players' inventories are converted to plugin items
automatically when they log in. EXCEPTION: give greengiant883 a new Lifesteal
Spear (/magnet give greengiant883 lifesteal_spear). The old one used the
datapack's custom enchantment and may vanish once that datapack is gone.

COMMANDS (op)
/magnet give <player> <item> [amount]   /magnet list   - all items
/magnet arm take <player> | /magnet arm return <player>
/magnet disguise <player> <name|off>
/magnet enchant <warp|leech>            - adds it to the trident in your hand
/magnet cooldowns reset [player]
/magnet reload
/impaled give <player> <trident>        /recall
/ghastharness give|reset|reload <player>   (alias /nhg)
/disguise  (sun_5et, or whoever is listed under disguise: in config.yml)

ITEM NAMES FOR /magnet give
bucket_of_steak, bundle_of_potions, ducks_bane, farlands_scroll, lifesteal_spear,
nano_core_sculk, nano_core_shadow, nano_core_blood, nano_core_duck, nano_core_sunset,
russian_roulette, the_sun_5et, terminator, sculkpiercer, zephyrs_grasp,
warp_book, leech_book, netherite_ghast_harness

NEW / CHANGED
- Scroll of the Far Lands: you now appear high above the Far Lands, spinning and
  on fire, barrel down out of the sky, and crash-land with a shockwave (no fall damage).
- Disguise: the SKIN now changes too, along with the nametag, tab list, chat,
  join/leave messages and signed books. Survives relogging.
- Warp and Leech trident enchantments (from Enchancement):
  Warp  - a thrown trident that lands without hitting a mob teleports you to it.
  Leech - hits heal you; a thrown trident sticks in the mob for 3s, hurting it
          and healing you.
  Get them from warp_book / leech_book in an anvil, /magnet enchant, or a 15%
  chance each when enchanting a trident at an enchanting table.
- Netherite Happy Ghast Harness is included (settings under ghast-harness: in
  config.yml). Fix: if your ghast was parked in an unloaded area, the harness
  just said "already out" forever - it now tells you where it is.
- Every cooldown boss bar is now per player (the datapacks shared one bar).

BUG FIXES
- Bucket of Steak: an empty bucket could still start the eating animation.
- Bundle of Potions: no more dummy glass bottle on every click (and the
  server-wide scan for it); the bundle turns back purple when the surge ends;
  items can't be stuffed into it.
- Duck's Bane: you have to actually hit friendlyguest (hitting anyone within 8
  blocks used to count); chained players can't sneak out.
- Duck's Bane / the sun_5et: keep_inventory is no longer switched on for the
  whole server during the joke kill; only that one death keeps items and XP.
- Left Arm: right-click the player with their arm to give it back; the item name
  showed raw JSON on 1.21.11; the off hand is blocked in the inventory and F key
  too; the severed state survives restarts.
- Lifesteal Spear: Crimson Impale hit every hurt mob within 6 blocks (bystanders)
  - now only your target; Blood Nova heals 1.5 hearts per enemy like the lore
  says; no datapack enchantment needed.
- Nano-Suits: armor can't go into chests, frames or armor stands or be dropped;
  any piece you move into your inventory stays off; durability and suit state
  survive restarts; owners are in config.yml.
- Russian Roulette: Supercharged/Curse rockets could explode on the shooter
  at launch; Infinity actually works on the crossbow now.
- Silk Touch Shriekers: updated from 1.21 to 1.21.11, no loot table override.
- Terminator: Infinity/creative arrows could be picked up (arrow dupe); kills
  could be credited to the nearest player; Power now scales by level.
- Sculkpiercer: every bolt hit debuffed EVERY hurt mob on the server - now just
  your target; enchantments no longer rewritten 20x a second; grabbed players
  can't sneak off the tentacle; ~15 full entity scans per tick removed.
- Zephyr's Grasp: Punch was rewritten 20x a second (could get stuck at VII);
  sneak + F is detected properly.
- Sneak + F abilities now trigger on the actual key press instead of "sneaking
  while the item is in your off hand".

NOTE: this build was compiled against a stand-in copy of the Paper API
(repo.papermc.io was blocked in the build environment). Test it on a copy of
the server first. To rebuild against the real API: `gradle build` in the
source folder (build.gradle.kts included).
