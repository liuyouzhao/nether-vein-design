# Attributes

Attributes are numbers that describe the [character](../../).
There are two groups:

- **Internal Attributes**: Strength, Intelligence and Dexterity
- **External Attributes**: calculated with formulas that can use Internal Attributes, equipment and buffs

There are no roles or classes.

## Internal Attributes

| Attribute | Abbreviation | Definition |
| --- | --- | --- |
| Strength | STR | The character's physical strength. Increases HP, SP, carry capacity and running speed. Can increase physical damage and attack speed, depending on the weapon's weights. |
| Intelligence | INT | The character's intelligence. Increases MP and magic damage. Can increase physical damage and attack speed, depending on the weapon's weights. |
| Dexterity | DEX | The character's dexterity. Increases dodge rate, hit rate, critical strike rate and running speed. Can increase physical damage and attack speed, depending on the weapon's weights. |

## External Attributes

| Attribute | Definition |
| --- | --- |
| HP (Health Points) | The amount of damage the character can take. |
| MP (Magic Points) | The amount of magic available to spend. |
| SP (Stamina Points) | The amount of stamina available to spend. |
| Physical damage | The Cutting damage and the Blunt damage the character deals. |
| Magic damage | The magic damage the character deals. |
| Attack speed | How fast the character makes physical attacks. |
| Running speed | How fast the character runs. |
| Magic resistance | Reduces magic. There are two: Energy and Mental resistance. Poison resistance works in the same way, but never comes from equipment. |
| Dodge rate | The chance to dodge a physical attack, but not an arrow. Reduced by the weight carried. |
| Hit rate | The chance for a weapon attack to hit. |
| Critical strike rate | The chance for a physical attack to be a critical strike (0.25 means 25%). |
| Carry capacity | The weight the character can carry. |

## Value rules

- Rates (dodge rate, hit rate, critical strike rate and magic resistance) are decimals from 0 to 1.
- Running speed and attack speed can be decimals.
- All other values are integers. Their formula results are rounded down.
- Internal Attributes have a minimum of 1 and no maximum.
- Dodge rate is limited to 0–47%, hit rate to 0–100% and critical strike rate to 0–45%.

## Formulas

E is the equipment bonus and B is the buff bonus. Each attribute has its own E and B, which are added directly.

```text
HP               = hpWithoutStrength + STR * hpPerStrength + E + B
MP               = INT * 10 + E + B
SP               = STR * 10 + E + B
Cutting damage   = weapon Cutting damage * (1 + attribute bonus) + E + B
Blunt damage     = weapon Blunt damage * (1 + attribute bonus) + E + B
Magic damage     = damage of the spell * (1 + min(INT * INT weight of the spell, limit of the spell)) + E + B
Magic resistance = clamp(E + B, 0, maximum), for Energy and for Mental resistance
Poison resistance = clamp(B, 0, maximum)
Carry capacity   = STR * 10 + E + B
```

Armour is not an attribute of the character. Every item has its own: see [Armour](../../../items_and_equipment/armour/armour.md).

```text
Attribute bonus = min(W_STR * STR, strengthBonusLimit)
                + min(W_DEX * DEX, dexterityBonusLimit)
                + min(W_INT * INT, intelligenceBonusLimit)
```

W_STR, W_DEX and W_INT are the weapon's damage weights, and every weapon has a limit for each of them. Cutting and Blunt damage share them. Weapon damage is a range, so both kinds of damage are ranges too.

The limits give every weapon its own potential. Strength makes a small hammer better, but only up to a point. A large hammer has a higher limit, so a character who puts all points into Strength needs heavier weapons. Players do not see the formula, but they feel it when they play. Armour-breaking damage, Bleeding rate and Knockdown rate do not depend on attributes.

```text
Load ratio           = weight carried / max(1, Carry capacity)
Dodge rate           = clamp(dodgeRateAtDexterity10 + (dodgeRateAtDexterity180 - dodgeRateAtDexterity10) * (DEX - 10) / 170 + E + B, 0, highestDodgeRate) * max(0, 1 - (Load ratio / loadWithoutDodge) ^ dodgeLoadCurveExponent)
Hit rate             = clamp(hitRateWithoutDexterity + DEX * hitRatePerDexterity + E + B, 0, 1)
Critical strike rate = clamp(DEX / 180 * 0.45 + E + B, 0, 0.45)
Running speed        = (171 + 0.65 * STR + 0.85 * DEX + E + B) * (1 - 0.32 * clamp(Load ratio, 0, 1))
Attack speed         = 1 / Time between two attacks
```

