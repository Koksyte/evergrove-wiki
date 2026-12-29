---
title: Loot Tables
tags: [data]
---

> [!info] Generated automatically
> This page is generated from the server configs. The values are the defaults; single values may be adjusted on the live server.

Every loot table is a list of weighted entries. The chance of one entry is its weight divided by the sum of all weights in the table. [[Magic Find]] raises the weight of every entry from **Rare** upward, so the common entries lose share. MF = Magic Find. All chances are per draw. How it all fits together: [[Loot and Treasure]].

## Magic Find formula

**Weight with MF = weight × (1 + MF × 1 × rarity factor / 100)** for entries from Rare upward. Common and Uncommon keep their weight.

| Rarity | Factor | Weight at 100 MF |
|---|---|---|
| Rare | ×1 | ×2 |
| Epic | ×1.5 | ×2.5 |
| Legendary | ×2 | ×3 |
| Mythic | ×2.5 | ×3.5 |

The weight grows in a straight line. The real chance grows a bit slower, because the total weight of the table grows too.

## Lootboxes

Every open draws from **building_blocks** (building rolls) and **treasure** (treasure rolls). Treasure rolls use the box's Magic Find plus 100% of your own. The table below shows the chances per treasure roll with only the box's MF, and the chance that one open gives at least one Legendary or Mythic item.

| Box | Keys | Building rolls | Treasure rolls | Box MF | Rare | Epic | Legendary | Mythic | ≥1 Legendary+ per open |
|---|---|---|---|---|---|---|---|---|---|
| Common Lootbox | 1 | 2 | 1 | 0 | 19.6% | 1.95% | 0.29% | 0.023% | 0.31% |
| Uncommon Lootbox | 2 | 3 | 1 | 50 | 26.4% | 3.06% | 0.51% | 0.046% | 0.56% |
| Rare Lootbox | 3 | 4 | 2 | 100 | 31.9% | 3.95% | 0.7% | 0.065% | 1.52% |
| Epic Lootbox | 4 | 5 | 2 | 200 | 40.2% | 5.33% | 0.98% | 0.093% | 2.14% |
| Legendary Lootbox | 5 | 6 | 3 | 300 | 46.3% | 6.32% | 1.19% | 0.11% | 3.85% |

Drops from Legendary upward are announced in chat.

## Treasure finds

Every block and every ripe crop that gives Mining, Woodchopping or Farming XP has a **0.01% (1 in 10,000)** chance to find something from the table of that skill. Magic Find here = your Magic Find plus treasure enchants on the tool in your hand (see [[Enchant List]]). Finds from Epic upward are announced.

| Skill | Table |
|---|---|
| Mining | `mining_treasure` |
| Woodchopping | `foraging_treasure` |
| Farming | `farming_treasure` |

## Set component drops

Some [[Sets]] give a chance for a special component. Magic Find multiplies it: **chance × (1 + MF × 1 / 100)**.

| Set | Pieces | Component | From | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Deepdelver | 2 | Geode Shard | Ore, Ancient Debris | 0.2% | 0.4% | 0.8% |
| Deepdelver | 3 | Geode Shard | Ore, Ancient Debris | 0.4% | 0.8% | 1.6% |
| Deepdelver | 4 | Geode Shard | Ore, Ancient Debris | 0.8% | 1.6% | 3.2% |
| Grovewarden | 2 | Heartwood | Log, Stem | 0.05% (1 in 2,000) | 0.1% | 0.2% |
| Grovewarden | 3 | Heartwood | Log, Stem | 0.1% | 0.2% | 0.4% |
| Grovewarden | 4 | Heartwood | Log, Stem | 0.2% | 0.4% | 0.8% |
| Cultivator | 2 | Verdant Seed | crops | 0.02% (1 in 5,000) | 0.04% (1 in 2,500) | 0.08% (1 in 1,250) |
| Cultivator | 3 | Verdant Seed | crops | 0.04% (1 in 2,500) | 0.08% (1 in 1,250) | 0.16% |
| Cultivator | 4 | Verdant Seed | crops | 0.08% (1 in 1,250) | 0.16% | 0.32% |
| Tidehunter | 2 | Abyssal Pearl |  | 0.2% | 0.4% | 0.8% |
| Tidehunter | 3 | Abyssal Pearl |  | 0.35% | 0.7% | 1.4% |
| Tidehunter | 4 | Abyssal Pearl |  | 0.6% | 1.2% | 2.4% |
| Leviathan | 4 | Abyssal Pearl |  | 0.6% | 1.2% | 2.4% |
| Bastion | 2 | Paragon Crest | Wither, Ender Dragon | 25% | 50% | 100% |
| Bastion | 3 | Paragon Crest | Wither, Ender Dragon | 50% | 100% | 100% |
| Bastion | 4 | Paragon Crest | Wither, Ender Dragon | 100% | 100% | 100% |

## Building blocks (lootboxes) (`building_blocks`)

50 entries, all Common, so Magic Find has no effect here. Every entry has the same chance: **2%**.

