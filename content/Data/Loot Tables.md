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
| Enchanted Golden Apple | 5 | Legendary | 0.3 | 0.045% (1 in 2,241) | 0.11% | 0.18% |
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
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| Flowering Azalea Leaves | 32-64 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Verdant Froglight | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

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
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| Verdant Froglight | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## Dungeon bosses, stage III (`dungeon_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## Temple chests (`temple_chest`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 66.2% | 66.2% | 66.2% | 66.2% | 66.2% | 66.2% |
| Uncommon | 33.8% | 33.8% | 33.8% | 33.8% | 33.8% | 33.8% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Iron Ingot | 8-24 | Common | 14 | 10.3% | 10.3% | 10.3% |
| Coal | 16-48 | Common | 10 | 7.35% | 7.35% | 7.35% |
| Copper Ingot | 12-32 | Common | 10 | 7.35% | 7.35% | 7.35% |
| Bone | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Leather | 6-16 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Rotten Flesh | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Sandstone | 16-64 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Spider Eye | 6-16 | Common | 8 | 5.88% | 5.88% | 5.88% |
| String | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Terracotta | 16-64 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Gold Ingot | 8-20 | Uncommon | 14 | 10.3% | 10.3% | 10.3% |
| Enchanted Bottle | 2-6 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Redstone | 16-48 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Diamond | 1-4 | Uncommon | 4 | 2.94% | 2.94% | 2.94% |
| Ender Pearl | 2-6 | Uncommon | 4 | 2.94% | 2.94% | 2.94% |

## Temple enemies (`temple_mob`)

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
| Chiseled Sandstone | 16-64 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Diamond | 2-6 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Chiseled Red Sandstone | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Orange Glazed Terracotta | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Smooth Sandstone | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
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

## Temple enemies, stage II (`temple_mob_2`)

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
| Chiseled Sandstone | 32-64 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Torchflower Seeds | 4-10 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Ochre Froglight | 4-12 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Orange Glazed Terracotta | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Smooth Sandstone | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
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

## Temple enemies, stage III (`temple_mob_3`)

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
| Chiseled Sandstone | 32-64 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Ochre Froglight | 4-12 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Orange Glazed Terracotta | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Smooth Sandstone | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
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

## Temple bosses (`temple_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| Cut Red Sandstone | 32-64 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Ochre Froglight | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

## Temple bosses, stage II (`temple_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| Ochre Froglight | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## Temple bosses, stage III (`temple_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| Ochre Froglight | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## Dungeon enemies, stage IV (`dungeon_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Flowering Azalea | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Pale Moss Block | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## Dungeon enemies, stage V (`dungeon_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Flowering Azalea | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Pale Moss Block | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## Dungeon bosses, stage IV (`dungeon_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## Dungeon bosses, stage V (`dungeon_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

## Temple enemies, stage IV (`temple_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Chiseled Sandstone | 32-64 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Ochre Froglight | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Orange Glazed Terracotta | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Smooth Sandstone | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## Temple enemies, stage V (`temple_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Chiseled Sandstone | 32-64 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Ochre Froglight | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Orange Glazed Terracotta | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Smooth Sandstone | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## Temple bosses, stage IV (`temple_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| Ochre Froglight | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## Temple bosses, stage V (`temple_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| Ochre Froglight | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

## Maya chests (`maya_chest`)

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
| Bone | 16-40 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Leather | 6-16 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Mossy Cobblestone | 16-64 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Rotten Flesh | 8-24 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Spider Eye | 6-16 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Stone Bricks | 16-64 | Common | 8 | 6.06% | 6.06% | 6.06% |
| String | 8-24 | Common | 8 | 6.06% | 6.06% | 6.06% |
| Gold Ingot | 6-16 | Uncommon | 10 | 7.58% | 7.58% | 7.58% |
| Enchanted Bottle | 2-6 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Redstone | 16-48 | Uncommon | 8 | 6.06% | 6.06% | 6.06% |
| Diamond | 1-4 | Uncommon | 4 | 3.03% | 3.03% | 3.03% |
| Ender Pearl | 2-6 | Uncommon | 4 | 3.03% | 3.03% | 3.03% |

