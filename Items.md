# Items

Pickup records, item types and room item lists.

[Memory Addresses](Memory-Addresses)

See [Inventory](Inventory) for carried items and [Inventory Item IDs](Inventory-Item-IDs) for item names. Pickup records are 60 bytes; their X/Z coordinates were checked against saved runs and the game maps.

The room-window reader scans 32 collision records from `pointer target + 64 − (collision record size × 16)`. Collision records are 196 bytes in File 1 or 192 bytes in File 2. They are separate from pickup records.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BB20` | u8 | Item selector; low byte of a 32-bit running maximum | Tracker / DX notes |
| `0x0023BBA1` | u8 | High byte of the shared item and puzzle generator | Tracker / DX notes |
| `0x0023BD90` | u32 pointer | Loaded-room item and collision list pointer | Tracker / DX notes |
| `0x0039680C` | 60-byte records | Pickup array base | Tracker |
| `0x00716980` | 24 bytes; stride 0x18; scenario-dependent elements | Item definitions for Outbreak and The Hive | DX notes |
| `pickup +0x1` | u8 | Pickup room ID | Tracker |
| `pickup +0x4` | u8 | Item number | Tracker |
| `pickup +0x6` | u16 | Item type ID | Tracker |
| `pickup +0x8` | f32 | Horizontal X coordinate | DX notes |
| `pickup +0x10` | f32 | Horizontal map Y coordinate (world Z) | DX notes |
| `pickup +0x1B` | u8 | Mix state | Tracker |
| `pickup +0x20` | u32 | Presence state | Tracker |
| `pickup +0x24` | u16 | Item quantity | Tracker |
| `pickup +0x28` | u16 | Pickup state | Tracker |
| `room window record +0x0` | u8 | Pickup reference | Tracker |
| `room window record +0xA` | u16 | Room item enabled/state word | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x002B8DD8` | 1 byte | Item selector; low byte of a 32-bit running maximum | DX notes |
| `0x003244B9` | 1 byte | High byte of the shared item and puzzle generator | DX notes |
| `0x003B5160` | 4 bytes | Loaded-room item and collision list pointer; also used for SP records | DX notes |
| `0x003C566D` | 1 byte; stride 0x3C; 101 elements | Pickup room ID | DX notes |
| `0x003C5670` | 1 byte; stride 0x3C; 101 elements | Pickup number | DX notes |
| `0x003C5672` | 2 bytes; stride 0x3C; 101 elements | Item type ID | DX notes |
| `0x003C5687` | 1 byte; stride 0x3C; 101 elements | Mix state | DX notes |
| `0x003C568C` | 4 bytes; stride 0x3C; 101 elements | Presence state | DX notes |
| `0x003C5690` | 2 bytes; stride 0x3C; 101 elements | Item quantity | DX notes |
| `0x003C5694` | 2 bytes; stride 0x3C; 101 elements | Pickup state | DX notes |
| `0x0074BB50` | 24 bytes; stride 0x18; scenario-dependent elements | Item definitions for Outbreak and The Hive | DX notes |
| `pickup +0x8` | f32 | Horizontal X coordinate | DX notes |
| `pickup +0x10` | f32 | Horizontal map Y coordinate (world Z) | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0024AD30` | u8 | Item selection byte | Tracker |
| `0x0024ADB1` | u8 | High byte of the shared item and puzzle generator | Tracker |
| `0x0024AF48` | u32 pointer | Loaded-room item and collision list pointer | Tracker |
| `0x00397B7C` | 60-byte records | Pickup array base | Tracker |
| `pickup +0x1` | u8 | Pickup room ID | Tracker |
| `pickup +0x4` | u8 | Item number | Tracker |
| `pickup +0x6` | u16 | Item type ID | Tracker |
| `pickup +0x8` | f32 | Horizontal X coordinate | DX notes |
| `pickup +0x10` | f32 | Horizontal map Y coordinate (world Z) | DX notes |
| `pickup +0x1B` | u8 | Mix state | Tracker |
| `pickup +0x20` | u32 | Presence state | Tracker |
| `pickup +0x24` | u16 | Item quantity | Tracker |
| `pickup +0x28` | u16 | Pickup state | Tracker |
| `room window record +0x0` | u8 | Pickup reference | Tracker |
| `room window record +0xA` | u16 | Room item enabled/state word | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
