# Doors

Door HP and lock flags.

[Memory Addresses](Memory-Addresses)

Door numbers follow the tracker's slots. Doors that share an address appear in the same row. [Interaction Records](Interaction-Records) has lock-pick progress; door HP measures damage separately.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00472F90` | u16 | Door HP | Tracker |
| `0x00472FC0` | u16 | Door 1 HP | Tracker / DX notes |
| `0x00473086` | u16 | Door 2 HP | Tracker |
| `0x004731C0` | u16 | Door 3 HP | Tracker |
| `0x00473232` | u16 | Door 4 HP | Tracker |
| `0x00473504` | u16 | Door 5 HP | Tracker |
| `0x00473652` | u16 | Door 6 HP | Tracker |
| `0x00473712` | u16 | Door 7 HP | Tracker |
| `0x004737D2` | u16 | Door 8 HP | Tracker |
| `0x004739B6` | u16 | Door 9 HP | Tracker |
| `0x00473A40` | u16 | Door 10 HP | Tracker |
| `0x0048AD90` | u16 | Door 3 flags | Tracker |
| `0x0048ADBC` | u16 | Door flags | Tracker |
| `0x0048AFBC` | u16 | Door 1 flags | Tracker / DX notes |
| `0x0048AFEC` | u16 | Door 2 flags | Tracker |
| `0x0048B058` | u16 | Door 4 flags | Tracker |
| `0x0048B10C` | u16 | Door 5 flags | Tracker |
| `0x0048B160` | u16 | Door 6 flags | Tracker |
| `0x0048B190` | u16 | Door 7 flags | Tracker |
| `0x0048B1C0` | u16 | Door 8 flags | Tracker |
| `0x0048B238` | u16 | Door 9 flags | Tracker |
| `0x0048B25C` | u16 | Door 10 flags | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x004A1DF0` | u16 | Door HP | DX notes |
| `0x004A1E20` | u16 | Door 1 HP | DX notes |
| `0x004A1EE6` | u16 | Door 2 HP | DX notes |
| `0x004A2020` | u16 | Door 3 HP | DX notes |
| `0x004A2092` | u16 | Door 4 HP | DX notes |
| `0x004A2364` | u16 | Door 5 HP | DX notes |
| `0x004A24B2` | u16 | Door 6 HP | DX notes |
| `0x004A2572` | u16 | Door 7 HP | DX notes |
| `0x004A2632` | u16 | Door 8 HP | DX notes |
| `0x004A2816` | u16 | Door 9 HP | DX notes |
| `0x004A28A0` | u16 | Door 10 HP | DX notes |
| `0x004B9C00` | u16 | Door 3 flags | DX notes |
| `0x004B9C2C` | u16 | Door flags | DX notes |
| `0x004B9E2C` | u16 | Door 1 flags | DX notes |
| `0x004B9E5C` | u16 | Door 2 flags | DX notes |
| `0x004B9EC8` | u16 | Door 4 flags | DX notes |
| `0x004B9F7C` | u16 | Door 5 flags | DX notes |
| `0x004B9FD0` | u16 | Door 6 flags | DX notes |
| `0x004BA000` | u16 | Door 7 flags | DX notes |
| `0x004BA030` | u16 | Door 8 flags | DX notes |
| `0x004BA0A8` | u16 | Door 9 flags | DX notes |
| `0x004BA0CC` | u16 | Door 10 flags | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00477720` | u16 | Door 2 HP | Tracker |
| `0x00477722` | u16 | Door HP | Tracker |
| `0x00477724` | u16 | Doors 3, 14 HP | Tracker |
| `0x00477726` | u16 | Door 4 HP | Tracker |
| `0x00477762` | u16 | Door 1 HP | Tracker |
| `0x004777A4` | u16 | Door 10 HP | Tracker |
| `0x004777E0` | u16 | Door 6 HP | Tracker |
| `0x004777E4` | u16 | Doors 5, 16 HP | Tracker |
| `0x00477824` | u16 | Doors 7, 15 HP | Tracker |
| `0x004778AA` | u16 | Door 12 HP | Tracker |
| `0x004778AC` | u16 | Door 11 HP | Tracker |
| `0x004778AE` | u16 | Door 9 HP | Tracker |
| `0x004779A0` | u16 | Door 17 HP | Tracker |
| `0x004779E2` | u16 | Door 8 HP | Tracker |
| `0x00477A62` | u16 | Door 18 HP | Tracker |
| `0x00477B00` | u16 | Door 19 HP | Tracker |
| `0x00477B26` | u16 | Door 13 HP | Tracker |
| `0x0048FFF4` | u16 | Door 19 flags | Tracker |
| `0x0049021C` | u16 | Doors 3, 4, 14 flags | Tracker |
| `0x00490228` | u16 | Door 2 flags | Tracker |
| `0x00490234` | u16 | Doors 1, 10 flags | Tracker |
| `0x00490240` | u16 | Doors 5, 6 flags | Tracker |
| `0x00490258` | u16 | Door 7 flags | Tracker |
| `0x0049027C` | u16 | Door 15 flags | Tracker |
| `0x00490294` | u16 | Doors 11, 12, 17 flags | Tracker |
| `0x004902B8` | u16 | Door 8 flags | Tracker |
| `0x004902C4` | u16 | Door 18 flags | Tracker |
| `0x004902E8` | u16 | Door 9 flags | Tracker |
| `0x00490300` | u16 | Doors 13, 16 flags | Tracker |

