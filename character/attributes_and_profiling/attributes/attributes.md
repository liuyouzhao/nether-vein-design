# Attributes

Attributes are numbers that describe the [character](../../).
There are two groups:

- **Internal Attributes**: Strength, Intelligence and Agility
- **External Attributes**: calculated with formulas that can use Internal Attributes, equipment and buffs

There are no roles or classes.

## Internal Attributes

| Attribute | Abbreviation | Definition |
| --- | --- | --- |
| Strength | STR | The character's physical strength. Increases physical damage. |
| Intelligence | INT | The character's intelligence. Increases MP and magic damage. |
| Agility | AGI | The character's agility. Increases running speed and attack speed. |

## External Attributes

| Attribute | Definition |
| --- | --- |
| HP | The amount of damage the character can take. |
| MP | The amount of magic available to spend. |
| Physical damage | The physical damage the character deals. |
| Magic damage | The magic damage the character deals. |
| Attack speed | How fast the character makes physical attacks. |
| Running speed | How fast the character runs. |
| Armour | Reduces physical damage taken. |
| Magic resistance | Reduces magic damage taken. |
| Critical strike | The chance for an attack to be a critical strike, as a percentage (25 means 25%). |

## Value rules

- All values are integers. Formula results are rounded down.
- Internal Attributes have a minimum of 1 and no maximum.
- External Attributes have no minimum or maximum.

## What sets and changes values

- **Character background** determines the starting values of Internal Attributes. This is part of Profiling.
- **Character progression**: the player assigns points to Internal Attributes.
- **[Items & equipment](../../../items_and_equipment/)** and **buffs** can change Internal and External Attributes directly. The change is undone when the item is removed or the buff ends.

**Buffs** are temporary effects, both positive and negative.

If a change would push an Internal Attribute below 1, the value stops at 1. Undoing the change restores the previous value. For example, STR 3 with a −5 buff becomes 1, then returns to 3 when the buff ends.

## Open items

- Formulas for External Attributes, to be designed later in a separate `formulas.md`
- How equipment and buffs change External Attributes directly
- What happens at 0 HP
- Whether critical strikes apply to physical attacks, magic attacks or both
- Whether the character can walk as well as run
- Glossary location
- Genre and combat style