Quartz Block (16-64), Smooth Quartz (16-64), Quartz Bricks (16-64), Quartz Pillar (16-64), Chiseled Quartz Block (16-64), Prismarine (16-64), Prismarine Bricks (16-64), Dark Prismarine (16-64), Sea Lantern (4-16), Chiseled Stone Bricks (16-64), Mossy Stone Bricks (16-64), Chiseled Deepslate (16-64), Polished Blackstone Bricks (16-64), Gilded Blackstone (4-16), Mud Bricks (16-64), Tuff Bricks (16-64), Chiseled Tuff (16-64), Polished Tuff (16-64), Calcite (16-64), Amethyst Block (4-16), Purpur Block (16-64), Purpur Pillar (16-64), End Stone Bricks (16-64), Cut Copper (16-64), Exposed Cut Copper (16-64), Weathered Cut Copper (16-64), Oxidized Cut Copper (16-64), Chiseled Copper (16-64), Copper Grate (16-64), Smooth Sandstone (16-64), Cut Red Sandstone (16-64), Chiseled Red Sandstone (16-64), Resin Bricks (16-64), Chiseled Resin Bricks (16-64), Pale Moss Block (16-64), Moss Block (16-64), White Glazed Terracotta (16-64), Light Blue Glazed Terracotta (16-64), Cyan Glazed Terracotta (16-64), Orange Glazed Terracotta (16-64), Magenta Glazed Terracotta (16-64), Lime Glazed Terracotta (16-64), Shroomlight (4-16), Ochre Froglight (4-16), Verdant Froglight (4-16), Pearlescent Froglight (4-16), Crying Obsidian (4-16), Bamboo Mosaic (16-64), Cherry Planks (16-64), Pale Oak Planks (16-64)

## Treasure (lootboxes) (`treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.1% | 70% | 63.4% | 53.4% | 46.1% | 36.2% |
| Rare | 19.6% | 26.4% | 31.9% | 40.2% | 46.3% | 54.6% |
| Epic | 1.95% | 3.06% | 3.95% | 5.33% | 6.32% | 7.67% |
| Legendary | 0.29% | 0.51% | 0.7% | 0.98% | 1.19% | 1.46% |
| Mythic | 0.023% | 0.046% | 0.065% | 0.093% | 0.11% | 0.14% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-16 | Uncommon | 30 | 4.46% | 3.62% | 2.63% |
| Ender Pearl | 4-8 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Birch Log | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Bone | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Carrot | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Cherry Log | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Coal | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Copper Ingot | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Ender Pearl | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Glass | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Gold Ingot | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Iron Ingot | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Lapis Lazuli | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Leather | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Oak Log | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Potato | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Quartz | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Redstone | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Spruce Log | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined String | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Sugar Cane | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Refined Wheat | 1-2 | Uncommon | 20 | 2.98% | 2.42% | 1.75% |
| Glow Ink Sac | 4-8 | Uncommon | 15 | 2.23% | 1.81% | 1.32% |
| Name Tag | 1 | Uncommon | 15 | 2.23% | 1.81% | 1.32% |
| Slime Ball | 8-16 | Uncommon | 15 | 2.23% | 1.81% | 1.32% |
| Honey Bottle | 2-4 | Uncommon | 10 | 1.49% | 1.21% | 0.88% |
| Lead | 1-2 | Uncommon | 10 | 1.49% | 1.21% | 0.88% |
| Saddle | 1 | Uncommon | 10 | 1.49% | 1.21% | 0.88% |
| Compressed Carrot | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Coal | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Cobblestone | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Nether Wart | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Oak Log | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Spruce Log | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Sugar Cane | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Compressed Wheat | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Enchanted Bottle | 16-32 | Rare | 8 | 1.19% | 1.93% | 2.81% |
| Echo Shard | 1 | Rare | 6 | 0.89% | 1.45% | 2.11% |
| Bastion Armor Plate | 1 | Rare | 4 | 0.6% | 0.97% | 1.4% |
| Coast Armor Trim Smithing Template | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Critical IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Dune Armor Trim Smithing Template | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Growth IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Harvesting IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Keen Edge IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Luck IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Lumberjack IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Power Strike IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Prospector IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Protection IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Sentry Armor Trim Smithing Template | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Treasure Hunter IV (book) | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Wild Armor Trim Smithing Template | 1 | Rare | 3 | 0.45% | 0.72% | 1.05% |
| Music Disc Creator | 1 | Rare | 2 | 0.3% | 0.48% | 0.7% |
| Music Disc Otherside | 1 | Rare | 2 | 0.3% | 0.48% | 0.7% |
| Music Disc Pigstep | 1 | Rare | 2 | 0.3% | 0.48% | 0.7% |
| Music Disc Relic | 1 | Rare | 2 | 0.3% | 0.48% | 0.7% |
| Heartwood | 1 | Epic | 1 | 0.15% | 0.3% | 0.48% |
| Paragon Crest | 1 | Epic | 1 | 0.15% | 0.3% | 0.48% |
| Totem Of Undying | 1 | Epic | 1 | 0.15% | 0.3% | 0.48% |
| Verdant Seed | 1 | Epic | 1 | 0.15% | 0.3% | 0.48% |
| Sniffer Egg | 1 | Epic | 0.8 | 0.12% | 0.24% | 0.39% |
| Critical V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Cultivating I (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Eye Armor Trim Smithing Template | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Growth V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Harvesting V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Keen Edge V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Luck V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Lumberjack V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Power Strike V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Prospector V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Protection V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Treasure Hunter V (book) | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Ward Armor Trim Smithing Template | 1 | Epic | 0.6 | 0.089% (1 in 1,120) | 0.18% | 0.29% |
| Silence Armor Trim Smithing Template | 1 | Epic | 0.5 | 0.074% (1 in 1,344) | 0.15% | 0.24% |
| Enchanted Golden Apple | 1 | Legendary | 0.3 | 0.045% (1 in 2,241) | 0.11% | 0.18% |
| Geode Shard | 1 | Legendary | 0.3 | 0.045% (1 in 2,241) | 0.11% | 0.18% |
| Grand Enchanted Bottle | 1 | Legendary | 0.3 | 0.045% (1 in 2,241) | 0.11% | 0.18% |
| Nether Star | 1 | Legendary | 0.2 | 0.03% (1 in 3,361) | 0.072% (1 in 1,380) | 0.12% |
| Critical VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Growth VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Harvesting VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Keen Edge VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Luck VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Lumberjack VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Power Strike VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Prospector VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Protection VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Treasure Hunter VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,444) | 0.018% (1 in 5,521) | 0.031% (1 in 3,257) |
| Bloodlust I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Bountiful I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Executioner I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Forest Spirit I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Guardian I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Last Stand I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Safekeeping I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Twin Hook I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Vein Breaker I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Volley I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,406) | 0.011% (1 in 9,201) | 0.018% (1 in 5,428) |
| Mythic Enchanted Bottle | 1 | Mythic | 0.05 | 0.0074% (1 in 13,444) | 0.021% (1 in 4,732) | 0.037% (1 in 2,682) |
| Resonant Geode | 1 | Mythic | 0.05 | 0.0074% (1 in 13,444) | 0.021% (1 in 4,732) | 0.037% (1 in 2,682) |
| Growth VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,437) | 0.0021% (1 in 47,319) | 0.0037% (1 in 26,820) |
| Harvesting VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,437) | 0.0021% (1 in 47,319) | 0.0037% (1 in 26,820) |
| Keen Edge VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,437) | 0.0021% (1 in 47,319) | 0.0037% (1 in 26,820) |
| Prospector VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,437) | 0.0021% (1 in 47,319) | 0.0037% (1 in 26,820) |
| Bloodlust II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Bountiful II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Executioner II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Forest Spirit II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Guardian II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Last Stand II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Safekeeping II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Twin Hook II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Vein Breaker II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Volley II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |
| Wisdom II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,061) | 0.0013% (1 in 78,864) | 0.0022% (1 in 44,700) |

