# Items

Inventory slots, equipped items and pickups.

[Memory Addresses](Memory-Addresses)

Player offsets use the bases on [Players](Players).

The reader scans 32 room records from `pointer target + 64 − (record size × 16)`. Each record is 196 bytes in File 1 or 192 bytes in File 2.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BB20` | u8 | Item selector; low byte of a 32-bit running maximum | Tracker / DX notes |
| `0x0023BBA1` | u8 | High byte of the shared item and puzzle generator | Tracker / DX notes |
| `0x0023BD90` | u32 pointer | Loaded-room item and collision list pointer | Tracker / DX notes |
| `0x0039680C` | 60-byte records | Pickup array base | Tracker |
| `0x0048BDE2` | u8[4] × 4; stride 8 | Dropped inventory slots | Tracker |
| `0x0048BDE6` | u8[4] × 4; stride 8 | Dropped special inventory | Tracker |
| `0x00716980` | 24 bytes; stride 0x18; scenario-dependent elements | Item definitions for Outbreak and The Hive | DX notes |
| `pickup +0x1` | u8 | Pickup room ID | Tracker |
| `pickup +0x4` | u8 | Item number | Tracker |
| `pickup +0x6` | u16 | Item type ID | Tracker |
| `pickup +0x1B` | u8 | Mix state | Tracker |
| `pickup +0x20` | u32 | Presence state | Tracker |
| `pickup +0x24` | u16 | Item quantity | Tracker |
| `pickup +0x28` | u16 | Pickup state | Tracker |
| `player +0xC7C` | u8 | Equipped inventory slot | Tracker |
| `player +0xC84` | u8[4] | Four inventory slots | Tracker |
| `player +0xC88` | u8 | Special item | Tracker |
| `player +0xC89` | u8[4]; Cindy u8[36] | Special inventory; Cindy uses this space for her herb bag | Tracker |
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
| `0x004A68B4` | 4 bytes; stride 0x10E0; 4 elements | Four inventory slots | DX notes |
| `0x004A68B9` | 4 bytes; stride 0x10E0; 4 elements | Special inventory; Cindy uses this space for her herb bag | DX notes |
| `0x004BAC52` | u8[4] per player; stride 8 | Dropped inventory slots | DX notes |
| `0x0074BB50` | 24 bytes; stride 0x18; scenario-dependent elements | Item definitions for Outbreak and The Hive | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0024AD30` | u8 | Item selection byte | Tracker |
| `0x0024ADB1` | u8 | High byte of the shared item and puzzle generator | Tracker |
| `0x0024AF48` | u32 pointer | Loaded-room item and collision list pointer | Tracker |
| `0x00397B7C` | 60-byte records | Pickup array base | Tracker |
| `0x00491146` | u8[4] × 4; stride 8 | Dropped inventory slots | Tracker |
| `0x0049114A` | u8[4] × 4; stride 8 | Dropped special inventory | Tracker |
| `pickup +0x1` | u8 | Pickup room ID | Tracker |
| `pickup +0x4` | u8 | Item number | Tracker |
| `pickup +0x6` | u16 | Item type ID | Tracker |
| `pickup +0x1B` | u8 | Mix state | Tracker |
| `pickup +0x20` | u32 | Presence state | Tracker |
| `pickup +0x24` | u16 | Item quantity | Tracker |
| `pickup +0x28` | u16 | Pickup state | Tracker |
| `player +0xC8C` | u8 | Equipped inventory slot | Tracker |
| `player +0xC94` | u8[4] | Four inventory slots | Tracker |
| `player +0xC98` | u8 | Special item | Tracker |
| `player +0xC99` | u8[4]; Cindy u8[36] | Special inventory; Cindy uses this space for her herb bag | Tracker |
| `room window record +0x0` | u8 | Pickup reference | Tracker |
| `room window record +0xA` | u16 | Room item enabled/state word | Tracker |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
