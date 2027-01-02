# Glossary

| Term | Definition |
| --- | --- |
| Profile | One item that describes a character, such as name or gender |
| Appearance | How a character looks without items: Build, Face, skin colour, Hairstyle, hair colour and beard |
| Body type | Male body or female body, set automatically by gender |
| Build | How wide and strong a body is, at the same height. Male: Standard, Slim, Strong. Female: Standard, Athletic, Attractive |
| Hairstyle | The shape of the hair. Male and female bodies have different ones |
| Face | One of two faces for each body type: Face 1 and Face 2. It can be combined with every Build |
| Background | What a character was as a child or teen, before joining the army. Affects the starting values of the Internal Attributes |
| Apprentice | Background: a student who learns from a master |
| Pickpocket | Background: a child or teen who steals small things |
| Brawler | Background: a street kid who likes to fight |
| Depth | One level of the world, from the Surface down to B21 |
| Character | A person or monster with attributes, skills and items. Characters of the player are not bound to one game |
| Playable | A character that the player controls in a game |
| Non-playable | A character that the player does not control. It can become playable in a Party that has no living playable one |
| Follower | A non-playable member of a Party. It follows the playable character and fights by itself. The player only decides when it uses its skills |
| Party | A group of characters with a stash: at most one living playable character and any number of followers. It stays when members die |
| Stash | The items and gold of a Party. It is the chest in the camp of every game |
| Item | One single thing with its own data. It can change, for example when it is enchanted |
| Heavily Weighted | Carrying more than the Carry capacity. The character can only walk |
| Overweighted | Carrying more than 150% of the Carry capacity. The character cannot move |
| Facing | One of the eight directions a unit can look |
| Skill group | The skills of one unit in the skill bar |
| Main hand | The right hand. Its weapon sets the default way to attack |
| Off hand | The left hand. Can hold a second weapon or a shield |
| Basic attack | A normal attack that costs no MP and hits one target |
| Equipment slot | A part of the body that can wear equipment |
| Layer | One level inside an Equipment slot. An outer Layer covers the inner ones |
| hide_lower_layers | A property of a kind of equipment. It completely hides the inner Layers of the same Equipment slot |
| Animation | One action of a character. The number of frames for each Facing depends on the Animation |
| Attribute | A number that describes a character. Either an Internal Attribute or an External Attribute |
| Internal Attribute | Strength, Intelligence or Dexterity. The player raises them by assigning points |
| External Attribute | An attribute calculated with a formula that can use Internal Attributes, equipment and buffs |
| Strength (STR) | Internal Attribute: the character's physical strength |
| Intelligence (INT) | Internal Attribute: the character's intelligence |
| Dexterity (DEX) | Internal Attribute: the character's dexterity |
| HP (Health Points) | External Attribute: the amount of damage the character can take |
| MP (Magic Points) | External Attribute: the amount of magic available to spend |
| SP (Stamina Points) | External Attribute: the amount of stamina available to spend |
| Physical damage | External Attribute: the physical damage the character deals |
| Magic damage | External Attribute: the magic damage the character deals |
| Attack speed | External Attribute: how many physical attacks the character makes per second |
| Running speed | External Attribute: how fast the character runs |
| Armour | How much an item that protects can still take. It gets lower when the item stops damage. At 0 the item is broken |
| Cutting damage | Physical damage by edges and points, such as swords, axes, arrows and spears |
| Blunt damage | Physical damage by weight, such as hammers. Many weapons deal both |
| Cutting reduction | The share of Cutting damage that an item stops. It has one value for normal hits and a lower one for critical strikes |
| Blunt reduction | The share of Blunt damage that an item stops. It has one value for normal hits and a lower one for critical strikes |
| Armour loss rate | The share of the stopped damage that an item loses as Armour. Every item has one for Cutting and one for Blunt damage |
| Armour-breaking damage | Damage of some weapons that only reduces Armour, never HP |
| Deduction stack | The worn items that cover one Body part, from the outermost to the innermost one. Each one stops a share of what the one before let through. After a block, the shield comes first |
| Block rate | The chance that a shield blocks a hit. The shield is then first in the Deduction stack, and the hit cannot be a critical strike |
| Parry rate | The chance that a weapon in the Off hand parries a hit, which then does no damage. Depends on the weight of the weapon, the Load ratio and DEX |
| Coverage | The list of Body parts that an item protects. It does not depend on the Equipment slot |
| Main Body part | The Body part that an item is made for, such as the chest for a breastplate. Hits on other Body parts in its Coverage cost it less Armour |
| Bleeding | HP that a character loses in every period after a hit that cost HP. Every such hit adds to it |
| Bleeding rate | A weapon property. The share of the HP damage that a hit adds as Bleeding for every period |
| Stunned | A debuff: the next hit that costs HP always causes a Knockdown |
| Knockdown | A debuff: the character falls, lies on the ground and gets up again, and can do nothing until it stands. A critical strike then ignores all armour |
| Knockdown rate | A weapon property. The chance for a Knockdown |
| Poison fog | An area on the ground that adds poison to everybody in it |
| Slowed | A debuff: the character cannot run |
| Immobilised | A debuff: the character cannot move, but can still attack and cast spells |
| Body part | Head, chest, arms or legs. A Basic attack hits one of them |
| Magic resistance | External Attribute: reduces magic. There are two kinds: Energy and Mental resistance |
| Energy resistance | Magic resistance against fire, ice and lightning |
| Poison resistance | Reduces poison, also that of a spell. It works like the Magic resistances. Only potions and food add to it |
| Mental resistance | Magic resistance against spells, curses and miracles |
| Dodge rate | External Attribute: the chance to dodge a physical attack, but not an arrow |
| Hit rate | External Attribute: the chance for a weapon attack to hit |
| Critical strike rate | External Attribute: the chance for a physical attack to be a critical strike |
| Critical strike | A hit that multiplies the damage by the Critical damage of the weapon, and against which items use their lower reductions |
| Critical damage | A weapon property: how many times the damage a critical strike has |
| Carry capacity | External Attribute: the weight the character can carry |
| Passive skill | A skill that works by itself, without being used |
| Buff | A temporary effect on attributes, positive or negative |
| Load ratio | The weight carried divided by the carry capacity |
| Blow | The movement of an attack with a weapon: light or medium with one hand, medium or heavy with two. Weapon weight and STR decide which one |
| Pause | The time in Idle Battle between a blow and the next one. It belongs to the weapon, and attributes make it shorter |
| SP cost | A property of weapons and shields: the SP for one attack or one block. Who has less cannot attack or block |
| Attribute bonus limit | A weapon property for each Internal Attribute. Above it, more of this attribute does not add damage. Heavy weapons have a high limit for STR |
| Weapon weights | How much STR, DEX and INT each add to a weapon's physical damage and attack speed |
