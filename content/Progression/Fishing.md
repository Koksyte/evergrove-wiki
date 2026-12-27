---
title: Fishing
tags: [progression, formula]
---

Fishing is the luck skill. Mining, Farming and Woodchopping grow through amount, Fishing grows through **quality**: gear and bait decide the direction, [[Magic Find]] decides how good it gets. Every Fishing level gives **+0.5 Magic Find**, and it counts everywhere, not only while fishing.

## How a catch works
1. **Cast.** Your Fishing Speed sets how long you wait.
2. **Something approaches.** A **?** swims towards your bobber.
3. **Bite.** The **?** becomes a **!** in the color of the rarity. Right-click to reel in. A gold **!** is a treasure, a red **!!** is a sea creature.
4. **Catch.** Your bait is only used up now. A missed bite costs nothing.

**Waiting time = 15 s / (1 + Fishing Speed / 100)**, give or take 20%, at least 3 s.

| Fishing Speed | Waiting time |
|---|---|
| 0 | 15 s |
| 50 | 10 s |
| 100 | 7.5 s |
| 200 | 5 s |

> [!info] Spots run dry
> After 40 catches within 4 blocks, a spot is empty for you. Move a few steps, or come back after 5 minutes. Other players are not affected.

## What you can catch
Rolled in this order:

| Catch | Base chance | Note |
|---|---|---|
| **Sea creature** | 5% | open water only, half as often on plots, never in the lobby |
| **Treasure** | 2% | open water only |
| **Sea materials** | 15% of the rest | prismarine, coral, clay, ink, string and more. The Driftwood Rod gets 20% and much more string for your first recipes |
| **Fish** | the rest | depends on place, time and weather |

**Open water** means about 5x5 blocks of water around your bobber with nothing in the way.

## Fish and sizes
There are 10 kinds of fish. Some only bite in certain waters, at night, in the rain or deep underground.

| Size | Chance | Counts as |
|---|---|---|
| Normal | 80% | 1 fish |
| Large | 17% | 2 fish |
| Huge | 3% | 4 fish |

## Reeling in rare fish
Fish from **Rare** upward fight back. A bar above the bobber runs down. When it shows **REEL!**, right-click.

| Rarity | Hits needed |
|---|---|
| Rare | 1 |
| Epic | 2 |
| Legendary | 3 |

After three mistakes (too early or too late) the fish is gone, but you keep your bait. Every hit makes the next bar 10% faster.

## Fish book
`/fishing` shows every kind with its place and time, your catches and your longest one.

- Every **new kind** gives **+1 Magic Find** for good, everywhere.
- The **first huge one** of each kind gives coins, from 1,000 (Common) to 50,000 (Legendary).

## Contests
Every two hours from **6 PM to 2 AM** (6, 8, 10, 12 and 2, German time) a contest runs for 15 minutes on all servers at once. Catch a fish anywhere, even in the lobby, and you are in. The goal is random:

| Goal | What counts |
|---|---|
| **Most fish** | every fish you catch |
| **Rarest fish** | your rarest one, with the same rarity the bigger one wins |
| **Most species** | how many different kinds you catch |
| **Biggest fish** | your biggest one, measured against its own kind |

Only fish count, no creatures, treasures or materials. Spots don't run dry during a contest. With at least two anglers there are prizes:

| Place | Prize |
|---|---|
| 1 | 5 Lootbox Keys and 25,000 Coins |
| 2 | 3 Lootbox Keys and 15,000 Coins |
| 3 | 2 Lootbox Keys and 10,000 Coins |
| Everyone else with 10+ fish | 1 Lootbox Key |

Anglers with the same score share the place, and each of them gets the full prize. After two first places, the next one is third.

You can win at most **5 Lootbox Keys per day** in contests. Anything above that is not paid out and does not go to anyone else, but you always get your coins. The day changes at 6 AM, so the rounds after midnight still count as the evening before.

`/fishing contest` shows the ranking and the next start. If you are offline at the end, you get your prize the next time you join.

## Baits
One bait is used per catch. Pick your bait with a right-click, with `/bait` or in the **Bait Basket**. If you like, the next bait moves up when one runs out. You craft baits or buy the simple ones from the Fisher, see [[Merchants]].

## Rods
The Driftwood Rod is the starter (craft it or buy it from the Fisher), the Angler's Rod comes at Fishing 5. After that you choose a direction, each as Rare and as an Epic upgrade:

| Rod | Direction |
|---|---|
| **Riptide Rod** | speed |
| **Salvage Rod** | sea materials and building blocks |
| **Harpoon Rod** | sea creatures. Reel in near a creature to pull it out of the water |
| **Gilded Rod** | treasure and luck |

The Epic upgrades need the **Abyssal Pearl**, see below.

## Sea creatures
Creatures come out of the water and most of them attack you. You only get the Fishing XP when you kill them. Loot goes to the angler and to everyone who dealt at least 10% of the damage, each with their own roll. Up to 5 creatures per player at once, they vanish after 3 minutes.

## Treasures
There are three tiers: **Good**, **Great** and **Outstanding Catch**, each with an item, coins and XP. Magic Find makes the better tiers more likely.

## Abyssal Pearl
The special component of fishing. Sources:

- **Tidehunter Armor:** 0.2 / 0.35 / 0.6% per catch with 2 / 3 / 4 pieces, multiplied by Magic Find
- **Drowned Captain** and **Abyssal Warden**
- **Outstanding Catches**

All fish, baits, rods, creatures and treasures with their numbers: [[Fish and Creatures]]. Armor: [[Set List]]. Pets: [[Pet List]].
