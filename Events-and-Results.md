# Events and Results

Member Data logs, scores and clear bonuses.

[Memory Addresses](Memory-Addresses)

U.S. File 1 Member Data uses linked 24-byte event nodes. The list header points to the newest and oldest entries.

Follow EE pointers and check reciprocal links; event-node addresses are temporary. Timestamps use the [scenario clock](Scenario-and-Timers). Completed-event words are bitsets, with event ID selecting the bit.

A result survivor byte alone does not establish the party survivor count. Japanese File 2 result rank, completion percentage and bonus-failure meanings remain unresolved and are omitted.

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003B84B4` | 4 bytes | Result points | DX notes |
| `0x003B84F4` | 1 byte | No-damage bonus failure flag; 1 means failed | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B84F5` | 1 byte | No-weapon bonus failure flag; 1 means failed | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B84F6` | 1 byte | Survivor result value | DX notes |
| `0x003B84F8` | 4 bytes | Completed-event flags | DX notes |
| `0x003B84FC` | u32 | Completed-event flags, high word; event 33 uses bit 1, event 43 bit 11 | DX notes |
| `0x003B8505` | 1 byte | New best score flag | DX notes |
| `0x003B8506` | 1 byte | New best time flag | DX notes |
| `0x003B8507` | 1 byte | Result rank | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004B9C80` | 2 bytes | Files collected | DX notes |
| `0x0056C810` | structure | Member Data event-list header | DX notes |
| `0x00814C68` | structure | Member Data message templates | DX notes |
| `event header +0x8` | u32 EE pointer | Newest Member Data event node | DX notes |
| `event header +0x10` | u32 EE pointer | Oldest Member Data event node | DX notes |
| `event node +0x0` | 4 bytes | Previous event node | DX notes |
| `event node +0x4` | 4 bytes | Next event node | DX notes |
| `event node +0x8` | 4 bytes | Event timestamp in game ticks | DX notes |
| `event node +0xC` | 2 bytes | Event value | DX notes |
| `event node +0xE` | 2 bytes | Event type | DX notes |
| `event node +0x10` | 2 bytes | Event room ID | DX notes |
| `event node +0x12` | 2 bytes | Event item ID | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0038ADD4` | u32 | Result points | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |
| `0x00491188` | u8 × 4; stride 2 | Four coin counters; the tracker displays their sum | Tracker |
| `0x00491268` | u8 | Zombie kill count; legacy Pass4 reads two bytes from this address | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
