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
| Physical damage | The physical damage the character deals. |
| Magic damage | The magic damage the character deals. |
| Attack speed | How fast the character makes physical attacks. |
| Running speed | How fast the character runs. |
| Armour | Reduces physical damage taken. |
| Magic resistance | Reduces magic damage taken. |
| Dodge rate | The chance to dodge a physical attack. Reduced by the weight carried. |
| Hit rate | The chance for a weapon attack to hit. |
| Critical strike rate | The chance for a physical attack to be a critical strike (0.25 means 25%). |
| Carry capacity | The weight the character can carry. |

## Value rules

- Rates (dodge rate, hit rate, critical strike rate and magic resistance) are decimals from 0 to 1.
- Running speed and attack speed can be decimals.
- All other values are integers. Their formula results are rounded down.
- Internal Attributes have a minimum of 1 and no maximum.
- Dodge rate is limited to 0–67%, hit rate to 0–100% and critical strike rate to 0–45%.

## Formulas

E is the equipment bonus and B is the buff bonus. Each attribute has its own E and B, which are added directly.

```text
HP               = STR * 10 + E + B
MP               = INT * 10 + E + B
SP               = STR * 10 + E + B
Physical damage  = W_STR * STR + W_DEX * DEX + W_INT * INT + weapon damage + E + B
Magic damage     = INT * 10 + E + B
Magic resistance = clamp(E + B, 0, 1)
Armour           = E + B
Carry capacity   = STR * 10 + E + B
```

W_STR, W_DEX and W_INT are the weapon's damage weights. Weapon damage is a range, so physical damage is also a range.

```text
Load ratio           = weight carried / max(1, Carry capacity)
Dodge rate           = clamp(DEX / 180 * 0.67 + E + B - 0.15 * Load ratio, 0, 0.67)
Hit rate             = clamp(0.7 + DEX / 180 * 0.3 + E + B, 0, 1)
Critical strike rate = clamp(DEX / 180 * 0.45 + E + B, 0, 0.45)
Running speed        = (171 + 0.65 * STR + 0.85 * DEX + E + B) * (1 - 0.32 * clamp(Load ratio, 0, 1))
Attack speed         = (1 + (S_STR * STR + S_DEX * DEX + S_INT * INT) / 180) / weapon base attack interval + E + B
```

clamp(x, min, max) keeps x between min and max.

Dodge rate, hit rate and critical strike rate grow evenly with DEX. Hit rate starts from a base of 0.7. At DEX 180, DEX alone reaches the limit, but the weight carried still reduces dodge rate.

S_STR, S_DEX and S_INT are the weapon's swing speed weights. Attack speed is in attacks per second.

The 0.15 load penalty for dodge rate and all numbers in the running speed and attack speed formulas are prototype values, not final. The character can also walk, at 58% of running speed (prototype value).

## Weight

A character can carry more than its Carry capacity, but then it moves worse.

| Load | Load ratio | Movement |
| --- | --- | --- |
| Normal | Up to 100% | Can run |
| Heavily Weighted | Above 100% | Can only walk |
| Overweighted | Above 150% | Cannot move |

There is no other limit for the inventory.

## Damage taken

```text
Normal hit      = damage - Armour * (1 - penetration)
Critical strike = 2 * damage - Armour * (1 - min(1, 2 * penetration))
Magic           = Magic damage * (1 - Magic resistance)
```

- Damage is a value picked from the attacker's physical damage range.
- Penetration belongs to the weapon and is a decimal from 0 to 1.
- Some weapons ignore armour completely on a critical strike.
- A physical attack rolls hit rate, then the target's dodge rate, then critical strike rate. Magic makes none of these rolls, so it cannot be a critical strike.
- In the prototype, final damage is at least 0 and is rounded to the nearest integer.

At 0 HP, a death event is triggered.

## What sets and changes values

- **Character background** determines the starting values of Internal Attributes. This is part of Profiling.
- **Character progression**: the player assigns points to Internal Attributes. The maximum level is 60, and every level gives 3 points. Assigned points cannot be taken back.
- **[Items & equipment](../../../items_and_equipment/)** and **buffs** can change Internal and External Attributes directly. The change is undone when the item is removed or the buff ends.

**Buffs** are temporary effects, both positive and negative.

If a change would push an Internal Attribute below 1, the value stops at 1. Undoing the change restores the previous value. For example, STR 3 with a −5 buff becomes 1, then returns to 3 when the buff ends.

## Open items

- Final values for the dodge rate load penalty, running speed, walking speed and attack speed
- Final minimum damage and rounding of final damage
- Genre and combat style