## Sea materials (fishing) (`fishing_materials`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 67.2% | 66.7% | 66.2% | 65.2% | 64.2% | 62.3% |
| Uncommon | 31.2% | 31% | 30.8% | 30.3% | 29.9% | 29% |
| Rare | 1.56% | 2.33% | 3.08% | 4.55% | 5.97% | 8.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Kelp | 4-12 | Common | 16 | 12.5% | 12.3% | 11.9% |
| Clay Ball | 8-24 | Common | 14 | 10.9% | 10.8% | 10.4% |
| Ink Sac | 2-6 | Common | 14 | 10.9% | 10.8% | 10.4% |
| Prismarine Shard | 4-12 | Common | 14 | 10.9% | 10.8% | 10.4% |
| Lily Pad | 1-4 | Common | 10 | 7.81% | 7.69% | 7.46% |
| String | 4-8 | Common | 10 | 7.81% | 7.69% | 7.46% |
| Raw Copper | 4-12 | Common | 8 | 6.25% | 6.15% | 5.97% |
| Prismarine | 4-12 | Uncommon | 8 | 6.25% | 6.15% | 5.97% |
| Prismarine Crystals | 2-6 | Uncommon | 8 | 6.25% | 6.15% | 5.97% |
| Glow Ink Sac | 1-4 | Uncommon | 6 | 4.69% | 4.62% | 4.48% |
| Dark Prismarine | 2-8 | Uncommon | 5 | 3.91% | 3.85% | 3.73% |
| Sea Lantern | 1-3 | Uncommon | 3 | 2.34% | 2.31% | 2.24% |
| Brain Coral Block | 1-4 | Uncommon | 2 | 1.56% | 1.54% | 1.49% |
| Bubble Coral Block | 1-4 | Uncommon | 2 | 1.56% | 1.54% | 1.49% |
| Fire Coral Block | 1-4 | Uncommon | 2 | 1.56% | 1.54% | 1.49% |
| Horn Coral Block | 1-4 | Uncommon | 2 | 1.56% | 1.54% | 1.49% |
| Tube Coral Block | 1-4 | Uncommon | 2 | 1.56% | 1.54% | 1.49% |
| Nautilus Shell | 1 | Rare | 2 | 1.56% | 3.08% | 5.97% |

