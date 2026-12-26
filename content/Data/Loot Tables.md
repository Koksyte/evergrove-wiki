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
| Common Lootbox | 1 | 2 | 1 | 0 | 19.6% | 1.95% | 0.28% | 0.022% | 0.3% |
| Uncommon Lootbox | 2 | 3 | 1 | 50 | 26.4% | 3.06% | 0.51% | 0.045% | 0.55% |
| Rare Lootbox | 3 | 4 | 2 | 100 | 31.9% | 3.96% | 0.69% | 0.063% | 1.5% |
| Epic Lootbox | 4 | 5 | 2 | 200 | 40.3% | 5.33% | 0.97% | 0.091% | 2.1% |
| Legendary Lootbox | 5 | 6 | 3 | 300 | 46.3% | 6.32% | 1.17% | 0.11% | 3.79% |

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
| Rare | 19.6% | 26.4% | 31.9% | 40.3% | 46.3% | 54.6% |
| Epic | 1.95% | 3.06% | 3.96% | 5.33% | 6.32% | 7.67% |
| Legendary | 0.28% | 0.51% | 0.69% | 0.97% | 1.17% | 1.44% |
| Mythic | 0.022% | 0.045% | 0.063% | 0.091% | 0.11% | 0.14% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Experience Bottle | 8-16 | Uncommon | 30 | 4.46% | 3.62% | 2.63% |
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
| Enchanted Bottle | 1 | Rare | 8 | 1.19% | 1.93% | 2.81% |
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
| Enchanted Golden Apple | 1 | Legendary | 0.3 | 0.045% (1 in 2,240) | 0.11% | 0.18% |
| Geode Shard | 1 | Legendary | 0.3 | 0.045% (1 in 2,240) | 0.11% | 0.18% |
| Grand Enchanted Bottle | 1 | Legendary | 0.3 | 0.045% (1 in 2,240) | 0.11% | 0.18% |
| Nether Star | 1 | Legendary | 0.2 | 0.03% (1 in 3,361) | 0.072% (1 in 1,380) | 0.12% |
| Critical VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Growth VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Harvesting VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Keen Edge VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Luck VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Lumberjack VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Power Strike VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Prospector VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Protection VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Treasure Hunter VI (book) | 1 | Legendary | 0.05 | 0.0074% (1 in 13,443) | 0.018% (1 in 5,520) | 0.031% (1 in 3,256) |
| Bloodlust I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Bountiful I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Executioner I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Forest Spirit I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Guardian I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Last Stand I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Safekeeping I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Vein Breaker I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Volley I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.03 | 0.0045% (1 in 22,405) | 0.011% (1 in 9,200) | 0.018% (1 in 5,427) |
| Mythic Enchanted Bottle | 1 | Mythic | 0.05 | 0.0074% (1 in 13,443) | 0.021% (1 in 4,731) | 0.037% (1 in 2,681) |
| Resonant Geode | 1 | Mythic | 0.05 | 0.0074% (1 in 13,443) | 0.021% (1 in 4,731) | 0.037% (1 in 2,681) |
| Growth VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,430) | 0.0021% (1 in 47,313) | 0.0037% (1 in 26,815) |
| Harvesting VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,430) | 0.0021% (1 in 47,313) | 0.0037% (1 in 26,815) |
| Keen Edge VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,430) | 0.0021% (1 in 47,313) | 0.0037% (1 in 26,815) |
| Prospector VII (book) | 1 | Mythic | 0.005 | 0.00074% (1 in 134,430) | 0.0021% (1 in 47,313) | 0.0037% (1 in 26,815) |
| Bloodlust II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Bountiful II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Executioner II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Forest Spirit II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Guardian II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Last Stand II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Safekeeping II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Vein Breaker II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Volley II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |
| Wisdom II (book) ⭐ | 1 | Mythic | 0.003 | 0.00045% (1 in 224,050) | 0.0013% (1 in 78,855) | 0.0022% (1 in 44,691) |