## Maya enemies (`maya_mob`)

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
| Bone Block | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Chiseled Tuff Bricks | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Moss Block | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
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

## Maya enemies, stage II (`maya_mob_2`)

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
| Bone Block | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Moss Block | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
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

## Maya enemies, stage III (`maya_mob_3`)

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
| Bone Block | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Moss Block | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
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

## Maya enemies, stage IV (`maya_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Bone Block | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Moss Block | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## Maya enemies, stage V (`maya_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Chiseled Stone Bricks | 32-64 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Bone Block | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Moss Block | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Verdant Froglight | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## Maya bosses (`maya_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| Chiseled Tuff | 32-64 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Verdant Froglight | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

## Maya bosses, stage II (`maya_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| Verdant Froglight | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## Maya bosses, stage III (`maya_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## Maya bosses, stage IV (`maya_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## Maya bosses, stage V (`maya_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| Verdant Froglight | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

## Chapel chests (`chapel_chest`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 65.3% | 65.3% | 65.3% | 65.3% | 65.3% | 65.3% |
| Uncommon | 34.7% | 34.7% | 34.7% | 34.7% | 34.7% | 34.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Iron Ingot | 8-24 | Common | 14 | 9.72% | 9.72% | 9.72% |
| Book | 4-12 | Common | 12 | 8.33% | 8.33% | 8.33% |
| Coal | 16-48 | Common | 10 | 6.94% | 6.94% | 6.94% |
| Copper Ingot | 12-32 | Common | 10 | 6.94% | 6.94% | 6.94% |
| Bone | 8-24 | Common | 8 | 5.56% | 5.56% | 5.56% |
| Candle | 4-16 | Common | 8 | 5.56% | 5.56% | 5.56% |
| Glass | 16-64 | Common | 8 | 5.56% | 5.56% | 5.56% |
| Rotten Flesh | 8-24 | Common | 8 | 5.56% | 5.56% | 5.56% |
| Spider Eye | 6-16 | Common | 8 | 5.56% | 5.56% | 5.56% |
| String | 8-24 | Common | 8 | 5.56% | 5.56% | 5.56% |
| Gold Ingot | 8-20 | Uncommon | 14 | 9.72% | 9.72% | 9.72% |
| Enchanted Bottle | 3-8 | Uncommon | 12 | 8.33% | 8.33% | 8.33% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 5.56% | 5.56% | 5.56% |
| Redstone | 16-48 | Uncommon | 8 | 5.56% | 5.56% | 5.56% |
| Diamond | 1-4 | Uncommon | 4 | 2.78% | 2.78% | 2.78% |
| Ender Pearl | 2-6 | Uncommon | 4 | 2.78% | 2.78% | 2.78% |

## Chapel enemies (`chapel_mob`)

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
| Bookshelf | 8-24 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Diamond | 2-6 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Purple Stained Glass | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Tinted Glass | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Torchflower Seeds | 2-6 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| White Candle | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Growth IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Keen Edge IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Power IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Protection IV (book) | 1 | Rare | 3 | 2.77% | 4.85% | 7.74% |
| Critical V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Growth V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Protection V (book) | 1 | Epic | 0.6 | 0.55% | 1.21% | 2.13% |
| Grand Enchanted Bottle | 1 | Legendary | 0.4 | 0.37% | 0.97% | 1.81% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.03 | 0.028% (1 in 3,608) | 0.085% (1 in 1,179) | 0.16% |

## Chapel enemies, stage II (`chapel_mob_2`)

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
| Bookshelf | 16-32 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Torchflower Seeds | 4-10 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Pearlescent Froglight | 4-12 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Tinted Glass | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| White Candle | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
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

