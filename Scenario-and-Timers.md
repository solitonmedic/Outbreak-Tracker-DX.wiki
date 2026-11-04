# Scenario and Timers

Scenario IDs, difficulty, game state and countdowns.

[Memory Addresses](Memory-Addresses)

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003065AA` | u16 | Current scenario ID | Tracker / DX notes |
| `0x0048BF60` | u8 | Scenario/clear state | Tracker / DX notes |
| `0x0048BF78` | u32 | Scenario clock, 30 ticks per second | Tracker / DX notes |
| `0x0048C01A` | u8 | Current difficulty | Tracker / DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003243DA` | 2 bytes | Current scenario ID | DX notes |
| `0x004BADD0` | 1 byte | Scenario/clear state | DX notes |
| `0x004BADE8` | 4 bytes | Scenario clock, 30 ticks per second | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004BAE8A` | 1 byte | Current difficulty | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003137BA` | u16 | Current scenario ID | Tracker |
| `0x00491248` | u16 | Wild Things countdown | Tracker |
| `0x00491254` | unspecified | Unused legacy Flashback timer constant | Tracker |
| `0x00491256` | u16 | Escape countdown | Tracker |
| `0x004912A0` | u8 | Scenario/clear state | Tracker |
| `0x004912B8` | u32 | Scenario clock, 30 ticks per second | Tracker; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |
| `0x0049135A` | u8 | Current difficulty | Tracker; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
