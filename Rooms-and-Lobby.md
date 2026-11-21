# Rooms and Lobby

Room lists, player counts, lobby cards and room masters.

[Memory Addresses](Memory-Addresses)

Player offsets use the bases on [Players](Players).

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BE14` | u8 | Players present | Tracker / DX notes |
| `0x003065AC` | u16 | Loaded gameplay room ID | DX notes |
| `0x0048BF7D` | u8 | Local player slot, counted from zero; Local player slot (zero-based); can change in Single Player | DX notes |
| `0x005FFFDA` | u16 | Host-room maximum players | Tracker / DX notes |
| `0x0060292A` | u16 | Host-room difficulty | Tracker / DX notes |
| `0x00629600` | base | Room-list entry 1 (stride 0x15C) | Tracker |
| `0x0062975C` | base | Room-list entry 2 (stride 0x15C) | Tracker |
| `0x006298B8` | base | Room-list entry 3 (stride 0x15C) | Tracker |
| `0x00629A14` | base | Room-list entry 4 (stride 0x15C) | Tracker |
| `0x00629B70` | base | Room-list entry 5 (stride 0x15C) | Tracker |
| `0x00629CCC` | base | Room-list entry 6 (stride 0x15C) | Tracker |
| `0x00629E28` | base | Room-list entry 7 (stride 0x15C) | Tracker |
| `0x00629F84` | base | Room-list entry 8 (stride 0x15C) | Tracker |
| `0x0062A0E0` | base | Room-list entry 9 (stride 0x15C) | Tracker |
| `0x0062A23C` | base | Room-list entry 10 (stride 0x15C) | Tracker |
| `0x0062A398` | base | Room-list entry 11 (stride 0x15C) | Tracker |
| `0x0062A4F4` | base | Room-list entry 12 (stride 0x15C) | Tracker |
| `0x0062A650` | base | Room-list entry 13 (stride 0x15C) | Tracker |
| `0x0062A7AC` | base | Room-list entry 14 (stride 0x15C) | Tracker |
| `0x0062A908` | base | Room-list entry 15 (stride 0x15C) | Tracker |
| `0x0062AA64` | base | Room-list entry 16 (stride 0x15C) | Tracker |
| `0x0062ABC0` | base | Room-list entry 17 (stride 0x15C) | Tracker |
| `0x0062AD1C` | base | Room-list entry 18 (stride 0x15C) | Tracker |
| `0x0062AE78` | base | Room-list entry 19 (stride 0x15C) | Tracker |
| `0x0062AFD4` | base | Room-list entry 20 (stride 0x15C) | Tracker |
| `0x0062E230` | u8 | Host/lobby state | Tracker / DX notes |
| `0x0062E236` | u16 | Host-room scenario | Tracker / DX notes |
| `0x0062EB80` | u16 | Host-room countdown in seconds | Tracker / DX notes |
| `0x00630D40` | base | Lobby player 1 base (card structure) | Tracker |
| `0x00630E54` | base | Lobby player 1 base (slot structure) | Tracker |
| `0x006310E8` | base | Lobby player 2 base (card structure) | Tracker |
| `0x006311FC` | base | Lobby player 2 base (slot structure) | Tracker |
| `0x00631490` | base | Lobby player 3 base (card structure) | Tracker |
| `0x006315A4` | base | Lobby player 3 base (slot structure) | Tracker |
| `0x00631838` | base | Lobby player 4 base (card structure) | Tracker |
| `0x0063194C` | base | Lobby player 4 base (slot structure) | Tracker |
| `0x006547AA` | u16 | Legacy host-room player count | Tracker / DX notes |
| `0x00825810` | u8[128][4] | Player priority in each room; first slot is room master, 255 means none | Tracker / DX notes |
| `lobby player +0x0` | u8 | Enabled | Tracker |
| `lobby player +0xE4` | u8 | Name ID | Tracker |
| `lobby player +0xE6` | u8 | NPC type | Tracker |
| `room-list entry +0x0` | u16 | Room-list number | Tracker |
| `room-list entry +0x2` | u16 | Current player count | Tracker |
| `room-list entry +0x4` | u16 | Maximum player count | Tracker |
| `room-list entry +0xE` | u8 | Room status | Tracker |
| `room-list entry +0xF` | u8 | Password flag | Tracker |
| `room-list entry +0x14` | u16 | Room scenario ID | Tracker |
| `room-list entry +0x16` | u16 | Room version | Tracker |
| `room-list entry +0x18` | unspecified | Unused room title offset | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003243DC` | u16 | Loaded gameplay room ID | DX notes |
| `0x004BADED` | 1 byte | Game Local Slot; Local player slot (zero-based); can change in Single Player | DX notes |
| `0x004BAEA0` | 1 byte | Players present / survivor count; room occupancy uses a separate table | DX notes |
| `0x00648EE6` | u16 count, u16 maximum; stride 0x34 | Host-room player count and limit; index by room number minus one | DX notes |
| `0x006A3E7A` | 2 bytes | Host-room player limit | DX notes |
| `0x006A67CA` | 2 bytes | Host-room difficulty | DX notes |
| `0x006CD4A0` | 2 bytes; stride 0x15C; 20 elements | Room-list number | DX notes |
| `0x006CD4A2` | 2 bytes; stride 0x15C; 20 elements | Current player count | DX notes |
| `0x006CD4A4` | 2 bytes; stride 0x15C; 20 elements | Player limit | DX notes |
| `0x006CD4AE` | 1 byte; stride 0x15C; 20 elements | Room status | DX notes |
| `0x006CD4AF` | 1 byte; stride 0x15C; 20 elements | Password flag | DX notes |
| `0x006CD4B4` | 2 bytes; stride 0x15C; 20 elements | Room scenario ID | DX notes |
| `0x006CD4B6` | 2 bytes; stride 0x15C; 20 elements | Room version | DX notes |
| `0x006D8820` | u8 | Selected host-room number | DX notes |
| `0x006D8DB0` | 1 byte | Host/lobby state | DX notes |
| `0x006D8DB6` | 2 bytes | Host-room scenario ID | DX notes |
| `0x006D9706` | u8 | Local host-owner flag | DX notes |
| `0x006D9708` | 2 bytes | Host-room countdown in seconds | DX notes |
| `0x00815830` | 1 byte; stride 0x4; 128 elements | Room master slot; first byte of each four-byte room entry | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0024AFCC` | u8 | Players present | Tracker |
| `0x003137BC` | u16 | Loaded gameplay room ID | DX notes |
| `0x004912BD` | u8 | Local player slot, counted from zero | DX notes |
| `0x005FF77A` | u16 | Host-room maximum players | Tracker |
| `0x006020CA` | u16 | Host-room difficulty | Tracker |
| `0x00628DA0` | base | Room-list entry 1 (stride 0x15C) | Tracker |
| `0x00628EFC` | base | Room-list entry 2 (stride 0x15C) | Tracker |
| `0x00629058` | base | Room-list entry 3 (stride 0x15C) | Tracker |
| `0x006291B4` | base | Room-list entry 4 (stride 0x15C) | Tracker |
| `0x00629310` | base | Room-list entry 5 (stride 0x15C) | Tracker |
| `0x0062946C` | base | Room-list entry 6 (stride 0x15C) | Tracker |
| `0x006295C8` | base | Room-list entry 7 (stride 0x15C) | Tracker |
| `0x00629724` | base | Room-list entry 8 (stride 0x15C) | Tracker |
| `0x00629880` | base | Room-list entry 9 (stride 0x15C) | Tracker |
| `0x006299DC` | base | Room-list entry 10 (stride 0x15C) | Tracker |
| `0x00629B38` | base | Room-list entry 11 (stride 0x15C) | Tracker |
| `0x00629C94` | base | Room-list entry 12 (stride 0x15C) | Tracker |
| `0x00629DF0` | base | Room-list entry 13 (stride 0x15C) | Tracker |
| `0x00629F4C` | base | Room-list entry 14 (stride 0x15C) | Tracker |
| `0x0062A0A8` | base | Room-list entry 15 (stride 0x15C) | Tracker |
| `0x0062A204` | base | Room-list entry 16 (stride 0x15C) | Tracker |
| `0x0062A360` | base | Room-list entry 17 (stride 0x15C) | Tracker |
| `0x0062A4BC` | base | Room-list entry 18 (stride 0x15C) | Tracker |
| `0x0062A618` | base | Room-list entry 19 (stride 0x15C) | Tracker |
| `0x0062A774` | base | Room-list entry 20 (stride 0x15C) | Tracker |
| `0x0062DDF0` | u8 | Host/lobby state | Tracker |
| `0x0062DDF6` | u16 | Host-room scenario | Tracker |
| `0x0062E768` | u16 | Host-room countdown in seconds | Tracker |
| `0x00630D40` | base | Lobby player 1 base (slot structure) | Tracker |
| `0x006310E8` | base | Lobby player 2 base (slot structure) | Tracker |
| `0x00631490` | base | Lobby player 3 base (slot structure) | Tracker |
| `0x00631838` | base | Lobby player 4 base (slot structure) | Tracker |
| `0x006411E6` | u16 | Legacy host-room player count | Tracker |
| `0x007D7A90` | u8[128][4] | Player priority in each room; first slot is room master, 255 means none | Tracker |
| `lobby player +0x0` | u8 | Name ID | Tracker |
| `lobby player +0x2` | u8 | NPC type | Tracker |
| `lobby player +0x6` | u8 | Enabled | Tracker |
| `room-list entry +0x0` | u16 | Room-list number | Tracker |
| `room-list entry +0x2` | u16 | Current player count | Tracker |
| `room-list entry +0x4` | u16 | Maximum player count | Tracker |
| `room-list entry +0xE` | u8 | Room status | Tracker |
| `room-list entry +0xF` | u8 | Password flag | Tracker |
| `room-list entry +0x14` | u16 | Room scenario ID | Tracker |
| `room-list entry +0x16` | u16 | Room version | Tracker |
| `room-list entry +0x18` | unspecified | Unused room title offset | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