## Sea materials with the Driftwood Rod (`fishing_materials_starter`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 73.4% | 73% | 72.5% | 71.6% | 70.7% | 69% |
| Uncommon | 25.3% | 25.2% | 25% | 24.7% | 24.4% | 23.8% |
| Rare | 1.27% | 1.89% | 2.5% | 3.7% | 4.88% | 7.14% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| String | 4-8 | Common | 40 | 25.3% | 25% | 24.4% |
| Kelp | 4-12 | Common | 16 | 10.1% | 10% | 9.76% |
| Clay Ball | 8-24 | Common | 14 | 8.86% | 8.75% | 8.54% |
| Ink Sac | 2-6 | Common | 14 | 8.86% | 8.75% | 8.54% |
| Prismarine Shard | 4-12 | Common | 14 | 8.86% | 8.75% | 8.54% |
| Lily Pad | 1-4 | Common | 10 | 6.33% | 6.25% | 6.1% |
| Raw Copper | 4-12 | Common | 8 | 5.06% | 5% | 4.88% |
| Prismarine | 4-12 | Uncommon | 8 | 5.06% | 5% | 4.88% |
| Prismarine Crystals | 2-6 | Uncommon | 8 | 5.06% | 5% | 4.88% |
| Glow Ink Sac | 1-4 | Uncommon | 6 | 3.8% | 3.75% | 3.66% |
| Dark Prismarine | 2-8 | Uncommon | 5 | 3.16% | 3.12% | 3.05% |
| Sea Lantern | 1-3 | Uncommon | 3 | 1.9% | 1.88% | 1.83% |
| Brain Coral Block | 1-4 | Uncommon | 2 | 1.27% | 1.25% | 1.22% |
| Bubble Coral Block | 1-4 | Uncommon | 2 | 1.27% | 1.25% | 1.22% |
| Fire Coral Block | 1-4 | Uncommon | 2 | 1.27% | 1.25% | 1.22% |
| Horn Coral Block | 1-4 | Uncommon | 2 | 1.27% | 1.25% | 1.22% |
| Tube Coral Block | 1-4 | Uncommon | 2 | 1.27% | 1.25% | 1.22% |
| Nautilus Shell | 1 | Rare | 2 | 1.27% | 2.5% | 4.88% |

## Dungeon chests (`dungeon_chest`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 68.2% | 68.2% | 68.2% | 68.2% | 68.2% | 68.2% |
| Uncommon | 31.8% | 31.8% | 31.8% | 31.8% | 31.8% | 31.8% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Iron Ingot | 8-24 | Common | 14 | 10.6% | 10.6% | 10.6% |
| Coal | 16-48 | Common | 10 | 7.58% | 7.58% | 7.58% |
| Copper Ingot | 12-32 | Common | 10 | 7.58% | 7.58% | 7.58% |
| Bone | 8-24 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Leather | 6-16 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Mossy Cobblestone | 16-64 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Mossy Stone Bricks | 16-64 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Rotten Flesh | 8-24 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Spider Eye | 6-16 | Common | 8 | 6.06% | 6.06% | 6.06% |
| String | 8-24 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Gold Ingot | 6-16 | Uncommon | 10 | 7.58% | 7.58% | 7.58% |
| Enchanted Bottle | 2-6 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Redstone | 16-48 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Diamond | 1-4 | Uncommon | 4 | 3.03% | 3.03% | 3.03% |
| Ender Pearl | 2-6 | Uncommon | 4 | 3.03% | 3.03% | 3.03% |

## Dungeon enemies (`dungeon_mob`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 86.9% | 81% | 75.9% | 67.4% | 60.7% | 50.5% |
| Rare | 11.1% | 15.5% | 19.4% | 25.8% | 31% | 38.7% |
| Epic | 1.66% | 2.72% | 3.63% | 5.17% | 6.39% | 8.22% |
| Legendary | 0.37% | 0.69% | 0.97% | 1.43% | 1.81% | 2.36% |
| Mythic | 0.028% | 0.058% | 0.085% | 0.13% | 0.16% | 0.22% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 4-12 | Uncommon | 30 | 27.7% | 24.2% | 19.4% |
| Chiseled Stone Bricks | 16-64 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Diamond | 2-6 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Chiseled Tuff Bricks | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Flowering Azalea | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Pale Moss Block | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Torchflower Seeds | 2-6 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Growth IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Keen Edge IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Power IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Protection IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Critical V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Growth V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Protection V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Grand Enchanted Bottle | 1 | Legendary | 0.4 | 0.37% | 0.97% | 1.81% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.03 | 0.028% (1 in 3,608) | 0.085% (1 in 1,179) | 0.16% |

## Dungeon bosses (`dungeon_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 70.5% | 56.7% | 47.5% | 35.8% | 28.7% | 20.6% |
| Epic | 21.4% | 30.1% | 36% | 43.4% | 47.8% | 53% |
| Legendary | 7.9% | 12.7% | 16% | 20.1% | 22.5% | 25.4% |
| Mythic | 0.27% | 0.48% | 0.63% | 0.81% | 0.92% | 1.05% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 32% | 21.6% | 13% |
| Diamond | 6-14 | Uncommon | 16 | 17.1% | 11.5% | 6.96% |
| Flowering Azalea Leaves | 32-64 | Uncommon | 10 | 10.7% | 7.19% | 4.35% |
| Verdant Froglight | 8-24 | Uncommon | 10 | 10.7% | 7.19% | 4.35% |
| Growth V (book) | 1 | Epic | 5 | 5.34% | 8.99% | 12% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.34% | 8.99% | 12% |
| Power V (book) | 1 | Epic | 5 | 5.34% | 8.99% | 12% |
| Protection V (book) | 1 | Epic | 5 | 5.34% | 8.99% | 12% |
| Grand Enchanted Bottle | 1 | Legendary | 5 | 5.34% | 10.8% | 15.2% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.85% | 1.73% | 2.44% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.85% | 1.73% | 2.44% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.85% | 1.73% | 2.44% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.25 | 0.27% | 0.63% | 0.92% |

