# nether-vein-design

Game design materials for NetherVein.

## Core design

This is the minimum design. More sub-systems will be attached later.

```
[ ENEMIES ] ──(drops & counters)──┐
     │                            ▼
(populates)              [ ITEMS & EQUIPMENT ]
     │                            │
     │                       (equips to)
     ▼                            ▼
[ DUNGEON ] ◀──(navigates)── [ CHARACTER ] ◀──(Attributes & Profiling)
```

## Folders

| Folder | Design area |
| --- | --- |
| [`enemies/`](enemies/) | Enemies |
| [`items_and_equipment/`](items_and_equipment/) | Items & equipment |
| [`combat/`](combat/) | Combat |
| [`dungeon/`](dungeon/) | Dungeon |
| [`character/`](character/) | Character |
| [`character/attributes_and_profiling/`](character/attributes_and_profiling/) | Character attributes & profiling |
