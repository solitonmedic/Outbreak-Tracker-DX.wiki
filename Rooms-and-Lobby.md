# Rooms and Lobby

Room listings, lobby players, occupancy and room authority.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

Offsets use the player anchors on [Players](Players).

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0023BE14` | u8 | Players present | documented | Tracker / research |
| `0x003065AC` | u16 | Loaded gameplay room ID | supported | Project research |
| `0x0048BF7D` | u8 | Local player slot (zero-based); can change in Single Player | supported | Project research |
| `0x005FFFDA` | u16 | Host-room maximum players | documented | Tracker / research |
| `0x0060292A` | u16 | Host-room difficulty | documented | Tracker / research |
| `0x00629600` | anchor | Room-list entry 1 (stride 0x15C) | documented | Original tracker |
| `0x0062975C` | anchor | Room-list entry 2 (stride 0x15C) | documented | Original tracker |
| `0x006298B8` | anchor | Room-list entry 3 (stride 0x15C) | documented | Original tracker |
| `0x00629A14` | anchor | Room-list entry 4 (stride 0x15C) | documented | Original tracker |
| `0x00629B70` | anchor | Room-list entry 5 (stride 0x15C) | documented | Original tracker |
| `0x00629CCC` | anchor | Room-list entry 6 (stride 0x15C) | documented | Original tracker |
| `0x00629E28` | anchor | Room-list entry 7 (stride 0x15C) | documented | Original tracker |
| `0x00629F84` | anchor | Room-list entry 8 (stride 0x15C) | documented | Original tracker |
| `0x0062A0E0` | anchor | Room-list entry 9 (stride 0x15C) | documented | Original tracker |
| `0x0062A23C` | anchor | Room-list entry 10 (stride 0x15C) | documented | Original tracker |
| `0x0062A398` | anchor | Room-list entry 11 (stride 0x15C) | documented | Original tracker |
| `0x0062A4F4` | anchor | Room-list entry 12 (stride 0x15C) | documented | Original tracker |
| `0x0062A650` | anchor | Room-list entry 13 (stride 0x15C) | documented | Original tracker |
| `0x0062A7AC` | anchor | Room-list entry 14 (stride 0x15C) | documented | Original tracker |
| `0x0062A908` | anchor | Room-list entry 15 (stride 0x15C) | documented | Original tracker |
| `0x0062AA64` | anchor | Room-list entry 16 (stride 0x15C) | documented | Original tracker |
| `0x0062ABC0` | anchor | Room-list entry 17 (stride 0x15C) | documented | Original tracker |
| `0x0062AD1C` | anchor | Room-list entry 18 (stride 0x15C) | documented | Original tracker |
| `0x0062AE78` | anchor | Room-list entry 19 (stride 0x15C) | documented | Original tracker |
| `0x0062AFD4` | anchor | Room-list entry 20 (stride 0x15C) | documented | Original tracker |
| `0x0062E230` | u8 | Host/lobby state | documented | Tracker / research |
| `0x0062E236` | u16 | Host-room scenario | documented | Tracker / research |
| `0x0062EB80` | u16 | Host-room countdown in seconds | documented | Tracker / research |
| `0x00630D40` | anchor | LobP1Start: lobby player anchor | documented | Original tracker |
| `0x00630E54` | anchor | SlotP1Start: lobby player anchor | documented | Original tracker |
| `0x006310E8` | anchor | LobP2Start: lobby player anchor | documented | Original tracker |
| `0x006311FC` | anchor | SlotP2Start: lobby player anchor | documented | Original tracker |
| `0x00631490` | anchor | LobP3Start: lobby player anchor | documented | Original tracker |
| `0x006315A4` | anchor | SlotP3Start: lobby player anchor | documented | Original tracker |
| `0x00631838` | anchor | LobP4Start: lobby player anchor | documented | Original tracker |
| `0x0063194C` | anchor | SlotP4Start: lobby player anchor | documented | Original tracker |
| `0x006547AA` | u16 | Legacy host-room player count | documented | Tracker / research |
| `0x00825810` | u8[128][4] | Ordered player slots per room; first slot is master, 255 means none | documented | Tracker / research |
| `lobby player +0x0` | u8 | Enabled | documented | Original tracker |
| `lobby player +0xE4` | u8 | Name ID | documented | Original tracker |
| `lobby player +0xE6` | u8 | NPC type | documented | Original tracker |
| `room-list entry +0x0` | u16 | Room-list number | documented | Original tracker |
| `room-list entry +0x2` | u16 | Current player count | documented | Original tracker |
| `room-list entry +0x4` | u16 | Maximum player count | documented | Original tracker |
| `room-list entry +0xE` | u8 | Room status | documented | Original tracker |
| `room-list entry +0xF` | u8 | Password flag | documented | Original tracker |
| `room-list entry +0x14` | u16 | Room scenario ID | documented | Original tracker |
| `room-list entry +0x16` | u16 | Room version | documented | Original tracker |
| `room-list entry +0x18` | source constant | Room title offset; not read by the current reader | documented | Original tracker |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003243DC` | u16 | Loaded gameplay room ID | supported | Project research |
| `0x004BADED` | u8 | Local player slot (zero-based); can change in Single Player | supported | Project research |
| `0x004BAEA0` | 1 bytes | Players present / survivor count; not hosted-room occupancy | supported | Project research |
| `0x00648EE6` | u16 count, u16 maximum; stride 0x34 | Host-room occupancy table; select room number minus one | supported | Project research |
| `0x006A3E7A` | 2 bytes | Host Max Player | validated | Project research |
| `0x006A67CA` | 2 bytes | Host Difficulty | validated | Project research |
| `0x006CD4A0` | 2 bytes; stride 0x0000015C; 20 elements | Slot Number | supported | Project research |
| `0x006CD4A2` | 2 bytes; stride 0x0000015C; 20 elements | Slot Player | supported | Project research |
| `0x006CD4A4` | 2 bytes; stride 0x0000015C; 20 elements | Slot Max Player | supported | Project research |
| `0x006CD4AE` | 1 bytes; stride 0x0000015C; 20 elements | Slot Status | supported | Project research |
| `0x006CD4AF` | 1 bytes; stride 0x0000015C; 20 elements | Slot Password | supported | Project research |
| `0x006CD4B4` | 2 bytes; stride 0x0000015C; 20 elements | Slot Scenario ID | supported | Project research |
| `0x006CD4B6` | 2 bytes; stride 0x0000015C; 20 elements | Slot Version | supported | Project research |
| `0x006D8820` | u8 | Selected host-room number | supported | Project research |
| `0x006D8DB0` | 1 bytes | Host Status | validated | Project research |
| `0x006D8DB6` | 2 bytes | Host Scenario ID | validated | Project research |
| `0x006D9706` | u8 | Local host-owner flag | supported | Project research |
| `0x006D9708` | 2 bytes | Host Time | validated | Project research |
| `0x00815830` | 1 bytes; stride 0x00000004; 128 elements | Room Master Raw Index | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0024AFCC` | u8 | Players present | documented | Original tracker |
| `0x003137BC` | u16 loaded room (scenario + 2) | Room | supported | Project research |
| `0x004912BD` | u8 0-based player slot (frames + 5, like U.S. File 1 0x4BADED) | Local Slot | supported | Project research |
| `0x005FF77A` | u16 | Host-room maximum players | documented | Original tracker |
| `0x006020CA` | u16 | Host-room difficulty | documented | Original tracker |
| `0x00628DA0` | anchor | Room-list entry 1 (stride 0x15C) | documented | Original tracker |
| `0x00628EFC` | anchor | Room-list entry 2 (stride 0x15C) | documented | Original tracker |
| `0x00629058` | anchor | Room-list entry 3 (stride 0x15C) | documented | Original tracker |
| `0x006291B4` | anchor | Room-list entry 4 (stride 0x15C) | documented | Original tracker |
| `0x00629310` | anchor | Room-list entry 5 (stride 0x15C) | documented | Original tracker |
| `0x0062946C` | anchor | Room-list entry 6 (stride 0x15C) | documented | Original tracker |
| `0x006295C8` | anchor | Room-list entry 7 (stride 0x15C) | documented | Original tracker |
| `0x00629724` | anchor | Room-list entry 8 (stride 0x15C) | documented | Original tracker |
| `0x00629880` | anchor | Room-list entry 9 (stride 0x15C) | documented | Original tracker |
| `0x006299DC` | anchor | Room-list entry 10 (stride 0x15C) | documented | Original tracker |
| `0x00629B38` | anchor | Room-list entry 11 (stride 0x15C) | documented | Original tracker |
| `0x00629C94` | anchor | Room-list entry 12 (stride 0x15C) | documented | Original tracker |
| `0x00629DF0` | anchor | Room-list entry 13 (stride 0x15C) | documented | Original tracker |
| `0x00629F4C` | anchor | Room-list entry 14 (stride 0x15C) | documented | Original tracker |
| `0x0062A0A8` | anchor | Room-list entry 15 (stride 0x15C) | documented | Original tracker |
| `0x0062A204` | anchor | Room-list entry 16 (stride 0x15C) | documented | Original tracker |
| `0x0062A360` | anchor | Room-list entry 17 (stride 0x15C) | documented | Original tracker |
| `0x0062A4BC` | anchor | Room-list entry 18 (stride 0x15C) | documented | Original tracker |
| `0x0062A618` | anchor | Room-list entry 19 (stride 0x15C) | documented | Original tracker |
| `0x0062A774` | anchor | Room-list entry 20 (stride 0x15C) | documented | Original tracker |
| `0x0062DDF0` | u8 | Host/lobby state | documented | Original tracker |
| `0x0062DDF6` | u16 | Host-room scenario | documented | Original tracker |
| `0x0062E768` | u16 | Host-room countdown in seconds | documented | Original tracker |
| `0x00630D40` | anchor | SlotP1Start: lobby player anchor | documented | Original tracker |
| `0x006310E8` | anchor | SlotP2Start: lobby player anchor | documented | Original tracker |
| `0x00631490` | anchor | SlotP3Start: lobby player anchor | documented | Original tracker |
| `0x00631838` | anchor | SlotP4Start: lobby player anchor | documented | Original tracker |
| `0x006411E6` | u16 | Legacy host-room player count | documented | Original tracker |
| `0x007D7A90` | u8[128][4] | Ordered player slots per room; first slot is master, 255 means none | documented | Original tracker |
| `lobby player +0x0` | u8 | Name ID | documented | Original tracker |
| `lobby player +0x2` | u8 | NPC type | documented | Original tracker |
| `lobby player +0x6` | u8 | Enabled | documented | Original tracker |
| `room-list entry +0x0` | u16 | Room-list number | documented | Original tracker |
| `room-list entry +0x2` | u16 | Current player count | documented | Original tracker |
| `room-list entry +0x4` | u16 | Maximum player count | documented | Original tracker |
| `room-list entry +0xE` | u8 | Room status | documented | Original tracker |
| `room-list entry +0xF` | u8 | Password flag | documented | Original tracker |
| `room-list entry +0x14` | u16 | Room scenario ID | documented | Original tracker |
| `room-list entry +0x16` | u16 | Room version | documented | Original tracker |
| `room-list entry +0x18` | source constant | Room title offset; not read by the current reader | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
