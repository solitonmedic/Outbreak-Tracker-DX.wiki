# Items

Inventories, equipped items, pickups and room item records.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

Offsets use the player anchors on [Players](Players).

For the legacy room window, start = dereferenced list pointer + 64 − (record size × 16). Read 32 records: 196 bytes each in File 1, 192 in File 2. Window-relative pickup references are separate from SP interaction records.

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0023BB20` | u8 reader | Item selection state (File 1: low byte of a u32 running maximum) | documented | Tracker / research |
| `0x0023BBA1` | u8 | Upper byte of shared item/puzzle generator state | documented | Tracker / research |
| `0x0023BD90` | u32 pointer | Loaded-room item/collision list pointer | documented | Tracker / research |
| `0x0039680C` | 60-byte records | Pickup array anchor | documented | Original tracker |
| `0x0048BDE2` | u8[4] × 4; stride 8 | Dropped inventory references | documented | Original tracker |
| `0x0048BDE6` | u8[4] × 4; stride 8 | Dropped special inventory | documented | Original tracker |
| `0x00716980` | 24 bytes; stride 0x18; scenario-dependent elements | Item-definition table; RAM matched for Outbreak and The Hive; other scenarios not established | documented | Project research |
| `pickup +0x1` | u8 | Pickup room ID | documented | Original tracker |
| `pickup +0x4` | u8 | Item number | documented | Original tracker |
| `pickup +0x6` | u16 | Item type ID | documented | Original tracker |
| `pickup +0x1B` | u8 | Mix state | documented | Original tracker |
| `pickup +0x20` | u32 | Presence state | documented | Original tracker |
| `pickup +0x24` | u16 | Item quantity | documented | Original tracker |
| `pickup +0x28` | u16 | Pickup state | documented | Original tracker |
| `player +0xC7C` | u8 | Equipped inventory reference | documented | Original tracker |
| `player +0xC84` | u8[4] | Four inventory references | documented | Original tracker |
| `player +0xC88` | u8 | Special item | documented | Original tracker |
| `player +0xC89` | u8[4]; Cindy u8[36] | Special inventory / Cindy bag (character-dependent) | documented | Original tracker |
| `room window record +0x0` | u8 | Pickup reference | documented | Original tracker |
| `room window record +0xA` | u16 | Room item enabled/state word | documented | Original tracker |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x002B8DD8` | 1 bytes | Item selection state: low byte of a u32 running maximum | supported | Project research |
| `0x003244B9` | 1 bytes | Upper byte of shared item/puzzle generator state | supported | Project research |
| `0x003B5160` | 4 bytes | Loaded-room item/collision list pointer (also the SP list entry point) | supported | Project research |
| `0x003C566D` | 1 bytes; stride 0x0000003C; 101 elements | Pickup Room ID | validated | Project research |
| `0x003C5670` | 1 bytes; stride 0x0000003C; 101 elements | Pickup Number | validated | Project research |
| `0x003C5672` | 2 bytes; stride 0x0000003C; 101 elements | Pickup Type | validated | Project research |
| `0x003C5687` | 1 bytes; stride 0x0000003C; 101 elements | Pickup Mix | supported | Project research |
| `0x003C568C` | 4 bytes; stride 0x0000003C; 101 elements | Pickup Present | validated | Project research |
| `0x003C5690` | 2 bytes; stride 0x0000003C; 101 elements | Pickup Count | validated | Project research |
| `0x003C5694` | 2 bytes; stride 0x0000003C; 101 elements | Pickup Pick | validated | Project research |
| `0x004A68B4` | 4 bytes; stride 0x000010E0; 4 elements | Player Inventory | validated | Project research |
| `0x004A68B9` | 4 bytes; stride 0x000010E0; 4 elements | Player Special Inventory | supported | Project research |
| `0x004BAC52` | u8[4] per player; stride 8 | Player Dead Inventory | validated | Project research |
| `0x0074BB50` | 24 bytes; stride 0x18; scenario-dependent elements | Item-definition table; RAM matched for Outbreak and The Hive; other scenarios not established | validated | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0024AD30` | u8 reader | Item selection byte | documented | Original tracker |
| `0x0024ADB1` | u8 | Upper byte of shared item/puzzle generator state | documented | Original tracker |
| `0x0024AF48` | u32 pointer | Loaded-room item/collision list pointer | documented | Original tracker |
| `0x00397B7C` | 60-byte records | Pickup array anchor | documented | Original tracker |
| `0x00491146` | u8[4] × 4; stride 8 | Dropped inventory references | documented | Original tracker |
| `0x0049114A` | u8[4] × 4; stride 8 | Dropped special inventory | documented | Original tracker |
| `pickup +0x1` | u8 | Pickup room ID | documented | Original tracker |
| `pickup +0x4` | u8 | Item number | documented | Original tracker |
| `pickup +0x6` | u16 | Item type ID | documented | Original tracker |
| `pickup +0x1B` | u8 | Mix state | documented | Original tracker |
| `pickup +0x20` | u32 | Presence state | documented | Original tracker |
| `pickup +0x24` | u16 | Item quantity | documented | Original tracker |
| `pickup +0x28` | u16 | Pickup state | documented | Original tracker |
| `player +0xC8C` | u8 | Equipped inventory reference | documented | Original tracker |
| `player +0xC94` | u8[4] | Four inventory references | documented | Original tracker |
| `player +0xC98` | u8 | Special item | documented | Original tracker |
| `player +0xC99` | u8[4]; Cindy u8[36] | Special inventory / Cindy bag (character-dependent) | documented | Original tracker |
| `room window record +0x0` | u8 | Pickup reference | documented | Original tracker |
| `room window record +0xA` | u16 | Room item enabled/state word | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
