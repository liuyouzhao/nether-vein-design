# Armour

Every piece of armour and clothing protects the parts of the body that it
covers. It loses Armour when it does, and it breaks when nothing is left.
All numbers here are examples, not final values.

## Values of an item

Every item that protects has its own values. They are the main difference
between one kind of armour and another.

| Value | Meaning | Example: a plate |
| --- | --- | --- |
| Armour | How much the item can still take | 1400 |
| Cutting reduction, normal hit | Share of the Cutting damage that it stops | 75% |
| Blunt reduction, normal hit | Share of the Blunt damage that it stops | 35% |
| Cutting and Blunt reduction, critical strike | The same for a critical strike. Always lower than for a normal hit | Not decided |
| Armour loss rate, cutting | Share of the stopped Cutting damage that it loses as Armour | 25% |
| Armour loss rate, blunt | Share of the stopped Blunt damage that it loses as Armour | 100% |
| Coverage | A list of the Body parts that it covers. Empty when it does not protect | [chest, arms] |

An item has one Armour value for all Body parts that it covers. Only hits on its
[Main Body part](#main-body-part) cost it the full Armour.

Cloth, such as a shirt or a coat, stops a little Cutting damage, for
example 9%. It stops almost no Blunt damage: 0%, or 1–2% for some coats.

## Coverage

Coverage belongs to each single kind of equipment. It has nothing to do with
the Equipment slot: a breastplate with a skirt is worn on the torso, but it
covers the legs too. The pictures of a character (the paper doll) and the
Deduction stack do not depend on each other.

An item covers a Body part or not, with nothing in between. Short sleeves do
not cover the arms, and short gauntlets do.

| Kind | Coverage |
| --- | --- |
| Mask, headgear | [head] |
| Gauntlets | [arms] |
| Shirt, dress, mail, plate, coat | Different for each one. Always with the chest, and with arms and legs when it is that long |
| Leg plate, leg mail, trousers, stockings | [legs] |
| Shield | [head, chest, arms, legs], but only after a block |
| Cloak, robe, backpack | [] |
| Necklace, belt, things at the waist, decoration of headgear | [] |
| Footwear: shoes, boots, greaves | [] |

What has an empty list has no Armour and never breaks. Cloaks and robes are the
last pride of a character. When all armour and clothes are destroyed, only the
cloak, the shoes, the belt and the jewellery are left, and in the end the cloak
covers the dead body.

Footwear is useful in other ways. It can weaken traps, reduce effects that slow
the character down, and add damage to a kick.

## Body parts

There are four: head, chest, arms and legs. An item can cover more than one.
A sleeveless shirt covers the chest and the legs, but not the arms.

Every Basic attack, also with a bow, hits one random Body part. Men are hit
more often on the chest, and women more often on the legs. The chances belong
to the combat system and are not decided. A skill can choose the Body part, for
example one that always hits the legs.

## Deduction stack

Every Body part has its own Deduction stack: all worn items with this Body part
in their Coverage, from the outermost to the innermost one. They work one after
another:

1. The item stops its share of the damage that reaches it.
2. It loses Armour: the stopped damage, multiplied by its Armour loss rate. It
   loses less when this is not its [Main Body part](#main-body-part).
3. The rest of the damage goes to the next item.
4. What is left after the last item reduces HP.

### Order

All kinds of equipment have one order, from the outermost to the innermost:

Mask, headgear, gauntlets, plate or coat, mail, shirt or dress, leg plate, leg
mail, trousers, stockings.

For example, a cut hits the legs of a character with a breastplate with a skirt,
a shirt and plate leggings. The stack of the legs is: breastplate, shirt, plate
leggings.

### Main Body part

Every item that protects is made for one Body part, its Main Body part. When a
hit lands on another Body part that the item covers, it stops the same damage,
but it loses only a share of the Armour:

```text
Armour lost = stopped damage * Armour loss rate * armourLossOutsideMainBodyPart
```

So hits on the arms alone do not soon destroy a whole breastplate. The first value
of this [constant](../../combat/combat.md#constants) is 0.5.

| Kind | Main Body part | Other Body parts that it can cover |
| --- | --- | --- |
| Mask, headgear | Head | None |
| Gauntlets | Arms | None |
| Plate, coat, mail, shirt, dress | Chest | Arms, legs |
| Leg plate, leg mail, trousers, stockings | Legs | None |
| Shield | None. It always loses the full Armour | All, after a block |

Armour-breaking damage follows the same rule: 100 of it costs a breastplate 50
Armour when it hits the arms.

### When an item breaks

The Armour that is left limits how much damage an item can stop. The limit gets
lower with every hit:

```text
Most damage that it can stop = Armour left / Armour loss rate
```

Outside the Main Body part, the smaller loss counts here too.

If a hit would cost more Armour than is left, the item stops only as much as it
can pay for, and breaks. All other damage goes on to the next item in the same
hit.

For example, the plate above has 10 Armour left, and 200 Cutting damage hits
it. With more Armour it would stop 150. Now it can stop only 10 / 25% = 40. It
breaks, and the next item gets 160.

### Block

A shield in the Off hand can block. This happens by chance, with the
[Block rate](../../combat/combat.md#block-rate) of the shield. The player does not press a key for it.

A block protects the whole body. The shield is then the first item in the
Deduction stack, whichever Body part is hit. It follows the same rules: it has
its own reductions and its own Armour, and it can break. Every block
[costs SP](../../combat/combat.md#sp-of-a-block). Without enough SP there is no
block.

### Parry

The Off hand decides the defence:

| Off hand | What it gives |
| --- | --- |
| Weapon | Can parry, and attacks in turn with the Main hand |
| Shield | Can block |
| Other items | No block and no parry, but the character can cast the spells that need the item |

Only a weapon in the Off hand can parry, also by chance. A weapon in the Main hand
and a two-handed weapon never parry. A parry is like a dodge: the hit does no
damage at all. The weapon is not an item of the Deduction stack, has
no Armour and does not break.

Daggers cannot parry. The [Parry rate](../../combat/combat.md#parry-rate) depends on the weight of the weapon (a heavy one parries less often), the Load ratio of the
character and its Dexterity.

### Example: one item

An axe with 200 Cutting damage and 100 Blunt damage hits the plate above.

| Damage | Stopped | Reaches HP | Armour lost |
| --- | ---: | ---: | ---: |
| Cutting 200 | 75% = 150 | 50 | 150 × 25% = 37.5 |
| Blunt 100 | 35% = 35 | 65 | 35 × 100% = 35 |
| Total | 185 | 115 | 72.5 |

### Example: three Layers

200 Cutting damage hits a plate (75%), mail (50%) and a shirt (9%).

| Item | Reaches it | Stopped | Goes on |
| --- | ---: | ---: | ---: |
| Plate | 200 | 150 | 50 |
| Mail | 50 | 25 | 25 |
| Shirt | 25 | 2.25 | 22.75 |

## Order of an attack

1. Hit rate: the attack can miss.
2. The [passive skills and buffs](../../combat/combat.md#passive-skills-and-buffs-in-an-attack)
   of the target.
3. Dodge rate: the target can dodge, but not an arrow.
4. Body part.
5. Without a dodge: block with a shield, or parry with a weapon, but not an arrow.
6. The passive skills and buffs of the attacker. They can break a dodge, a parry or a
   block. If they do not, a dodge or a parry ends the attack here. A blocked hit
   cannot be a critical strike.
7. Without a block, Critical strike rate.
   [From behind](../../combat/combat.md#attacks-from-behind) there is no block and no
   parry, and every melee hit is a critical strike that ignores all armour.
8. Deduction stack.
9. HP.

## Critical strike

A critical strike does two things:

- The Cutting and Blunt damage of the weapon is multiplied by its Critical damage.
  Every weapon has its own value. Daggers have the highest one, for example 4, and
  large hammers have 1. Armour-breaking damage is not multiplied.
- Every item in the Deduction stack uses its reductions for critical strikes
  instead of the normal ones.

So a dagger is weak in an open fight, but deadly from
[behind](../../combat/combat.md#attacks-from-behind), where every melee hit is a
critical strike. Daggers add little to the Critical strike rate, so that they are
not as strong from the front.

During a Knockdown, a critical strike ignores all armour. So does every melee hit
from behind. The ignored items lose no Armour.

## Armour-breaking damage

Some weapons also deal Armour-breaking damage. All of it goes to Armour, and
it never reduces HP, even when the target has no Armour at all. It hits the
outermost item on the hit Body part first. When that one is broken, it goes to
the next one in the same hit. It works after the Cutting and Blunt damage of
the hit.

## Damage of weapons

Every weapon has two damage ranges: one for Cutting damage and one for Blunt
damage. [Internal Attributes](../../character/attributes_and_profiling/attributes/attributes.md#formulas)
make both larger, up to a limit of the weapon.

- Most weapons deal both. Broad swords, two-handed swords and axes have some
  Blunt damage too.
- Large hammers deal much Blunt damage and almost no Cutting damage, and they
  cause no bleeding. They are heavier and slower.
- Blunt damage is the answer to heavy armour. Heavy weapons are weaker against
  characters in light armour, because these dodge and parry more often: a low
  Load ratio does not reduce their chances.
- Bleeding and the effects of Blunt damage are in [Combat](../../combat/combat.md).

## Bows and thrusts

Arrows, spears and rapiers deal Cutting damage.

- Nobody can dodge or parry an arrow. Only a shield can stop it, and only from the
  front. This is the
  strength of the bow.
- Arrows deal almost no Blunt damage, and never Armour-breaking damage.
- Against heavy armour, an archer needs critical strikes, many arrows or an
  enchanted weapon.

## What is strong against what

There are no classes, but three ways to fight beat each other:

- Magic beats heavy armour, because Armour does not stop it.
- Bows beat users of magic, who wear cloth and cannot dodge arrows.
- Heavy armour beats bows.

## Magic

Armour does not reduce magic damage and is not reduced by it. Against magic
there is [Magic resistance](../magic_resistance/magic_resistance.md).

## How fast items break

Losing Armour is mostly a matter of many fights, and the blacksmith repairs it.
In one single fight, an item usually only breaks for two reasons: the enemy has
Armour-breaking damage, or the character is healed by magic. Healing brings HP
back, but never Armour.

## Broken items

- An item with no Armour left is broken. The character takes it off at once,
  and it goes to the inventory.
- A blacksmith can repair it for gold. Every repair lowers its maximum Armour.
- With a special item, the blacksmith restores the maximum Armour completely.

## Open items

- The Coverage of every item
- How much a repair costs and how much maximum Armour it takes
- All numbers