## Chapel enemies, stage III (`chapel_mob_3`)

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
| Bookshelf | 16-32 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Pearlescent Froglight | 4-12 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Tinted Glass | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| White Candle | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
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

## Chapel enemies, stage IV (`chapel_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Bookshelf | 16-32 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Pearlescent Froglight | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Tinted Glass | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| White Candle | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## Chapel enemies, stage V (`chapel_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Bookshelf | 16-32 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Pearlescent Froglight | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Tinted Glass | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| White Candle | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## Chapel bosses (`chapel_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| Chiseled Bookshelf | 16-32 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Pearlescent Froglight | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

## Chapel bosses, stage II (`chapel_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| Pearlescent Froglight | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## Chapel bosses, stage III (`chapel_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| Pearlescent Froglight | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## Chapel bosses, stage IV (`chapel_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| Pearlescent Froglight | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## Chapel bosses, stage V (`chapel_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| Pearlescent Froglight | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

## Forge chests (`forge_chest`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 64.7% | 64.7% | 64.7% | 64.7% | 64.7% | 64.7% |
| Uncommon | 35.3% | 35.3% | 35.3% | 35.3% | 35.3% | 35.3% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Copper Ingot | 20-48 | Common | 14 | 10.3% | 10.3% | 10.3% |
| Iron Ingot | 8-24 | Common | 14 | 10.3% | 10.3% | 10.3% |
| Coal | 24-64 | Common | 12 | 8.82% | 8.82% | 8.82% |
| Basalt | 16-64 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Blackstone | 16-64 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Bone | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Leather | 6-16 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Rotten Flesh | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| String | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Gold Ingot | 6-16 | Uncommon | 10 | 7.35% | 7.35% | 7.35% |
| Enchanted Bottle | 2-6 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Redstone | 16-48 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Blaze Rod | 2-6 | Uncommon | 6 | 4.41% | 4.41% | 4.41% |
| Diamond | 1-4 | Uncommon | 4 | 2.94% | 2.94% | 2.94% |
| Ender Pearl | 2-6 | Uncommon | 4 | 2.94% | 2.94% | 2.94% |

## Forge enemies (`forge_mob`)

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
| Diamond | 2-6 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Polished Blackstone Bricks | 16-64 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Blaze Rod | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Chiseled Copper | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Polished Basalt | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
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

## Forge enemies, stage II (`forge_mob_2`)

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
| Polished Blackstone Bricks | 32-64 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Torchflower Seeds | 4-10 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Blaze Rod | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Polished Basalt | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Shroomlight | 4-12 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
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

## Forge enemies, stage III (`forge_mob_3`)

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
| Polished Blackstone Bricks | 32-64 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Blaze Rod | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Polished Basalt | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Shroomlight | 4-12 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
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

## Forge enemies, stage IV (`forge_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Polished Blackstone Bricks | 32-64 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Blaze Rod | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Polished Basalt | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Shroomlight | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## Forge enemies, stage V (`forge_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Polished Blackstone Bricks | 32-64 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Blaze Rod | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Polished Basalt | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Shroomlight | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## Forge bosses (`forge_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| Cut Copper | 32-64 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Shroomlight | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

## Forge bosses, stage II (`forge_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| Shroomlight | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## Forge bosses, stage III (`forge_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| Shroomlight | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## Forge bosses, stage IV (`forge_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| Shroomlight | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## Forge bosses, stage V (`forge_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| Shroomlight | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

