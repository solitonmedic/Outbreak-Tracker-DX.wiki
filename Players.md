# Players

Player HP, character IDs, positions and movement values.

[Memory Addresses](Memory-Addresses)

See [Inventory](Inventory) for inventory slots and [Virus and Recovery](Virus-and-Recovery) for infection values.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00476DD0` | base | Player 1 base; player records are 0x10E0 bytes apart | Tracker |
| `0x00477EB0` | base | Player 2 base; player records are 0x10E0 bytes apart | Tracker |
| `0x00478F90` | base | Player 3 base; player records are 0x10E0 bytes apart | Tracker |
| `0x0047A070` | base | Player 4 base; player records are 0x10E0 bytes apart | Tracker |
| `player +0x0` | u8 | Player enabled flag | Tracker |
| `player +0x1` | u8 | Player in-game flag | Tracker |
| `player +0x38` | f32 | Horizontal X coordinate | Tracker |
| `player +0x40` | f32 | Horizontal map Y coordinate | Tracker |
| `player +0x50` | f32 | Facing direction, map Y component | DX notes |
| `player +0x70` | f32 | Facing direction, map X component | DX notes |
| `player +0xB4` | f32 | Character size | Tracker |
| `player +0x1E2` | u16 | Player room ID | Tracker |
| `player +0x544` | u16 | Current HP | Tracker |
| `player +0x546` | u16 | Maximum HP | Tracker |
| `player +0xB98` | u8 | Character type | Tracker |
| `player +0xBA0` | u8 | Character status | Tracker |
| `player +0xBB0` | f32 | Critical bonus | Tracker |
| `player +0xBB4` | u8 | Character name ID | Tracker |
| `player +0xBC0` | f32 | Movement speed | Tracker |
| `player +0xBC4` | f32 | Attack power | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x004A5C30` | 1 byte; stride 0x10E0; 4 elements | Player enabled flag; base of the four player records | DX notes |
| `0x004A5C31` | 1 byte; stride 0x10E0; 4 elements | Player in-game flag | DX notes |
| `0x004A5C68` | 4 bytes; stride 0x10E0; 4 elements | Horizontal X coordinate | DX notes |
| `0x004A5C70` | 4 bytes; stride 0x10E0; 4 elements | Horizontal map Y coordinate | DX notes |
| `0x004A5CE4` | 4 bytes; stride 0x10E0; 4 elements | Character size | DX notes |
| `0x004A5E12` | 2 bytes; stride 0x10E0; 4 elements | Player room ID | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004A6174` | 2 bytes; stride 0x10E0; 4 elements | Current HP | DX notes |
| `0x004A6176` | 2 bytes; stride 0x10E0; 4 elements | Maximum HP | DX notes |
| `0x004A67C8` | 1 byte; stride 0x10E0; 4 elements | Character type | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004A67CB` | 1 byte | Animation sequence | DX notes |
| `0x004A67D0` | 1 byte; stride 0x10E0; 4 elements | Character status | DX notes |
| `0x004A67D1` | 1 byte | Player state flag 1 | DX notes |
| `0x004A67D2` | 1 byte | Player state flag 2 | DX notes |
| `0x004A67D3` | 1 byte | Player state flag 3 | DX notes |
| `0x004A67D8` | 4 bytes | Secondary speed value | DX notes |
| `0x004A67E4` | 1 byte; stride 0x10E0; 4 elements | Character name ID | DX notes |
| `0x004A67F0` | 4 bytes; stride 0x10E0; 4 elements | Movement speed | DX notes |
| `0x004A67F4` | 4 bytes; stride 0x10E0; 4 elements | Attack power | DX notes |
| `0x004A68E0` | 4 bytes | Walk through walls value (A) | DX notes |
| `player +0x50` | f32 | Facing direction, map Y component | DX notes |
| `player +0x70` | f32 | Facing direction, map X component | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0047BD30` | base | Player 1 base; player records are 0x1100 bytes apart | Tracker |
| `0x0047CE30` | base | Player 2 base; player records are 0x1100 bytes apart | Tracker |
| `0x0047DF30` | base | Player 3 base; player records are 0x1100 bytes apart | Tracker |
| `0x0047F030` | base | Player 4 base; player records are 0x1100 bytes apart | Tracker |
| `player +0x0` | u8 | Player enabled flag | Tracker |
| `player +0x1` | u8 | Player in-game flag | Tracker |
| `player +0x38` | f32 | Horizontal X coordinate | Tracker |
| `player +0x3C` | f32 | Height | DX notes |
| `player +0x40` | f32 | Horizontal map Y coordinate | Tracker |
| `player +0x50` | f32 | Facing direction, map Y component | DX notes |
| `player +0x58` | f32 | Horizontal rotation matrix component | DX notes |
| `player +0x70` | f32 | Facing direction, map X component | DX notes |
| `player +0x78` | f32 | Horizontal rotation matrix component | DX notes |
| `player +0xB4` | f32 | Character size | Tracker |
| `player +0x1E2` | u16 | Player room ID | Tracker |
| `player +0x540` | u16 | Current HP | Tracker |
| `player +0x542` | u16 | Maximum HP | Tracker |
| `player +0xBB0` | u8 | Character type | Tracker |
| `player +0xBB8` | u8 | Character status | Tracker |
| `player +0xBC8` | u8 | Character name ID | Tracker |
| `player +0xBD4` | f32 | Critical bonus | Tracker |
| `player +0xBD8` | f32 | Movement speed | Tracker |
| `player +0xBDC` | f32 | Attack power | Tracker |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