## Doors Alyssa can pick

HP and lock flags are separate `u16` reads. Shared flag words contain state for more than one door. The two restaurant kitchen entrances and two Break Room entrances retain their tracker door numbers.

### Japanese File 1

| Door | HP address | Lock flags | Credit |
| --- | --- | --- | --- |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): J's Bar → Staircase Between 1F and 2F | `0x00472FC0` | `0x0048AFBC` | Tracker |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): Staff Room → Liquor Room | `0x00473086` | `0x0048AFEC` | Tracker |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): Rooftop → Storage Room | `0x00473232` | `0x0048B058` | Tracker |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): 1F Corridor → 1F Lounge Stairs | `0x00473504` | `0x0048B10C` | Tracker |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 102 → Bathroom | `0x00473652` | `0x0048B160` | Tracker |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 201 → Bathroom | `0x00473712` | `0x0048B190` | Tracker |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 202 → Bathroom | `0x004737D2` | `0x0048B1C0` | Tracker |
| [Decisions, Decisions](https://wiki.obsrv.org/index.php?n=Main.DecisionsDecisions): T-shaped Corridor → Store Room | `0x004739B6` | `0x0048B238` | Tracker |
| [Decisions, Decisions](https://wiki.obsrv.org/index.php?n=Main.DecisionsDecisions): Store Room → Power Room | `0x00473A40` | `0x0048B25C` | Tracker |

### U.S. File 1

| Door | HP address | Lock flags | Credit |
| --- | --- | --- | --- |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): J's Bar → Staircase Between 1F and 2F | `0x004A1E20` | `0x004B9E2C` | Tracker / DX notes |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): Staff Room → Liquor Room | `0x004A1EE6` | `0x004B9E5C` | Tracker / DX notes |
| [Outbreak](https://wiki.obsrv.org/index.php?n=Main.Outbreak): Rooftop → Storage Room | `0x004A2092` | `0x004B9EC8` | Tracker / DX notes |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): 1F Corridor → 1F Lounge Stairs | `0x004A2364` | `0x004B9F7C` | Tracker / DX notes |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 102 → Bathroom | `0x004A24B2` | `0x004B9FD0` | Tracker / DX notes |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 201 → Bathroom | `0x004A2572` | `0x004BA000` | Tracker / DX notes |
| [Hellfire](https://wiki.obsrv.org/index.php?n=Main.Hellfire): Room 202 → Bathroom | `0x004A2632` | `0x004BA030` | Tracker / DX notes |
| [Decisions, Decisions](https://wiki.obsrv.org/index.php?n=Main.DecisionsDecisions): T-shaped Corridor → Store Room | `0x004A2816` | `0x004BA0A8` | Tracker / DX notes |
| [Decisions, Decisions](https://wiki.obsrv.org/index.php?n=Main.DecisionsDecisions): Store Room → Power Room | `0x004A28A0` | `0x004BA0CC` | Tracker / DX notes |

### Japanese File 2

| Door | HP address | Lock flags | Credit |
| --- | --- | --- | --- |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): In Front of Elephant Restaurant → Back Alley | `0x00477762` | `0x00490234` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): Back Alley → Elephant Restaurant | `0x00477720` | `0x00490228` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): Elephant Restaurant kitchen, tracker door 3 | `0x00477724` | `0x0049021C` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): Elephant Restaurant kitchen, tracker door 4 | `0x00477726` | `0x0049021C` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): South Concourse → East Concourse | `0x004777E4` | `0x00490240` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): South Concourse → North Concourse | `0x004777E0` | `0x00490240` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): East Concourse → North Concourse | `0x00477824` | `0x00490258` | Tracker |
| [Wild Things](https://wiki.obsrv.org/index.php?n=Main.WildThings): Elephant Stage → Connecting Passage | `0x004779E2` | `0x004902B8` | Tracker |
| [Underbelly](https://wiki.obsrv.org/index.php?n=Main.Underbelly): East Concourse → Employee Passage | `0x004778AE` | `0x004902E8` | Tracker |
| [Underbelly](https://wiki.obsrv.org/index.php?n=Main.Underbelly): West Concourse → Employee Passage | `0x004777A4` | `0x00490234` | Tracker |
| [Underbelly](https://wiki.obsrv.org/index.php?n=Main.Underbelly): Employee Passage → Break Room, tracker door 11 (right entrance) | `0x004778AC` | `0x00490294` | Tracker |
| [Underbelly](https://wiki.obsrv.org/index.php?n=Main.Underbelly): Employee Passage → Break Room, tracker door 12 (left entrance) | `0x004778AA` | `0x00490294` | Tracker |
| [Flashback](https://wiki.obsrv.org/index.php?n=Main.Flashback): Room 203 → Main Building 2F Hall | `0x00477B26` | `0x00490300` | Tracker |
| [Desperate Times](https://wiki.obsrv.org/index.php?n=Main.DesperateTimes): Main Hall → 1F Lobby | `0x00477724` | `0x0049021C` | Tracker |
| [Desperate Times](https://wiki.obsrv.org/index.php?n=Main.DesperateTimes): East Office → 1F East Hall | `0x00477824` | `0x0049027C` | Tracker |
| [Desperate Times](https://wiki.obsrv.org/index.php?n=Main.DesperateTimes): 1F Lobby → Hallway | `0x004777E4` | `0x00490300` | Tracker |
| [Desperate Times](https://wiki.obsrv.org/index.php?n=Main.DesperateTimes): B1F East Hall → Autopsy Room | `0x004779A0` | `0x00490294` | Tracker |
| [Desperate Times](https://wiki.obsrv.org/index.php?n=Main.DesperateTimes): B1F West Hall → Kennel | `0x00477A62` | `0x004902C4` | Tracker |

Addresses come from the tracker’s [File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h#L141) and [File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h#L171) definitions; U.S. File 1 uses the existing translated profile. Door locations follow the [OBSRV community charts](https://wiki.obsrv.org/index.php?n=Main.Outbreak) and [tracker lockpick hints](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/PlayerCard.lua#L137). The East Office door is an additional tracker hint. [Finder credits](Memory-Addresses#credits).

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
