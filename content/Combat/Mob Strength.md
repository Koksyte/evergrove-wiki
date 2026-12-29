---
title: Mob Strength
tags: [combat, formula]
---

Mobs get stronger as you progress. Above every mob you see its **strength**, for example `⚔ 37 | Zombie 120/120❤`. How strong mobs are where you stand is shown by `/moblevel` (short) and `/mobinfo` (with explanation).

## 1. Your combat progress
**P = 50% × server level + 50% × combat level × 3**

Combat counts three times because it only goes to 50, while the [[Server Level]] goes to 150. If you farm a lot and fight little, your P is lower and you get easier mobs.

Example: server level 60, combat 5 → P = 30 + 7.5 = **37**.

## 2. A mob's level
**Mob level = P of nearby players + zone bonus ± spread**

- The nearest player within 128 blocks counts. If more players are within 32 blocks of them, the group's average counts.
- In such a group, the weakest player sets a limit: mobs are at most **15 levels** above them. If the zone bonus is higher than 15, the limit is their P plus the zone bonus.
- Spread: ±2 alone, ±1 in a group.
- Without any players nearby, only the zone bonus counts.
- The level is fixed once the mob has spawned.

## 3. Zones
| Zone | Bonus |
|---|---|
| Distance from the center (Survival only) | +1 level per 200 blocks, at most +25 |
| Depth | below Y 50: +1 per 10 blocks, below Y 0 every block counts double |
| Deep Dark | +10 |
| Nether | +15 |
| End | +15 |
| Night | +2 |

**Minimums:** below Y 0, mobs are at least level 15, below Y −30 at least level 30, no matter who shows up. The [[Farm World]] has no distance rings, only depth counts there.

## 4. A mob's stats
- **Health = base health × (your base attack at level L ÷ at level 1) × gear factor(L)**
- **Damage = base damage × (your base health at level L ÷ at level 1) × gear factor(L)**

"Base" means the stats of a player **without gear**, only from server level and skills. The **gear factor** says how much stronger you should be from items at that level. If you have exactly that much, you need about as many hits as at the very start. More gear makes it easier.

So mobs grow faster than your base stats. Your gear makes up the difference, which is why it gets more and more important over time.

**Combat XP and coins** grow like the mob's health. Stronger mobs give more. Mobs from spawners give no XP and no coins.

## 5. Strength display
**Strength = √(health × damage)**, scaled so that a level 1 zombie has strength 10. The number depends only on the mob, not on you. The color does come from you, see [[Gear Score and Danger Colors]].

Base values of all mobs, gear factor and zones: [[Mob Values]].