## Dungeon enemies, stage II (`dungeon_mob_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 80.5% | 71.8% | 64.8% | 54.3% | 46.7% | 36.4% |
| Rare | 11.2% | 15% | 18.1% | 22.7% | 26% | 30.5% |
| Epic | 7.02% | 11% | 14.1% | 18.9% | 22.4% | 27% |
| Legendary | 1.12% | 2% | 2.71% | 3.79% | 4.56% | 5.59% |
| Mythic | 0.075% | 0.15% | 0.21% | 0.3% | 0.37% | 0.46% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-20 | Uncommon | 30 | 28.1% | 22.6% | 16.3% |
| Diamond | 4-10 | Uncommon | 12 | 11.2% | 9.05% | 6.51% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Torchflower Seeds | 4-10 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Flowering Azalea | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Pale Moss Block | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Growth IV (book) | 1 | Rare | 3 | 2.81% | 4.52% | 6.51% |
| Keen Edge IV (book) | 1 | Rare | 3 | 2.81% | 4.52% | 6.51% |
| Power IV (book) | 1 | Rare | 3 | 2.81% | 4.52% | 6.51% |
| Protection IV (book) | 1 | Rare | 3 | 2.81% | 4.52% | 6.51% |
| Critical V (book) | 1 | Epic | 1.5 | 1.4% | 2.83% | 4.48% |
| Growth V (book) | 1 | Epic | 1.5 | 1.4% | 2.83% | 4.48% |
| Keen Edge V (book) | 1 | Epic | 1.5 | 1.4% | 2.83% | 4.48% |
| Power V (book) | 1 | Epic | 1.5 | 1.4% | 2.83% | 4.48% |
| Protection V (book) | 1 | Epic | 1.5 | 1.4% | 2.83% | 4.48% |
| Grand Enchanted Bottle | 1 | Legendary | 1.2 | 1.12% | 2.71% | 4.56% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.08 | 0.075% (1 in 1,335) | 0.21% | 0.37% |

## Dungeon enemies, stage III (`dungeon_mob_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 83% | 72.8% | 64.8% | 53.1% | 45% | 34.5% |
| Epic | 11.9% | 18.2% | 23.1% | 30.3% | 35.4% | 41.9% |
| Legendary | 4.94% | 8.66% | 11.6% | 15.8% | 18.7% | 22.6% |
| Mythic | 0.2% | 0.39% | 0.54% | 0.76% | 0.91% | 1.11% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-32 | Uncommon | 28 | 27.7% | 21.6% | 15% |
| Diamond | 6-14 | Uncommon | 12 | 11.9% | 9.25% | 6.43% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Flowering Azalea | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Pale Moss Block | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.78% | 8.84% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.78% | 8.84% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.78% | 8.84% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.78% | 8.84% |
| Grand Enchanted Bottle | 1 | Legendary | 2.5 | 2.47% | 5.78% | 9.37% |
| Critical VI (book) | 1 | Legendary | 0.5 | 0.49% | 1.16% | 1.87% |
| Growth VI (book) | 1 | Legendary | 0.5 | 0.49% | 1.16% | 1.87% |
| Keen Edge VI (book) | 1 | Legendary | 0.5 | 0.49% | 1.16% | 1.87% |
| Power VI (book) | 1 | Legendary | 0.5 | 0.49% | 1.16% | 1.87% |
| Protection VI (book) | 1 | Legendary | 0.5 | 0.49% | 1.16% | 1.87% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.2 | 0.2% | 0.54% | 0.91% |

## Dungeon bosses, stage II (`dungeon_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 54.9% | 39.6% | 30.9% | 21.5% | 16.5% | 11.3% |
| Epic | 26.3% | 33.2% | 37.1% | 41.4% | 43.6% | 46% |
| Legendary | 18.1% | 26.1% | 30.6% | 35.5% | 38.2% | 40.9% |
| Mythic | 0.66% | 1.07% | 1.3% | 1.55% | 1.69% | 1.83% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 28.5% | 16.1% | 8.59% |
| Diamond | 10-20 | Uncommon | 14 | 15.4% | 8.66% | 4.63% |
| Verdant Froglight | 16-32 | Uncommon | 10 | 11% | 6.19% | 3.3% |
| Growth V (book) | 1 | Epic | 6 | 6.59% | 9.28% | 10.9% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.59% | 9.28% | 10.9% |
| Power V (book) | 1 | Epic | 6 | 6.59% | 9.28% | 10.9% |
| Protection V (book) | 1 | Epic | 6 | 6.59% | 9.28% | 10.9% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.88% | 16.7% | 20.8% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.65% | 2.78% | 3.47% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.65% | 2.78% | 3.47% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.65% | 2.78% | 3.47% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.65% | 2.78% | 3.47% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.65% | 2.78% | 3.47% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.66% | 1.3% | 1.69% |

