# Profiles

The player chooses the profiles when creating a character. They never change.
The name is typed in. All other choices are enums.

| Profile | Input | Values |
| --- | --- | --- |
| Name | Text | - |
| Gender | Enum | Male, Female |
| Body type | Set automatically by gender | Male body, Female body |
| Background | Enum | See below |

## Appearance

The appearance is how a character looks without items. The player also
chooses it when creating a character. Every choice is an enum.

| Part | Can change later | Values |
| --- | --- | --- |
| Build | No | Male: Standard, Slim, Strong. Female: Standard, Athletic, Attractive |
| Face | No | Face 1, Face 2 |
| Skin colour | No | Pale, Fair, Light, Olive, Tan, Brown, Dark Brown, Deep |
| Hairstyle | Yes | Male: Short, Medium, Long. Female: Long, Ponytail, Bob, Hime Cut, Short. Both: None |
| Hair colour | Yes | Black, Dark Brown, Brown, Auburn, Red, Blond, Grey, White |
| Beard | Yes | Only for men: Full Beard, Stubble, Side Whiskers, None |

How a character changes the last three in the game is not decided.

## Backgrounds

A background is what the character was as a child or teen, before joining
the army. Each character has exactly one. More can be added later.

| Background | Description |
| --- | --- |
| Farmer | Grew up on a farm, raising crops and animals |
| Miner | Grew up in a mining town and is used to dark, narrow tunnels |
| Apprentice | A student who learns from a master |
| Pickpocket | Steals small things |
| Brawler | Grew up on the street and likes to fight |

A background only affects the starting values of the Internal Attributes.
The Build will affect them too. Neither effect is decided.
