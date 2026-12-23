---
title: Gear Score and Danger Colors
tags: [combat, formula]
---

The strength above a mob is colored for each player, depending on how dangerous the mob is **for you**.

## Gear score
Your gear score uses the same math as mob strength:

**Gear score = √(attack per hit × health with defense)**

- **Attack:** (5 + Damage) × (1 + Strength / 100), with average crits.
- **Health with defense:** Health × (1 + Defense / 100).

It is recalculated every 2 seconds. `/moblevel` shows it to you.

## Colors
| Strength ÷ gear score | Color |
|---|---|
| below 0.7 | green: easy |
| 0.7 to 1.3 | yellow: even |
| 1.3 to 2 | red: dangerous |
| 2 and up | dark red with ☠: deadly |

At 1, you and the mob need about the same number of hits.

> [!important] Mobs don't scale with your gear
> Your gear score does **not** affect how strong mobs spawn. New gear really makes you stronger, and the color shows it: the same zombie turns from red to green.