## End chests (`end_chest`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Common | 66.2% | 66.2% | 66.2% | 66.2% | 66.2% | 66.2% |
| Uncommon | 33.8% | 33.8% | 33.8% | 33.8% | 33.8% | 33.8% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Iron Ingot | 8-24 | Common | 14 | 10.3% | 10.3% | 10.3% |
| Coal | 16-48 | Common | 10 | 7.35% | 7.35% | 7.35% |
| Copper Ingot | 12-32 | Common | 10 | 7.35% | 7.35% | 7.35% |
| Bone | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Chorus Fruit | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| End Stone | 16-64 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Leather | 6-16 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Rotten Flesh | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Spider Eye | 6-16 | Common | 8 | 5.88% | 5.88% | 5.88% |
| String | 8-24 | Common | 8 | 5.88% | 5.88% | 5.88% |
| Gold Ingot | 6-16 | Uncommon | 10 | 7.35% | 7.35% | 7.35% |
| Enchanted Bottle | 2-6 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Ender Pearl | 4-10 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Lapis Lazuli | 12-32 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Redstone | 16-48 | Uncommon | 8 | 5.88% | 5.88% | 5.88% |
| Diamond | 1-4 | Uncommon | 4 | 2.94% | 2.94% | 2.94% |

## End enemies (`end_mob`)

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
| Diamond | 2-6 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| Purpur Block | 16-64 | Uncommon | 12 | 11.1% | 9.69% | 7.74% |
| End Stone Bricks | 16-48 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Ender Pearl | 4-12 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
| Purpur Pillar | 16-64 | Uncommon | 10 | 9.24% | 8.08% | 6.45% |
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

## End enemies, stage II (`end_mob_2`)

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
| Purpur Block | 32-64 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| Torchflower Seeds | 4-10 | Uncommon | 10 | 9.37% | 7.54% | 5.43% |
| End Rod | 4-12 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| End Stone Bricks | 32-64 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
| Ender Pearl | 8-16 | Uncommon | 8 | 7.49% | 6.03% | 4.34% |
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

## End enemies, stage III (`end_mob_3`)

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
| Purpur Block | 32-64 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.88% | 7.71% | 5.36% |
| End Rod | 4-12 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| End Stone Bricks | 32-64 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
| Ender Pearl | 8-16 | Uncommon | 8 | 7.91% | 6.17% | 4.28% |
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

## End enemies, stage IV (`end_mob_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 78.8% | 66.6% | 57.6% | 45.4% | 37.5% | 27.8% |
| Epic | 11.8% | 17.5% | 21.6% | 27.3% | 30.9% | 35.4% |
| Legendary | 8.87% | 15% | 19.4% | 25.6% | 29.5% | 34.4% |
| Mythic | 0.51% | 0.97% | 1.31% | 1.77% | 2.07% | 2.44% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 24-48 | Uncommon | 24 | 23.6% | 17.3% | 11.2% |
| Diamond | 8-18 | Uncommon | 12 | 11.8% | 8.64% | 5.62% |
| Purpur Block | 32-64 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.85% | 7.2% | 4.69% |
| End Rod | 4-12 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| End Stone Bricks | 32-64 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Ender Pearl | 8-16 | Uncommon | 8 | 7.88% | 5.76% | 3.75% |
| Growth V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Keen Edge V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Power V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Protection V (book) | 1 | Epic | 3 | 2.96% | 5.4% | 7.73% |
| Grand Enchanted Bottle | 1 | Legendary | 4 | 3.94% | 8.64% | 13.1% |
| Critical VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Growth VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Keen Edge VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Power VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Protection VI (book) | 1 | Legendary | 1 | 0.99% | 2.16% | 3.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.4 | 0.39% | 1.01% | 1.59% |
| Growth VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Keen Edge VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Power VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |
| Protection VII (book) | 1 | Mythic | 0.03 | 0.03% (1 in 3,384) | 0.076% (1 in 1,322) | 0.12% |