## Mining treasure finds (`mining_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 79.7% | 72% | 65.6% | 55.7% | 48.4% | 38.3% |
| Rare | 17.9% | 24.3% | 29.5% | 37.6% | 43.6% | 51.8% |
| Epic | 1.99% | 3.15% | 4.1% | 5.57% | 6.65% | 8.15% |
| Legendary | 0.32% | 0.58% | 0.79% | 1.11% | 1.36% | 1.69% |
| Mythic | 0.0085% | 0.017% | 0.024% | 0.036% | 0.044% | 0.055% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Experience Bottle | 8-16 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Coal | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Copper Ingot | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Gold Ingot | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Iron Ingot | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Lapis Lazuli | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Quartz | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Refined Redstone | 2-4 | Uncommon | 20 | 9.97% | 8.2% | 6.05% |
| Compressed Coal | 1 | Rare | 8 | 3.99% | 6.56% | 9.68% |
| Compressed Cobblestone | 1 | Rare | 8 | 3.99% | 6.56% | 9.68% |
| Efficiency IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.84% |
| Excavator IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.84% |
| Geologist IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.84% |
| Prospector IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.84% |
| Swift Pick IV (book) | 1 | Rare | 4 | 1.99% | 3.28% | 4.84% |
| Efficiency V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Excavator V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Geologist V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Prospector V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Swift Pick V (book) | 1 | Epic | 0.8 | 0.4% | 0.82% | 1.33% |
| Geode Shard | 1 | Legendary | 0.2 | 0.1% (1 in 1,003) | 0.25% | 0.42% |
| Efficiency VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,508) | 0.098% (1 in 1,017) | 0.17% |
| Excavator VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,508) | 0.098% (1 in 1,017) | 0.17% |
| Geologist VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,508) | 0.098% (1 in 1,017) | 0.17% |
| Prospector VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,508) | 0.098% (1 in 1,017) | 0.17% |
| Swift Pick VI (book) | 1 | Legendary | 0.08 | 0.04% (1 in 2,508) | 0.098% (1 in 1,017) | 0.17% |
| Vein Breaker I (book) ⭐ | 1 | Legendary | 0.02 | 0.01% (1 in 10,033) | 0.025% (1 in 4,066) | 0.042% (1 in 2,362) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.01% (1 in 10,033) | 0.025% (1 in 4,066) | 0.042% (1 in 2,362) |
| Prospector VII (book) | 1 | Mythic | 0.006 | 0.003% (1 in 33,443) | 0.0086% (1 in 11,618) | 0.015% (1 in 6,483) |
| Swift Pick VII (book) | 1 | Mythic | 0.006 | 0.003% (1 in 33,443) | 0.0086% (1 in 11,618) | 0.015% (1 in 6,483) |
| Resonant Geode | 1 | Mythic | 0.005 | 0.0025% (1 in 40,131) | 0.0072% (1 in 13,942) | 0.013% (1 in 7,779) |

## Woodchopping treasure finds (`foraging_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 73.3% | 64.2% | 57.1% | 46.8% | 39.6% | 30.3% |
| Rare | 23.5% | 30.8% | 36.5% | 44.9% | 50.7% | 58.2% |
| Epic | 2.93% | 4.49% | 5.71% | 7.48% | 8.71% | 10.3% |
| Legendary | 0.26% | 0.46% | 0.62% | 0.84% | 1% | 1.2% |
| Mythic | 0.0088% | 0.017% | 0.024% | 0.034% | 0.04% | 0.049% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Experience Bottle | 8-16 | Uncommon | 20 | 14.7% | 11.4% | 7.92% |
| Refined Birch Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.92% |
| Refined Cherry Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.92% |
| Refined Oak Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.92% |
| Refined Spruce Log | 2-4 | Uncommon | 20 | 14.7% | 11.4% | 7.92% |
| Compressed Oak Log | 1 | Rare | 8 | 5.87% | 9.14% | 12.7% |
| Compressed Spruce Log | 1 | Rare | 8 | 5.87% | 9.14% | 12.7% |
| Efficiency IV (book) | 1 | Rare | 4 | 2.93% | 4.57% | 6.33% |
| Lumberjack IV (book) | 1 | Rare | 4 | 2.93% | 4.57% | 6.33% |
| Power Strike IV (book) | 1 | Rare | 4 | 2.93% | 4.57% | 6.33% |
| Woodland Luck IV (book) | 1 | Rare | 4 | 2.93% | 4.57% | 6.33% |
| Efficiency V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Heartwood | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Lumberjack V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Power Strike V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Woodland Luck V (book) | 1 | Epic | 0.8 | 0.59% | 1.14% | 1.74% |
| Efficiency VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,705) | 0.14% | 0.22% |
| Lumberjack VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,705) | 0.14% | 0.22% |
| Power Strike VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,705) | 0.14% | 0.22% |
| Woodland Luck VI (book) | 1 | Legendary | 0.08 | 0.059% (1 in 1,705) | 0.14% | 0.22% |
| Forest Spirit I (book) ⭐ | 1 | Legendary | 0.02 | 0.015% (1 in 6,819) | 0.034% (1 in 2,919) | 0.055% (1 in 1,804) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.015% (1 in 6,819) | 0.034% (1 in 2,919) | 0.055% (1 in 1,804) |
| Lumberjack VII (book) | 1 | Mythic | 0.006 | 0.0044% (1 in 22,729) | 0.012% (1 in 8,339) | 0.02% (1 in 4,953) |
| Woodland Luck VII (book) | 1 | Mythic | 0.006 | 0.0044% (1 in 22,729) | 0.012% (1 in 8,339) | 0.02% (1 in 4,953) |

