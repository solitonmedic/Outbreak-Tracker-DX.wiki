# Scenario and Timers

Scenario IDs, difficulty, game state and countdowns.

[Memory Addresses](Memory-Addresses)

Japanese File 2 Elimination uses a separate countdown: divide by 30 for seconds remaining. In the checked Elimination 1 and 2 runs it starts at 54,000 ticks (30 minutes) and equals 54,000 minus the scenario clock. It was zero in the checked Flashback and Showdown runs.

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
| `0x00491230` | u32 | Elimination countdown, 30 ticks per second | DX notes |
| `0x00491248` | u16 | Wild Things countdown | Tracker |
| `0x00491254` | unspecified | Unused legacy Flashback timer constant | Tracker |
| `0x00491256` | u16 | Escape countdown | Tracker |
| `0x004912A0` | u8 | Scenario/clear state | Tracker |
| `0x004912B8` | u32 | Scenario clock, 30 ticks per second | Tracker; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |
| `0x0049135A` | u8 | Current difficulty | Tracker; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