## End enemies, stage V (`end_mob_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 75.2% | 61.3% | 51.7% | 39.4% | 31.9% | 23% |
| Epic | 9.89% | 14.1% | 17% | 20.8% | 23.1% | 25.7% |
| Legendary | 13.8% | 22.6% | 28.6% | 36.3% | 41.1% | 46.6% |
| Mythic | 1.11% | 2.03% | 2.67% | 3.49% | 3.99% | 4.58% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 20 | 19.8% | 13.6% | 8.39% |
| Diamond | 12-24 | Uncommon | 12 | 11.9% | 8.17% | 5.03% |
| Purpur Block | 32-64 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| Torchflower Seeds | 6-14 | Uncommon | 10 | 9.89% | 6.81% | 4.19% |
| End Rod | 4-12 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| End Stone Bricks | 32-64 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Ender Pearl | 8-16 | Uncommon | 8 | 7.91% | 5.45% | 3.35% |
| Growth V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Keen Edge V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Power V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Protection V (book) | 1 | Epic | 2.5 | 2.47% | 4.25% | 5.76% |
| Grand Enchanted Bottle | 1-2 | Legendary | 5 | 4.94% | 10.2% | 14.7% |
| Critical VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Growth VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Keen Edge VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Power VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Protection VI (book) | 1 | Legendary | 1.8 | 1.78% | 3.68% | 5.28% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.8 | 0.79% | 1.91% | 2.85% |
| Growth VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Keen Edge VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Power VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |
| Protection VII (book) | 1 | Mythic | 0.08 | 0.079% (1 in 1,264) | 0.19% | 0.29% |

## End bosses (`end_boss`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.3% | 52.7% | 43.3% | 31.9% | 25.3% | 17.9% |
| Epic | 20.4% | 28% | 32.8% | 38.7% | 42.2% | 46% |
| Legendary | 11.6% | 18.2% | 22.5% | 27.6% | 30.6% | 33.9% |
| Mythic | 0.61% | 1.08% | 1.38% | 1.74% | 1.95% | 2.19% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 16-48 | Uncommon | 30 | 30.6% | 19.7% | 11.5% |
| Diamond | 6-14 | Uncommon | 16 | 16.3% | 10.5% | 6.13% |
| End Rod | 8-24 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Purpur Pillar | 32-64 | Uncommon | 10 | 10.2% | 6.57% | 3.83% |
| Growth V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Power V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Protection V (book) | 1 | Epic | 5 | 5.1% | 8.21% | 10.5% |
| Grand Enchanted Bottle | 1 | Legendary | 9 | 9.18% | 17.7% | 24.1% |
| Critical VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Growth VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Protection VI (book) | 1 | Legendary | 0.8 | 0.82% | 1.58% | 2.15% |
| Mythic Enchanted Bottle | 1 | Mythic | 0.6 | 0.61% | 1.38% | 1.95% |

## End bosses, stage II (`end_boss_2`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 51.1% | 35.7% | 27.5% | 18.8% | 14.3% | 9.63% |
| Epic | 24.5% | 30% | 33% | 36% | 37.7% | 39.3% |
| Legendary | 23% | 32.2% | 37.1% | 42.2% | 44.9% | 47.7% |
| Mythic | 1.33% | 2.09% | 2.5% | 2.93% | 3.15% | 3.38% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Enchanted Bottle | 32-64 | Uncommon | 26 | 26.6% | 14.3% | 7.42% |
| Diamond | 10-20 | Uncommon | 14 | 14.3% | 7.69% | 3.99% |
| End Rod | 16-32 | Uncommon | 10 | 10.2% | 5.49% | 2.85% |
| Growth V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Keen Edge V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Power V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Protection V (book) | 1 | Epic | 6 | 6.13% | 8.24% | 9.41% |
| Grand Enchanted Bottle | 1 | Legendary | 15 | 15.3% | 24.7% | 30% |
| Critical VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Growth VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Keen Edge VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Power VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Protection VI (book) | 1 | Legendary | 1.5 | 1.53% | 2.47% | 3% |
| Mythic Enchanted Bottle | 1 | Mythic | 1.3 | 1.33% | 2.5% | 3.15% |