## Farming treasure finds (`farming_treasure`)

**Chance per rarity**

| Rarity | MF 0 | MF 50 | MF 100 | MF 200 | MF 300 | MF 500 |
|---|---|---|---|---|---|---|
| Uncommon | 67.8% | 58.1% | 50.8% | 40.6% | 33.8% | 25.4% |
| Rare | 29.8% | 38.3% | 44.7% | 53.6% | 59.5% | 66.9% |
| Epic | 2.17% | 3.25% | 4.06% | 5.2% | 5.95% | 6.9% |
| Legendary | 0.19% | 0.33% | 0.43% | 0.57% | 0.66% | 0.78% |
| Mythic | 0.0081% | 0.016% | 0.021% | 0.029% | 0.034% | 0.041% |

**All entries**

| Item | Amount | Rarity | Weight | MF 0 | MF 100 | MF 300 |
|---|---|---|---|---|---|---|
| Experience Bottle | 8-16 | Uncommon | 20 | 13.6% | 10.2% | 6.76% |
| Refined Carrot | 2-4 | Uncommon | 20 | 13.6% | 10.2% | 6.76% |
| Refined Potato | 2-4 | Uncommon | 20 | 13.6% | 10.2% | 6.76% |
| Refined Sugar Cane | 2-4 | Uncommon | 20 | 13.6% | 10.2% | 6.76% |
| Refined Wheat | 2-4 | Uncommon | 20 | 13.6% | 10.2% | 6.76% |
| Compressed Carrot | 1 | Rare | 8 | 5.42% | 8.13% | 10.8% |
| Compressed Nether Wart | 1 | Rare | 8 | 5.42% | 8.13% | 10.8% |
| Compressed Sugar Cane | 1 | Rare | 8 | 5.42% | 8.13% | 10.8% |
| Compressed Wheat | 1 | Rare | 8 | 5.42% | 8.13% | 10.8% |
| Farming Wisdom IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.41% |
| Green Thumb IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.41% |
| Harvesting IV (book) | 1 | Rare | 4 | 2.71% | 4.06% | 5.41% |
| Farming Wisdom V (book) | 1 | Epic | 0.8 | 0.54% | 1.02% | 1.49% |
| Green Thumb V (book) | 1 | Epic | 0.8 | 0.54% | 1.02% | 1.49% |
| Harvesting V (book) | 1 | Epic | 0.8 | 0.54% | 1.02% | 1.49% |
| Verdant Seed | 1 | Epic | 0.8 | 0.54% | 1.02% | 1.49% |
| Farming Wisdom VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,844) | 0.12% | 0.19% |
| Green Thumb VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,844) | 0.12% | 0.19% |
| Harvesting VI (book) | 1 | Legendary | 0.08 | 0.054% (1 in 1,844) | 0.12% | 0.19% |
| Bountiful I (book) ⭐ | 1 | Legendary | 0.02 | 0.014% (1 in 7,375) | 0.03% (1 in 3,281) | 0.047% (1 in 2,112) |
| Wisdom I (book) ⭐ | 1 | Legendary | 0.02 | 0.014% (1 in 7,375) | 0.03% (1 in 3,281) | 0.047% (1 in 2,112) |
| Green Thumb VII (book) | 1 | Mythic | 0.006 | 0.0041% (1 in 24,582) | 0.011% (1 in 9,375) | 0.017% (1 in 5,797) |
| Harvesting VII (book) | 1 | Mythic | 0.006 | 0.0041% (1 in 24,582) | 0.011% (1 in 9,375) | 0.017% (1 in 5,797) |