## Dungeon bosses, stage III (`dungeon_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 30.2% | 18.4% | 13.2% | 8.45% | 6.21% | 4.06% |
| Epic | 25.1% | 26.8% | 27.5% | 28.2% | 28.5% | 28.8% |
| Legendary | 42.1% | 51.3% | 55.3% | 59% | 60.7% | 62.4% |
| Mythic | 2.64% | 3.61% | 4.04% | 4.44% | 4.62% | 4.8% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 17.6% | 7.7% | 3.62% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 12.6% | 5.5% | 2.59% |
| Growth V (book) | 1 | Epic | 5 | 6.28% | 6.87% | 7.12% |
| Keen Edge V (book) | 1 | Epic | 5 | 6.28% | 6.87% | 7.12% |
| Power V (book) | 1 | Epic | 5 | 6.28% | 6.87% | 7.12% |
| Protection V (book) | 1 | Epic | 5 | 6.28% | 6.87% | 7.12% |
| Grand Enchanted Bottle | 1-2 | Legendary | 16 | 20.1% | 26.4% | 29% |
| Critical VI (book) | 1 | Legendary | 3.5 | 4.4% | 5.77% | 6.34% |
| Growth VI (book) | 1 | Legendary | 3.5 | 4.4% | 5.77% | 6.34% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 4.4% | 5.77% | 6.34% |
| Power VI (book) | 1 | Legendary | 3.5 | 4.4% | 5.77% | 6.34% |
| Protection VI (book) | 1 | Legendary | 3.5 | 4.4% | 5.77% | 6.34% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.5 | 1.88% | 2.89% | 3.3% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.19% | 0.29% | 0.33% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.19% | 0.29% | 0.33% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.19% | 0.29% | 0.33% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.19% | 0.29% | 0.33% |

## Dredge (Salvage Rod) (`fishing_blocks`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 32% | 32% | 32% | 32% | 32% | 32% |
| Uncommon | 68% | 68% | 68% | 68% | 68% | 68% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Clay | 8-16 | Common | 12 | 12% | 12% | 12% |
| Cut Copper | 8-16 | Common | 10 | 10% | 10% | 10% |
| Oxidized Cut Copper | 8-16 | Common | 10 | 10% | 10% | 10% |
| Prismarine | 8-16 | Uncommon | 14 | 14% | 14% | 14% |
| Prismarine Bricks | 8-16 | Uncommon | 14 | 14% | 14% | 14% |
| Dark Prismarine | 8-16 | Uncommon | 12 | 12% | 12% | 12% |
| Sea Lantern | 4-8 | Uncommon | 8 | 8% | 8% | 8% |
| Brain Coral Block | 4-10 | Uncommon | 4 | 4% | 4% | 4% |
| Bubble Coral Block | 4-10 | Uncommon | 4 | 4% | 4% | 4% |
| Fire Coral Block | 4-10 | Uncommon | 4 | 4% | 4% | 4% |
| Horn Coral Block | 4-10 | Uncommon | 4 | 4% | 4% | 4% |
| Tube Coral Block | 4-10 | Uncommon | 4 | 4% | 4% | 4% |

## Fishing treasure: Good Catch (`fishing_treasure_good`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 94.2% | 91.5% | 89% | 84.4% | 80.2% | 73% |
| Rare | 5.8% | 8.45% | 11% | 15.6% | 19.8% | 27% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-24 | Uncommon | 20 | 14.5% | 13.7% | 12.3% |
| Nautilus Shell | 1-3 | Uncommon | 12 | 8.7% | 8.22% | 7.41% |
| Refined Cod | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Copper Ingot | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Gold Ingot | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Ink Sac | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Iron Ingot | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Kelp | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Lapis Lazuli | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Prismarine Shard | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Refined Salmon | 2-4 | Uncommon | 10 | 7.25% | 6.85% | 6.17% |
| Name Tag | 1 | Uncommon | 8 | 5.8% | 5.48% | 4.94% |
| Golden Bait | 4-8 | Rare | 8 | 5.8% | 11% | 19.8% |

## Fishing treasure: Great Catch (`fishing_treasure_great`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 5.77% | 3.85% | 2.89% | 1.93% | 1.45% | 0.97% |
| Rare | 84.6% | 84.8% | 84.8% | 84.9% | 84.9% | 85% |
| Epic | 8.65% | 10.1% | 10.8% | 11.6% | 11.9% | 12.3% |
| Legendary | 0.96% | 1.28% | 1.45% | 1.61% | 1.69% | 1.77% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Lucky Lure | 1 | Uncommon | 6 | 5.77% | 2.89% | 1.45% |
| Compressed Cod | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Compressed Copper Ingot | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Compressed Gold Ingot | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Compressed Ink Sac | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Compressed Prismarine Shard | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Compressed Salmon | 1 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Enchanted Bottle | 16-32 | Rare | 8 | 7.69% | 7.71% | 7.72% |
| Angler IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Bait Saver IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Fishing Wisdom IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Heart Of The Sea | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Luck IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Luck of the Sea IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Lure IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Treasure Hunter IV (book) | 1 | Rare | 4 | 3.85% | 3.86% | 3.86% |
| Abyss Bait | 4-8 | Epic | 3 | 2.88% | 3.61% | 3.98% |
| Angler V (book) | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Bait Saver V (book) | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Fishing Wisdom V (book) | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Luck of the Sea V (book) | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Lure V (book) | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Trident | 1 | Epic | 1 | 0.96% | 1.2% | 1.33% |
| Grand Enchanted Bottle | 1 | Legendary | 1 | 0.96% | 1.45% | 1.69% |