## End bosses, stage III (`end_boss_3`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 26.9% | 16% | 11.4% | 7.21% | 5.27% | 3.43% |
| Epic | 22.4% | 23.3% | 23.7% | 24% | 24.2% | 24.3% |
| Legendary | 46.6% | 55.3% | 59% | 62.3% | 63.8% | 65.3% |
| Mythic | 4.04% | 5.4% | 5.97% | 6.48% | 6.72% | 6.95% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 16-32 | Uncommon | 14 | 15.7% | 6.63% | 3.08% |
| End Rod | 32-64 | Uncommon | 10 | 11.2% | 4.74% | 2.2% |
| Growth V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Keen Edge V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Power V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Protection V (book) | 1 | Epic | 5 | 5.61% | 5.92% | 6.04% |
| Grand Enchanted Bottle | 1-2 | Legendary | 24 | 26.9% | 34.1% | 36.9% |
| Critical VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Growth VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Keen Edge VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Power VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Protection VI (book) | 1 | Legendary | 3.5 | 3.93% | 4.97% | 5.38% |
| Mythic Enchanted Bottle | 1 | Mythic | 3 | 3.37% | 4.97% | 5.6% |
| Growth VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Keen Edge VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Power VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |
| Protection VII (book) | 1 | Mythic | 0.15 | 0.17% | 0.25% | 0.28% |

## End bosses, stage IV (`end_boss_4`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 24.1% | 13.9% | 9.75% | 6.11% | 4.45% | 2.88% |
| Epic | 16.1% | 16.2% | 16.3% | 16.3% | 16.3% | 16.3% |
| Legendary | 53.2% | 61.3% | 64.6% | 67.5% | 68.8% | 70.1% |
| Mythic | 6.63% | 8.59% | 9.39% | 10.1% | 10.4% | 10.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 24-48 | Uncommon | 14 | 14.1% | 5.69% | 2.6% |
| End Rod | 32-64 | Uncommon | 10 | 10% | 4.06% | 1.85% |
| Growth V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Keen Edge V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Power V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Protection V (book) | 1 | Epic | 4 | 4.02% | 4.06% | 4.08% |
| Grand Enchanted Bottle | 1-3 | Legendary | 28 | 28.1% | 34.1% | 36.4% |
| Critical VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Growth VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Keen Edge VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Power VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Protection VI (book) | 1 | Legendary | 5 | 5.02% | 6.1% | 6.49% |
| Mythic Enchanted Bottle | 1 | Mythic | 5 | 5.02% | 7.11% | 7.88% |
| Growth VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Keen Edge VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Power VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |
| Protection VII (book) | 1 | Mythic | 0.4 | 0.4% | 0.57% | 0.63% |

## End bosses, stage V (`end_boss_5`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 23.1% | 13% | 9.02% | 5.61% | 4.07% | 2.63% |
| Epic | 7.69% | 7.57% | 7.52% | 7.48% | 7.46% | 7.44% |
| Legendary | 57.7% | 64.9% | 67.7% | 70.1% | 71.2% | 72.2% |
| Mythic | 11.5% | 14.6% | 15.8% | 16.8% | 17.3% | 17.7% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Diamond | 32-64 | Uncommon | 14 | 13.5% | 5.26% | 2.37% |
| End Rod | 32-64 | Uncommon | 10 | 9.62% | 3.76% | 1.69% |
| Growth V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Keen Edge V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Power V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Protection V (book) | 1 | Epic | 2 | 1.92% | 1.88% | 1.86% |
| Grand Enchanted Bottle | 2-4 | Legendary | 30 | 28.8% | 33.8% | 35.6% |
| Critical VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Growth VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Keen Edge VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Power VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Protection VI (book) | 1 | Legendary | 6 | 5.77% | 6.77% | 7.12% |
| Mythic Enchanted Bottle | 1 | Mythic | 8 | 7.69% | 10.5% | 11.5% |
| Growth VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Keen Edge VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Power VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |
| Protection VII (book) | 1 | Mythic | 1 | 0.96% | 1.32% | 1.44% |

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
