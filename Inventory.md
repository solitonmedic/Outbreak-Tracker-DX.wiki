# Inventory

Inventory slots, equipped items and special storage.

[Memory Addresses](Memory-Addresses)

Player offsets use the bases on [Players](Players).

Each inventory byte holds a pickup reference. Zero means empty; a nonzero value selects pickup record `reference − 1`.

Read the slot byte, then use `pickup base + (reference − 1) × record size` to reach the record. Its type field gives the [item ID](Inventory-Item-IDs); its count field gives the quantity. The [pickup layout](Items) defines those fields.

The equipped-item byte holds the selected pickup reference. Special inventory uses the same references; Cindy's herb bag groups 36 bytes into four sets of nine.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0048BDE2` | u8[4] × 4; stride 8 | Dropped inventory slots | Tracker |
| `0x0048BDE6` | u8[4] × 4; stride 8 | Dropped special inventory | Tracker |
| `player +0xC7C` | u8 | Equipped inventory slot | Tracker |
| `player +0xC84` | u8[4] | Four inventory slots | Tracker |
| `player +0xC88` | u8 | Special item | Tracker |
| `player +0xC89` | u8[4]; Cindy u8[36] | Special inventory; Cindy uses this space for her herb bag | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x004A68B4` | 4 bytes; stride 0x10E0; 4 elements | Four inventory slots | DX notes |
| `0x004A68B9` | 4 bytes; stride 0x10E0; 4 elements | Special inventory; Cindy uses this space for her herb bag | DX notes |
| `0x004BAC52` | u8[4] per player; stride 8 | Dropped inventory slots | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00491146` | u8[4] × 4; stride 8 | Dropped inventory slots | Tracker |
| `0x0049114A` | u8[4] × 4; stride 8 | Dropped special inventory | Tracker |
| `player +0xC8C` | u8 | Equipped inventory slot | Tracker |
| `player +0xC94` | u8[4] | Four inventory slots | Tracker |
| `player +0xC98` | u8 | Special item | Tracker |
| `player +0xC99` | u8[4]; Cindy u8[36] | Special inventory; Cindy uses this space for her herb bag | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
