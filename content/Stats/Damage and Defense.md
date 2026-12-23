---
title: Damage and Defense
tags: [stats, formula, combat]
---

## Your damage
**Damage = (5 + Damage) × (1 + Strength / 100)**

On a critical hit (chance = Crit Chance in %) this is added:

**× (1 + Crit Damage / 100)**

Example: 50 Damage, 40 Strength, crit with 80% Crit Damage: (5 + 50) × 1.4 × 1.8 = **138.6**.

The vanilla attack cooldown still applies: clicking too fast deals less damage. Bows deal full damage when fully drawn, see [[Weapons and Bows]].

## Damage you take
**Damage × 100 / (100 + Defense)**

100 Defense halves the damage, 300 Defense lets only a quarter through.

## Mobs
Mobs have their own health and damage values that grow with your progress. See [[Mob Strength]] and [[Gear Score and Danger Colors]].

## Environment damage
Damage without an attacker (falling, fire, lava, drowning, poison, cactus …) is multiplied by 5 to match the higher health values. That way it still hurts.