clamp(x, min, max) keeps x between min and max.

Dodge rate, hit rate and critical strike rate grow evenly with DEX. Hit rate starts from a base of 50%, so a character without any DEX misses half of its attacks. At DEX 180, DEX alone reaches the limit of dodge rate, hit rate and critical strike rate.

HP must not decide how hard a character is to kill. Armour, block, dodge and parry do this, and block is the most important of the three. So a character with STR 180 has only twice the HP of one with STR 30. Without any equipment, it survives about 2 to 4 more hits than a commoner, or about 8 more with a dagger:

| STR | HP |
| ---: | ---: |
| 20 | 420 |
| 30 | 450 |
| 100 | 660 |
| 180 | 900 |

DEX 10 gives 4% dodge rate and DEX 180 gives 47%, with a straight line between them. A small load changes little, but then the dodge rate falls faster and faster, and at a load of 50% nothing is left. So a character who wants to dodge needs light armour:

| DEX | No load | Load 15% | Load 30% | Load 50% |
| ---: | ---: | ---: | ---: | ---: |
| 10 | 4% | 3.6% | 2.6% | 0% |
| 30 | 9.1% | 8.2% | 5.8% | 0% |
| 90 | 24.2% | 22.1% | 15.5% | 0% |
| 180 | 47% | 42.8% | 30.1% | 0% |

The time between two attacks is in [Combat](../../../combat/combat.md#time-of-an-attack). It uses the weapon's swing speed weights S_STR, S_DEX and S_INT, with a limit for each. Attack speed is in attacks per second.

Every spell has its own limit too, so a small spell does not grow for ever. But every spell must stay useful for the whole game: a spell is special by what it does, and no spell is only an early, weaker form of another.

All numbers in the running speed formula are prototype values, not final. The character can also walk, at 58% of running speed (prototype value).

The [Parry rate](../../../combat/combat.md#parry-rate) and the [Block rate](../../../combat/combat.md#block-rate) are in Combat. All constants of the formulas have one value for men and one for women.

## Weight

A character can carry more than its Carry capacity, but then it moves worse.

| Load | Load ratio | Movement |
| --- | --- | --- |
| Normal | Up to 100% | Can run |
| Heavily Weighted | Above 100% | Can only walk. Dodge rate and Parry rate are at most 2.5% |
| Overweighted | Above 150% | Cannot move. Dodge rate and Parry rate are 0 |

There is no other limit for the inventory.

## Damage taken

```text
Magic = Magic damage * (1 - resistance to this kind)
```

- Physical damage is Cutting damage and Blunt damage. The [Deduction stack](../../../items_and_equipment/armour/armour.md#deduction-stack) reduces both, for normal hits and for critical strikes.
- Damage is a value picked from the attacker's physical damage range.
- A physical attack rolls hit rate, then the target's dodge rate, then the Body part, then block or parry. Nobody can dodge or parry an arrow. Critical strike rate is only rolled when nothing blocked or parried. Magic makes none of these rolls, so it cannot be a critical strike.
- In the prototype, final damage is at least 0 and is rounded to the nearest integer.

At 0 HP, a death event is triggered.

## What sets and changes values

- **Character background** determines the starting values of Internal Attributes. This is part of Profiling.
- **Character progression**: the player assigns points to Internal Attributes. The maximum level is 60, and every level gives 3 points. Assigned points cannot be taken back.
- **[Items & equipment](../../../items_and_equipment/)** and **buffs** can change Internal and External Attributes directly. The change is undone when the item is removed or the buff ends.

**Buffs** are temporary effects, both positive and negative.

If a change would push an Internal Attribute below 1, the value stops at 1. Undoing the change restores the previous value. For example, STR 3 with a −5 buff becomes 1, then returns to 3 when the buff ends.

## Open items

- The maximum of the Magic resistances
- The weights and limits of every weapon
- Final values for running speed and walking speed
- Final minimum damage and rounding of final damage
- Genre and combat style
