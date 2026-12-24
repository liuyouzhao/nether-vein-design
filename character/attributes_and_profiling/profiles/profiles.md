# Profiles

The player chooses the profiles when creating a character.
The name is typed in. All other choices are enums.

| Profile | Input | Values |
| --- | --- | --- |
| Name | Text | - |
| Gender | Enum | Male, Female |
| Hair style | Enum | Not decided |
| Hair color | Enum | Not decided |
| Body type | Set automatically by gender | Male body, Female body |
| Skin color | Enum | Not decided |
| Background | Enum | See below |

Hair style, hair color, body type and skin color are the body styles.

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

A background affects skills and attributes.

- **Skills:** a newly learned skill starts at 1. If the character's
  background gives a bonus to that skill, it starts at 2 (1 + 1).
- **Attributes:** the effect is not decided.

Which skills and attributes each background affects is not decided.