## Fishing treasure: Outstanding Catch (`fishing_treasure_outstanding`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Epic | 82.1% | 79.9% | 79% | 78.3% | 78% | 77.7% |
| Legendary | 16.7% | 18.5% | 19.3% | 19.9% | 20.2% | 20.4% |
| Mythic | 1.28% | 1.6% | 1.73% | 1.83% | 1.88% | 1.93% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Abyssal Pearl | 1 | Epic | 20 | 51.3% | 49.4% | 48.7% |
| Luck of the Sea VI (book) | 1 | Epic | 6 | 15.4% | 14.8% | 14.6% |
| Lure VI (book) | 1 | Epic | 6 | 15.4% | 14.8% | 14.6% |
| Grand Enchanted Bottle | 1 | Legendary | 3 | 7.69% | 8.89% | 9.3% |
| Twin Hook I (book) ⭐ | 1 | Legendary | 1.5 | 3.85% | 4.44% | 4.65% |
| Luck of the Sea VII (book) | 1 | Legendary | 1 | 2.56% | 2.96% | 3.1% |
| Lure VII (book) | 1 | Legendary | 1 | 2.56% | 2.96% | 3.1% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.5 | 1.28% | 1.73% | 1.88% |

## Mining treasure finds (`mining_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 79.7% | 71.9% | 65.5% | 55.6% | 48.3% | 38.3% |
| Rare | 17.9% | 24.3% | 29.5% | 37.5% | 43.5% | 51.6% |
| Epic | 1.99% | 3.15% | 4.09% | 5.56% | 6.64% | 8.13% |
| Legendary | 0.36% | 0.65% | 0.88% | 1.25% | 1.52% | 1.89% |
| Mythic | 0.011% | 0.023% | 0.033% | 0.048% | 0.059% | 0.074% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-16 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Coal | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Copper Ingot | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Gold Ingot | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Iron Ingot | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Lapis Lazuli | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Quartz | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Refined Redstone | 2-4 | Uncommon | 20 | 9.96% | 8.19% | 6.04% |
| Compressed Coal | 1 | Rare | 8 | 3.99% | 6.55% | 9.66% |
| Compressed Cobblestone | 1 | Rare | 8 | 3.99% | 6.55% | 9.66% |
| Efficiency IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.83% |
| Excavator IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.83% |
| Geologist IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.83% |
| Prospector IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.83% |
| Swift Pick IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.83% |
| Efficiency V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Excavator V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Geologist V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Prospector V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Swift Pick V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Geode Shard | 1 | Legendary | 0.2 | 0.1% (1 in 1,004) | 0.25% | 0.42% |
| Efficiency VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Excavator VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Geologist VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Grand Enchanted Bottle | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Prospector VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Swift Pick VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,509) | 0.098% (1 in 1,018) | 0.17% |
| Vein Breaker I (book) ⭐ | 1 | Legendary | 0.02 | 0.01% (1 in 10,037) | 0.025% (1 in 4,071) | 0.042% (1 in 2,366) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.01% (1 in 10,037) | 0.025% (1 in 4,071) | 0.042% (1 in 2,366) |
| Mythic Enchanted Bottle | 1 | Mythic | 0.006 | 0.003% (1 in 33,457) | 0.0086% (1 in 11,630) | 0.015% (1 in 6,495) |
| Prospector VII (book) | 1 | Mythic | 0.006 | 0.003% (1 in 33,457) | 0.0086% (1 in 11,630) | 0.015% (1 in 6,495) |
| Swift Pick VII (book) | 1 | Mythic | 0.006 | 0.003% (1 in 33,457) | 0.0086% (1 in 11,630) | 0.015% (1 in 6,495) |
| Resonant Geode | 1 | Mythic | 0.005 | 0.0025% (1 in 40,149) | 0.0072% (1 in 13,957) | 0.013% (1 in 7,794) |

