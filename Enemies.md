# Enemies

Enemy HP, IDs, flags and spawn records.

[Memory Addresses](Memory-Addresses)

Actor positions need enabled and in-game flags, positive maximum HP, and HP no greater than maximum HP. Inactive slots can retain old coordinates. A zero-HP actor may remain allocated.

X/Z and room offsets were checked against saved runs for all three releases. The U.S. legacy table starts at the last slot and uses a negative stride. The 80-entry enemy list and the 12 actor slots serve different purposes; list entries need not have a live actor.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00420000` | base | Enemy slot 1 base | Tracker |
| `0x00420D90` | base | Enemy slot 2 base | Tracker |
| `0x00421B20` | base | Enemy slot 3 base | Tracker |
| `0x004228B0` | base | Enemy slot 4 base | Tracker |
| `0x00423640` | base | Enemy slot 5 base | Tracker |
| `0x004243D0` | base | Enemy slot 6 base | Tracker |
| `0x00425160` | base | Enemy slot 7 base | Tracker |
| `0x00425EF0` | base | Enemy slot 8 base | Tracker |
| `0x00426C80` | base | Enemy slot 9 base | Tracker |
| `0x00427A10` | base | Enemy slot 10 base | Tracker |
| `0x004287A0` | base | Enemy slot 11 base | Tracker |
| `0x00429530` | base | Enemy slot 12 base | Tracker |
| `0x0071A030` | 96-byte entries | Enemy list, 80 entries | Tracker |
| `enemy +0x0` | u8 | Enemy enabled flag | Tracker |
| `enemy +0x1` | u8 | Enemy in-game flag | Tracker |
| `enemy +0x3` | u8 | Enemy name ID | Tracker |
| `enemy +0x32` | unspecified | Unused enemy status offset | Tracker |
| `enemy +0x38` | f32 | Horizontal X coordinate | DX notes |
| `enemy +0x40` | f32 | Horizontal map Y coordinate (world Z) | DX notes |
| `enemy +0x1E2` | u8 | Enemy room ID | DX notes |
| `enemy +0x544` | u16 | Current enemy HP | Tracker |
| `enemy +0x546` | u16 | Maximum enemy HP | Tracker |
| `enemy +0xBBA` | u8 | Enemy type | Tracker |
| `enemy-list entry +0x0` | u8 | Enemy number | Tracker |
| `enemy-list entry +0x1` | u8 | Enemy list flag | Tracker |
| `enemy-list entry +0x2` | u8 | Enemy name ID | Tracker |
| `enemy-list entry +0x3` | u8 | Enemy type | Tracker |
| `enemy-list entry +0x1C` | u16 | Enemy HP | Tracker |
| `enemy-list entry +0x1E` | u16 | Maximum enemy HP | Tracker |
| `enemy-list entry +0x22` | u8 | Room ID | Tracker |
| `enemy-list entry +0x45` | u8 | Enemy status | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00458390` | 1 byte; stride -0xD90; 12 elements | Enemy enabled flag | DX notes |
| `0x00458391` | 1 byte; stride -0xD90; 12 elements | Enemy in-game flag | DX notes |
| `0x00458393` | 1 byte; stride -0xD90; 12 elements | Enemy name ID | DX notes |
| `0x004588D4` | 2 bytes; stride -0xD90; 12 elements | Enemy HP | DX notes |
| `0x004588D6` | 2 bytes; stride -0xD90; 12 elements | Maximum enemy HP | DX notes |
| `0x00458F4A` | 1 byte; stride -0xD90; 12 elements | Enemy type | DX notes |
| `0x0074F250` | 1 byte; stride 0x60; 80 elements | Enemy number | DX notes |
| `0x0074F251` | 1 byte; stride 0x60; 80 elements | Enemy list flag | DX notes |
| `0x0074F252` | 1 byte; stride 0x60; 80 elements | Enemy name ID | DX notes |
| `0x0074F253` | 1 byte; stride 0x60; 80 elements | Enemy type | DX notes |
| `0x0074F26C` | 2 bytes; stride 0x60; 80 elements | Current enemy HP | DX notes |
| `0x0074F26E` | 2 bytes; stride 0x60; 80 elements | Maximum enemy HP | DX notes |
| `0x0074F272` | 1 byte; stride 0x60; 80 elements | Enemy room ID | DX notes |
| `0x0074F295` | 1 byte; stride 0x60; 80 elements | Enemy status | DX notes |
| `enemy +0x38` | f32 | Horizontal X coordinate | DX notes |
| `enemy +0x40` | f32 | Horizontal map Y coordinate (world Z) | DX notes |
| `enemy +0x1E2` | u8 | Enemy room ID | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x004245D0` | base | Enemy slot 1 base | Tracker |
| `0x00425380` | base | Enemy slot 2 base | Tracker |
| `0x00426130` | base | Enemy slot 3 base | Tracker |
| `0x00426EE0` | base | Enemy slot 4 base | Tracker |
| `0x00427C90` | base | Enemy slot 5 base | Tracker |
| `0x00428A40` | base | Enemy slot 6 base | Tracker |
| `0x004297F0` | base | Enemy slot 7 base | Tracker |
| `0x0042A5A0` | base | Enemy slot 8 base | Tracker |
| `0x0042B350` | base | Enemy slot 9 base | Tracker |
| `0x0042C100` | base | Enemy slot 10 base | Tracker |
| `0x0042CEB0` | base | Enemy slot 11 base | Tracker |
| `0x0042DC60` | base | Enemy slot 12 base | Tracker |
| `0x00760630` | 96-byte entries | Enemy list, 80 entries | Tracker |
| `enemy +0x0` | u8 | Enemy enabled flag | Tracker |
| `enemy +0x1` | u8 | Enemy in-game flag | Tracker |
| `enemy +0x3` | u8 | Enemy name ID | Tracker |
| `enemy +0x32` | unspecified | Unused enemy status offset | Tracker |
| `enemy +0x38` | f32 | Horizontal X coordinate | DX notes |
| `enemy +0x40` | f32 | Horizontal map Y coordinate (world Z) | DX notes |
| `enemy +0x1E2` | u8 | Enemy room ID | DX notes |
| `enemy +0x540` | u16 | Current enemy HP | Tracker |
| `enemy +0x542` | u16 | Maximum enemy HP | Tracker |
| `enemy +0xBD2` | u8 | Enemy type | Tracker |
| `enemy-list entry +0x0` | u8 | Enemy number | Tracker |
| `enemy-list entry +0x1` | u8 | Enemy list flag | Tracker |
| `enemy-list entry +0x2` | u8 | Enemy name ID | Tracker |
| `enemy-list entry +0x3` | u8 | Enemy type | Tracker |
| `enemy-list entry +0x1C` | u16 | Enemy HP | Tracker |
| `enemy-list entry +0x1E` | u16 | Maximum enemy HP | Tracker |
| `enemy-list entry +0x22` | u8 | Room ID | Tracker |
| `enemy-list entry +0x45` | u8 | Enemy status | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
