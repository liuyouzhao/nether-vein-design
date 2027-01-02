# Combat

Rules of a fight that do not belong to one item or one skill. How a hit is
calculated is in [Armour](../items_and_equipment/armour/armour.md#order-of-an-attack).
Names like `bleedingPeriodSeconds` are constants of the whole game. All
[constants](#constants) are in one table. Men and women each have a set of their
own, and the two are never mixed.

## Time of an attack

The Animation of an attack always plays at the same speed, so that it never
looks jerky. A weapon is fast or slow in two ways:

- **Blow:** light, medium or heavy. They have different lengths.
- **Pause:** the character stands in Idle Battle after the blow, for
  `shortestAttackPauseSeconds` to `longestAttackPauseSeconds`.

```text
Time between two attacks = length of the blow / attackAnimationSpeed + pause
Pause = pause of the weapon * (1 - attribute bonus to speed), rounded to attackPauseStepSeconds
```

The attribute bonus to speed has a limit for each Internal Attribute, like the
one for damage. The limits of a weapon are 100% together, and with STR and DEX at
180 every weapon has the shortest pause. A large hammer is still slower than a
dagger, because its blow is longer.

The weight of the weapon and the Strength of the character decide the blow. A
strong character uses the faster one:

```text
Strong enough = STR >= weight of the weapon / weaponWeightHandledPerStrength
```

| Weapon | Strong enough | Not strong enough |
| --- | --- | --- |
| One hand | Light, 0.50 s | Medium, 0.87 s |
| Two hands | Medium, 1.23 s | Heavy, 1.77 s |

A one-handed weapon never has a heavy blow, not even in the hands of a weak
character: a small weapon must not look like a large hammer. A bow has its own
Animation and only one length.

The fastest attack with one weapon is a light blow with the shortest pause: one
every 0.75 s. The damage comes when the weapon hits, not when the blow begins.

### Being hit

Hurt and Shield Block must look different at once. Hurt takes 0.6 s, and the body
stays longest in the frame where it is thrown back. Shield Block takes 0.17 s, and
the body does not shake. Neither changes the time between two attacks. These are
trial values.

### Being attacked during an own attack

- A hit does not stop an attack. Only a Knockdown does.
- Any hit in melee stops a spell that the character is casting.
- A character can dodge, parry and block while it attacks, with the same chances.
- The picture then shows the defence and not the attack: Dodge first, and then
  parry or block. The attack goes on behind it, and its damage comes at the same
  time as without it.

### Attacks from behind

- Nobody can block or parry an attack from behind, but it can still miss, and the
  target can dodge it.
- Every melee hit from behind is a critical strike and ignores all armour. Arrows
  use the normal Critical strike rate, and armour stops them as usual.
- Hurt does not turn the target round. But when the hit causes a Knockdown, the
  target first turns to the attacker at once and then falls, so that it falls away
  from the attacker. Death does not turn it, because it falls forward. Until it stands, hits from this side are not from behind.

This is the chance of thieves and rangers: a skill holds a warrior in place, and
they get behind it.

### Reach

An attack only hits when the target is still in reach at the moment when the
weapon lands. At this moment the reach is a little longer, by `extraReachAtHit`,
so one step is not enough to get away. A target that has run further is missed.

### Running away

- A hit that plays Hurt stops a running character until Hurt ends. So who lands a
  blow on a fleeing target can catch up, and who misses falls behind.
- Running costs SP, `runningSpPerSecond`, for the hunter and the target alike.
  Without SP, a character can only walk.
- Running speed depends on STR, DEX and the Load ratio. A warrior in heavy armour
  does not catch a thief in light armour, and needs a bow, a Slowed target or
  friends. A swordsman does catch a mage, who has few STR and DEX.

### Without a weapon

A character without a weapon kicks. A kick has a little Blunt damage and a low SP
cost, and footwear can make it stronger. It uses the Kicking Animation.

### Bow and quiver

Arrows are not counted. The bow and the quiver decide the damage together: the
Cutting damage, the critical bonus and the Bleeding rate of both are added. So
different kinds of quivers make different arrows.

### Two weapons

A character with a weapon in each hand attacks with both hands in turn, and the
Main hand begins. After every blow, the pause of the weapon that has just been
used is divided by `twoWeaponsPauseDivisor`. Then the other hand attacks:

```text
Pause with two weapons = pause after the attribute bonus and the shortest pause / twoWeaponsPauseDivisor
```

Each hand uses the damage, blow, pause and SP cost of its own weapon. With light
blows and the shortest pause this is one attack every 0.56 s.

## SP of an attack

- Every weapon has its own SP cost for one attack. Heavy weapons cost more.
- A character with fewer SP than this cannot attack with the weapon. It has to
  wait until enough SP have come back.
- SP have no effect on the speed of an attack.
- SP come back with `spRecoveredPerSecond`, and HP with `hpRecoveredPerSecond`.

For example, a character has 100 SP and a hammer that costs 10. After 10 attacks
it has to wait.

## Parry rate

```text
Parry rate from DEX = parryRateAtDexterity10 + (parryRateAtDexterity180 - parryRateAtDexterity10) * (DEX - 10) / 170
Parry rate = Parry rate from DEX * (1 - weight of the weapon * shareOfParryRateLostPerWeaponWeight) * (1 - Load ratio * shareOfParryRateLostAtFullLoad)
```

It is never below 0. Strength helps too: it raises the Carry capacity, and so the
Load ratio gets smaller. Only a weapon in the Off hand can parry. Daggers cannot
parry, but short swords can.

### Balance of dodge and parry

A thief has few HP, and one hard blow can knock it down. So it must avoid most
attacks. Dodge and parry are rolled one after the other. Together they stop at most
70% of the attacks that do not miss: with DEX 180, no load and a light weapon in the
Off hand.

Nobody can be a nimble thief in heavy armour. Load takes the Dodge rate away very
quickly, and nothing is left at `loadWithoutDodge`. The Parry rate suffers too, but
less.

A character gets about 180 points in the whole game, so nobody has both much
Dexterity and much Strength. With STR 100, DEX cannot be much above 90. A thief with
DEX 180 has almost no Strength. Cloth and leather are so light that it can still
wear them, and dodge and parry then stop about 60%.

## Block rate

Every shield has its own Block rate. Two shields of the same kind can have
different ones. Strength and Dexterity add to it, with weights and limits of the
shield, like the damage of a weapon:

```text
Block rate = Block rate of the shield + min(STR * weight, limit) + min(DEX * weight, limit)
```

A large shield gains more from Strength, and a small one more from Dexterity. The
Load ratio does not change the Block rate.

### SP of a block

Every shield has its own SP cost for one block. Strength makes it lower. At STR
180, a block costs 90% less:

```text
SP for a block = SP cost of the shield * max(0, 1 - STR * blockSpCostSavedPerStrength)
```

- The Block rate is rolled first. Then the character pays the SP.
- With fewer SP than this, the character does not block, and loses no SP for it.
  The attack goes on like any other hit, and can be a critical strike.
- Blunt damage costs SP [as always](#effects-of-blunt-damage), after the cost of
  the block. So heavy hammers soon tire out a character with a shield.

## Bleeding

Every weapon has a Bleeding rate. Large hammers have 0.

```text
Bleeding added by a hit = HP damage of the hit * Bleeding rate of the weapon
```

- A character loses its Bleeding as HP once in every `bleedingPeriodSeconds`.
- Only HP damage counts, and not what the armour stopped.
- Every hit that reaches HP adds its own Bleeding.
- Bleeding up to maximum HP * `bleedingStopsByItselfHpShare` in every period ends
  after `bleedingStopsByItselfSeconds`. Above it, Bleeding never ends without
  help.
- Some healing spells and some items, such as blood potions, reduce Bleeding or
  stop it.

For example, 200 HP damage with a Bleeding rate of 2% costs 4 HP in every
period. A second hit like this makes it 8.

## Effects of Blunt damage

All Blunt damage costs SP, also when armour stops it. The player does not see
this number.

```text
SP lost = Blunt damage before the armour * staminaLossPerBluntDamage
```

A hit with Blunt damage can also have an effect, which depends on the Body part:

| Body part | Effect |
| --- | --- |
| Head | Stunned or Knockdown |
| Chest | Knockdown |
| Legs | Slowed |
| Arms | None |

| Effect | Meaning |
| --- | --- |
| Stunned | The next hit that costs HP always causes a Knockdown. This ends Stunned |
| Knockdown | The character falls, lies on the ground and gets up again. It can do nothing until it stands |
| Slowed | The character cannot run for `slowedSeconds` |

### Chance

Not every hit has an effect. The more HP it costs, the higher the chance, so an
enemy with much HP does not fall easily:

```text
Knockdown chance = Knockdown rate of the weapon * (Blunt HP damage / maximum HP) * knockdownChancePerHpShare
Stunned chance   = the same with stunnedChancePerHpShare
Slowed chance    = the same with slowedChancePerHpShare
```

Some hits always work:

- A critical strike with Blunt damage on the head always causes Stunned, if the
  Knockdown rate of the weapon is above 0. Bows, rapiers and daggers have 0, so
  they never stun.
- A hit that costs HP always causes a Knockdown when the target is Stunned.
- A single hit that costs more than `certainKnockdownHpShare` of the maximum HP
  always causes a Knockdown.

## Knockdown

During a Knockdown a character cannot dodge, parry or block, and a critical
strike ignores all its armour. Attacks can still miss as usual. It cannot get
another Knockdown before it has stood up completely.

A hit while the character is getting up plays Hurt at once. This changes only the
picture: the time to get up goes on, and until it ends the character still counts
as being in a Knockdown.

A Knockdown is a great danger, but not certain death. The character can still be
healed, and some buffs, items and skills can save it. Nobody can help it up.

It has three phases:

| Phase | Time |
| --- | --- |
| Falling | `knockdownFallSeconds`, always the same |
| Lying on the ground | Depends on the HP that the hit cost, see below |
| Getting up | Depends on the Load ratio, see below |

| HP damage of the hit, as a share of the maximum HP | Time on the ground |
| --- | ---: |
| Up to 10% | 0.5 s |
| More than 10% | 1.5 s |
| More than 20% | 2.5 s |
| More than 30% | 4 s |
| More than 40% | 5.5 s |
| More than 50% | 7 s, the longest |

```text
Time to get up = getUpFastestSeconds + (getUpSlowestSeconds - getUpFastestSeconds) * clamp(Load ratio, 0, 1) ^ getUpLoadCurveExponent
```

## Passive skills and buffs in an attack

Every attack goes through two lists of passive skills and buffs, one of the target
and one of the attacker:

```text
Hit rate -> list of the target -> dodge -> parry or block -> list of the attacker -> critical strike -> armour -> HP
```

- A list is worked through in its order, and the effects add up.
- Each entry can have a chance, and a cooldown until it can work again. A passive
  skill is always in the list, and a buff only until its time is over.
- Both lists also work for arrows, for attacks from behind and during a Knockdown,
  unless a skill says otherwise.
- The list of the attacker works even after a dodge, a parry or a block.

An entry can do one of these things:

| Effect | Example |
| --- | --- |
| Avoid the hit. The attack ends at once, and the attacker's list does not work | A chance that the hit does nothing |
| Change a chance of this attack | More Dodge rate |
| Change the damage, before the armour | Less damage for a target with few HP |
| Break the defence | An attack that hits through a dodge, a parry or a block, and does more damage |
| Wait for the HP | A deadly hit leaves 1 HP |

More Dodge rate from this list counts on top of `highestDodgeRate`. It does not help
against arrows, when Immobilised or during a Knockdown, because there is no dodge
then.

## Poison

- Poison on a weapon only works when the hit costs HP, and its strength depends
  on this damage.
- Poison is one debuff, whether it comes from a weapon, a spell or an area.
- Poison fog is an area on the ground. Once in every `poisonFogPeriodSeconds` it
  gives the poison to everybody in it, or starts its time again. It costs no HP
  by itself, and armour does not help. Who leaves the area keeps the poison
  until it ends.
- Poison fog comes from poison spells, from thrown jars with poisonous smoke, and
  from places such as the Sunken Marsh.

## Buffs and debuffs on one character

- A character has each kind of buff or debuff only once. Different kinds work at
  the same time.
- The same kind again starts its time again. If the two are not equally strong,
  because of their level, equipment or attributes, the stronger one stays.
- Bleeding is one debuff too, but every hit adds to its amount.

## Sleep and Immobilised

- A sleeping character always wakes up when it is hit, whatever put it to sleep.
  It cannot dodge, but an attack can still miss, and then it sleeps on.
- Debuffs, also Bleeding and poison, never wake it up.
- An Immobilised character cannot move or dodge. It can still attack, cast spells,
  and parry or block attacks from the front.

## Damage numbers

A hit shows only one number, so that the picture stays clear. It has one of two
colours:

- HP damage, when attacks like this one would make the target lose HP for good
- Damage to armour in all other cases

```text
Predicted HP damage per second = HP damage of this hit / Time between two attacks of the attacker
Show HP damage when Predicted HP damage per second > HP that the target recovers per second
```

When no armour was damaged, the number is always HP damage.

So a hit never shows 0.

Bleeding and poison show no numbers. Enemies only show an effect in the picture.
The player's own characters show the effect and an icon of the debuff.

## Constants

Men and women have the same first values. They can differ later.

| Name | Meaning | First value |
| --- | --- | --- |
| `hitRateWithoutDexterity` | Hit rate at DEX 0 | 0.5 |
| `hitRatePerDexterity` | Hit rate for each point of DEX. DEX 180 gives 100% | 0.5 / 180 |
| `hpWithoutStrength` | The HP that every character has | 360 |
| `hpPerStrength` | HP for each point of STR | 3 |
| `attackAnimationSpeed` | Speed of the attack Animations. 1 is the length in the paper doll viewer with speed 1 | 0.5 |
| `weaponWeightHandledPerStrength` | Weight of a weapon that one point of STR can handle with the faster blow | 0.5 |
| `longestAttackPauseSeconds` | The longest pause after a blow | 2.5 |
| `shortestAttackPauseSeconds` | The shortest pause after a blow, before it is divided for two weapons | 0.25 |
| `twoWeaponsPauseDivisor` | The pause is divided by this when the character has a weapon in each hand | 4 |
| `attackPauseStepSeconds` | Pauses are a multiple of this | 0.25 |
| `heavilyWeightedHighestDodgeAndParryRate` | The highest Dodge rate and Parry rate of a Heavily Weighted character | 0.025 |
| `dodgeRateAtDexterity10` | Dodge rate at DEX 10, without load | 0.04 |
| `dodgeRateAtDexterity180` | Dodge rate at DEX 180, without load | 0.47 |
| `highestDodgeRate` | The highest Dodge rate, also with equipment and buffs | 0.47 |
| `parryRateAtDexterity10` | Parry rate at DEX 10, without load and weapon weight | 0.02 |
| `parryRateAtDexterity180` | Parry rate at DEX 180, without load and weapon weight | 0.47 |
| `shareOfParryRateLostPerWeaponWeight` | The share of the Parry rate lost for each point of weight of the weapon that parries | 0.01 |
| `extraReachAtHit` | How much longer the reach is when the weapon lands | Not decided |
| `runningSpPerSecond` | SP that running costs in one second | Not decided |
| `hpRecoveredPerSecond` | HP that come back in one second | 2 |
| `spRecoveredPerSecond` | SP that come back in one second | 4 |
| `loadWithoutDodge` | The Load ratio at which the Dodge rate is 0 | 0.5 |
| `dodgeLoadCurveExponent` | The form of the curve on the way there. 1 is a straight line, and with more the first part of the load matters less | 2 |
| `shareOfParryRateLostAtFullLoad` | The share of its own Parry rate that a character loses at a Load ratio of 100%. Half the load takes half of this | 0.9 |
| `blockSpCostSavedPerStrength` | The share of the SP for a block that each point of STR saves | 0.005 |
| `armourLossOutsideMainBodyPart` | The share of the Armour loss that an item has when the hit is not on its Main Body part | 0.5 |
| `bleedingPeriodSeconds` | Time between two losses of HP by Bleeding | 1 |
| `bleedingStopsByItselfHpShare` | The most Bleeding for each period that still ends by itself, as a share of the maximum HP | 0.01 |
| `bleedingStopsByItselfSeconds` | How long after the last hit that caused Bleeding it then ends | 3 |
| `staminaLossPerBluntDamage` | SP lost for each point of Blunt damage | Not decided |
| `knockdownChancePerHpShare` | Factor in the chance of a Knockdown | Not decided |
| `stunnedChancePerHpShare` | Factor in the chance of Stunned | Not decided |
| `slowedChancePerHpShare` | Factor in the chance of Slowed | Not decided |
| `certainKnockdownHpShare` | Share of the maximum HP. One hit that costs more always causes a Knockdown | 0.5 |
| `stunnedSeconds` | How long Stunned lasts | Not decided |
| `slowedSeconds` | How long Slowed lasts | Not decided |
| `knockdownFallSeconds` | Time of falling | 0.6 |
| `getUpFastestSeconds` | Time to get up without any load | 0.5 |
| `getUpSlowestSeconds` | Time to get up with a full load or more | 1.5 |
| `getUpLoadCurveExponent` | The form of the curve between the two. 1 is a straight line | Not decided |
| `poisonFogPeriodSeconds` | Time between two times that poison fog adds poison | 1 |

## Skill ideas

- Rangers and thieves are not made to stand next to a warrior and trade blows.
  They need passive skills that save their life, and skills to get away, such as
  turning round and moving very fast for a moment. This needs no new Animation:
  Running is enough.

## To do

Not now, but when the whole combat system has been discussed:

- Make an Animation for lying on the ground (4 frames, small movements). It plays
  in a loop between Falldown and Get Up.

## Open items

- The real passive skills and buffs. The demo only has some for tests
- How strong poison is and how long it lasts
- All values that are not decided