## Woodchopping treasure finds (`foraging_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 73.3% | 64.1% | 57% | 46.7% | 39.5% | 30.2% |
| Rare | 23.5% | 30.8% | 36.5% | 44.8% | 50.5% | 58% |
| Epic | 2.93% | 4.49% | 5.7% | 7.47% | 8.69% | 10.3% |
| Legendary | 0.32% | 0.56% | 0.75% | 1.03% | 1.22% | 1.46% |
| Mythic | 0.013% | 0.026% | 0.036% | 0.05% | 0.06% | 0.073% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-16 | Uncommon | 20 | 14.7% | 11.4% | 7.9% |
| Refined Birch Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.9% |
| Refined Cherry Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.9% |
| Refined Oak Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.9% |
| Refined Spruce Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.9% |
| Compressed Oak Log | 1 | Rare | 8 | 5.86% | 9.12% | 12.6% |
| Compressed Spruce Log | 1 | Rare | 8 | 5.86% | 9.12% | 12.6% |
| Efficiency IV (book) | 1 | Rare | 4 | 2.93% | 4.56% | 6.32% |
| Lumberjack IV (book) | 1 | Rare | 4 | 2.93% | 4.56% | 6.32% |
| Power Strike IV (book) | 1 | Rare | 4 | 2.93% | 4.56% | 6.32% |
| Woodland Luck IV (book) | 1 | Rare | 4 | 2.93% | 4.56% | 6.32% |
| Efficiency V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Heartwood | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Lumberjack V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Power Strike V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Woodland Luck V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Efficiency VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,706) | 0.14% | 0.22% |
| Grand Enchanted Bottle | 1 | Legendary | 0.08 | 0.059% (1 in 1,706) | 0.14% | 0.22% |
| Lumberjack VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,706) | 0.14% | 0.22% |
| Power Strike VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,706) | 0.14% | 0.22% |
| Woodland Luck VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,706) | 0.14% | 0.22% |
| Forest Spirit I (book) ⭐ | 1 | Legendary | 0.02 | 0.015% (1 in 6,823) | 0.034% (1 in 2,923) | 0.055% (1 in 1,809) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.015% (1 in 6,823) | 0.034% (1 in 2,923) | 0.055% (1 in 1,809) |
| Lumberjack VII (book) | 1 | Mythic | 0.006 | 0.0044% (1 in 22,743) | 0.012% (1 in 8,352) | 0.02% (1 in 4,965) |
| Mythic Enchanted Bottle | 1 | Mythic | 0.006 | 0.0044% (1 in 22,743) | 0.012% (1 in 8,352) | 0.02% (1 in 4,965) |
| Woodland Luck VII (book) | 1 | Mythic | 0.006 | 0.0044% (1 in 22,743) | 0.012% (1 in 8,352) | 0.02% (1 in 4,965) |

## Farming treasure finds (`farming_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.8% | 58% | 50.7% | 40.5% | 33.8% | 25.3% |
| Rare | 29.8% | 38.3% | 44.6% | 53.5% | 59.4% | 66.8% |
| Epic | 2.17% | 3.25% | 4.06% | 5.19% | 5.94% | 6.88% |
| Legendary | 0.24% | 0.42% | 0.55% | 0.73% | 0.85% | 1% |
| Mythic | 0.012% | 0.023% | 0.032% | 0.044% | 0.052% | 0.061% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 8-16 | Uncommon | 20 | 13.6% | 10.1% | 6.75% |
| Refined Carrot | 2-4 | Uncommon | 20 | 13.6% | 10.1% | 6.75% |
| Refined Potato | 2-4 | Uncommon | 20 | 13.6% | 10.1% | 6.75% |
| Refined Sugar Cane | 2-4 | Uncommon | 20 | 13.6% | 10.1% | 6.75% |
| Refined Wheat | 2-4 | Uncommon | 20 | 13.6% | 10.1% | 6.75% |
| Compressed Carrot | 1 | Rare | 8 | 5.42% | 8.12% | 10.8% |
| Compressed Nether Wart | 1 | Rare | 8 | 5.42% | 8.12% | 10.8% |
| Compressed Sugar Cane | 1 | Rare | 8 | 5.42% | 8.12% | 10.8% |
| Compressed Wheat | 1 | Rare | 8 | 5.42% | 8.12% | 10.8% |
| Farming Wisdom IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.4% |
| Green Thumb IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.4% |
| Harvesting IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.4% |
| Farming Wisdom V (book) | 1 | Epic | 0.8 | 0.54% | 1.01% | 1.49% |
| Green Thumb V (book) | 1 | Epic | 0.8 | 0.54% | 1.01% | 1.49% |
| Harvesting V (book) | 1 | Epic | 0.8 | 0.54% | 1.01% | 1.49% |
| Verdant Seed | 1 | Epic | 0.8 | 0.54% | 1.01% | 1.49% |
| Farming Wisdom VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,845) | 0.12% | 0.19% |
| Grand Enchanted Bottle | 1 | Legendary | 0.08 | 0.054% (1 in 1,845) | 0.12% | 0.19% |
| Green Thumb VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,845) | 0.12% | 0.19% |
| Harvesting VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,845) | 0.12% | 0.19% |
| Bountiful I (book) ⭐ | 1 | Legendary | 0.02 | 0.014% (1 in 7,379) | 0.03% (1 in 3,286) | 0.047% (1 in 2,116) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.014% (1 in 7,379) | 0.03% (1 in 3,286) | 0.047% (1 in 2,116) |
| Green Thumb VII (book) | 1 | Mythic | 0.006 | 0.0041% (1 in 24,596) | 0.011% (1 in 9,388) | 0.017% (1 in 5,809) |
| Harvesting VII (book) | 1 | Mythic | 0.006 | 0.0041% (1 in 24,596) | 0.011% (1 in 9,388) | 0.017% (1 in 5,809) |
| Mythic Enchanted Bottle | 1 | Mythic | 0.006 | 0.0041% (1 in 24,596) | 0.011% (1 in 9,388) | 0.017% (1 in 5,809) |
