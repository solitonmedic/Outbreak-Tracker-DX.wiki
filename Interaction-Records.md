# Interaction Records

Room interaction areas and lock-pick counters.

[Memory Addresses](Memory-Addresses)

Each room rebuilds a 64-record table. Record slots can refer to different objects after a room load. The opening 32 bytes contain four signed X/Z corner pairs; use their bounding box because File 2 corner order can vary. SP-specific fields are on [SP Items](SP-Items).

Match the last-player pointer to a [player base](Players) and check proximity before reading a lock counter. Every pick attempt starts at 200 and unlocks at zero or below; cancelling and restarting resets progress. A stale positive value alone does not prove an active pick.

Door-counter changes were seen in Japanese File 1 and File 2 user runs. Container-counter meaning comes from disc code. The U.S. layout was checked in saved Ver2.162 runs, but a U.S. pick has not been observed.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003B5D84` | 64 records; stride 0xC4 | Room interaction table | DX notes |
| `interaction record +0x34` | u32 EE pointer | Last player to use this record | DX notes |
| `interaction record +0x60` | i16 | Container lock-pick counter | DX notes |
| `interaction record +0x64` | i16 | Door lock-pick counter | DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003E4BE4` | 64 records; stride 0xC4 | Room interaction table | DX notes |
| `interaction record +0x34` | u32 EE pointer | Last player to use this record | DX notes |
| `interaction record +0x60` | i16 | Container lock-pick counter | DX notes |
| `interaction record +0x64` | i16 | Door lock-pick counter | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003BA100` | 64 records; stride 0xC0 | Room interaction table | DX notes |
| `interaction record +0x34` | u32 EE pointer | Last player to use this record | DX notes |
| `interaction record +0x60` | i16 | Container lock-pick counter | DX notes |
| `interaction record +0x64` | i16 | Door lock-pick counter | DX notes |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
