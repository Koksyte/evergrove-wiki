---
title: Magic Find
tags: [stats, formula]
---

Magic Find (✯) makes rare loot more likely and gives more mob drops. Your value is shown in `/stats`.

## Where Magic Find works

| Where | What happens | Formula |
|---|---|---|
| **Mob drops** | more items per stackable drop | one extra item per 100 MF, the rest is a chance |
| **Lootboxes** | rare entries get more likely | weight from Rare up × (1 + MF × factor / 100) |
| **Treasure finds** | rarer finds while mining and harvesting | like lootboxes, plus treasure enchants |
| **Set components** | higher chance for Geode Shard, Heartwood and others | chance × (1 + MF / 100) |
| **[[Fishing]]** | rarer fish, sea creatures and better treasure tiers | like lootboxes |

### Mob drops
Works like [[Fortune]]: with 150 MF every stackable drop gets one more item, and a 50% chance for a second one. Gear dropped by mobs doesn't count.

### Loot tables
Lootboxes and treasure finds draw from weighted tables. Magic Find raises the weight of every entry from **Rare** upward, and the rarer the entry, the stronger the boost:

| Rarity | Factor | Weight at 100 MF | Weight at 300 MF |
|---|---|---|---|
| Common, Uncommon | 0 | ×1 | ×1 |
| Rare | 1 | ×2 | ×4 |
| Epic | 1.5 | ×2.5 | ×5.5 |
| Legendary | 2 | ×3 | ×7 |
| Mythic | 2.5 | ×3.5 | ×8.5 |

Because the total of all weights grows as well, the real chance rises a bit slower than the weight. Example from the lootbox treasure table: Legendary is at 0.28% without MF, 0.69% with 100 MF and 1.17% with 300 MF. All numbers: [[Loot Tables]].

### Set components
The drop chance of a set bonus is multiplied directly. A 0.2% Geode Shard chance becomes 0.4% with 100 MF.

## Where Magic Find comes from

| Source | Magic Find |
|---|---|
| Enchant **Luck** (sword, bow, wand) | +2 per level, up to level VII |
| Enchant **Treasure Hunter** (helmet) | +2 per level, up to level VII |
| **Scavenger** armor (Uncommon) | helmet +4, chestplate +7, leggings +6, boots +3 |
| **Scavenger** set, 4 pieces | +0.1 per kill, up to +20, resets when you take it off. Also +10% coins from mobs |
| **Clover Talisman** / **Clover Ring** | +3 / +6, only the higher one counts |
| **Fishing level** | +0.5 per level, up to +25 |
| **Fish book** | +1 per kind of fish you have caught |
| **Lucky Lure** / **Captain's Compass** / **Warden's Eye** | +2 / +5 / +10, all three count. Only found while fishing |
| **Fishing gear** | some rods and armor, and the enchant Luck of the Sea. Counts everywhere while you hold or wear it |
| **Glow Squid** pet | +0.075 per level, +5 at night (times the rarity multiplier) |
| **Phantom** pet | +0.075 per level, from level 40 +5 at night (times the rarity multiplier) |

For **treasure finds** only, enchants on the tool in your hand count as well, +2 per level each: Geologist (pickaxe) and Archaeologist (shovel) for Mining, Woodland Luck (axe) for Woodchopping, Green Thumb (hoe) for Farming.

More about lootboxes, treasure finds and components: [[Loot and Treasure]].
