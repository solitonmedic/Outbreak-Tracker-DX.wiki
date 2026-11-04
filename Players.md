# Players

Player identity, health, position, status and attributes.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x00476DD0` | anchor | Player 1 anchor; four slots, stride 0x10E0 | documented | Original tracker |
| `0x00477EB0` | anchor | Player 2 anchor; four slots, stride 0x10E0 | documented | Original tracker |
| `0x00478F90` | anchor | Player 3 anchor; four slots, stride 0x10E0 | documented | Original tracker |
| `0x0047A070` | anchor | Player 4 anchor; four slots, stride 0x10E0 | documented | Original tracker |
| `player +0x0` | u8 | Player enabled flag | documented | Original tracker |
| `player +0x1` | u8 | Player in-game flag | documented | Original tracker |
| `player +0x38` | f32 | Horizontal X coordinate | documented | Original tracker |
| `player +0x40` | f32 | Horizontal map Y coordinate | documented | Original tracker |
| `player +0x50` | f32 | Forward map Y component; offline geometry evidence | supported | Project research |
| `player +0x70` | f32 | Forward map X component; offline geometry evidence | supported | Project research |
| `player +0xB4` | f32 | Character size | documented | Original tracker |
| `player +0x1E2` | u16 | Player room ID | documented | Original tracker |
| `player +0x544` | u16 | Current HP | documented | Original tracker |
| `player +0x546` | u16 | Maximum HP | documented | Original tracker |
| `player +0xB98` | u8 | Character type | documented | Original tracker |
| `player +0xBA0` | u8 | Character status | documented | Original tracker |
| `player +0xBB0` | f32 | Critical bonus | documented | Original tracker |
| `player +0xBB4` | u8 | Character name ID | documented | Original tracker |
| `player +0xBC0` | f32 | Movement speed | documented | Original tracker |
| `player +0xBC4` | f32 | Attack power | documented | Original tracker |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x004A5C30` | 1 bytes; stride 0x000010E0; 4 elements | Player enabled flag / player-array anchor; four slots | validated | Project research |
| `0x004A5C31` | 1 bytes; stride 0x000010E0; 4 elements | Player In Game | supported | Project research |
| `0x004A5C68` | 4 bytes; stride 0x000010E0; 4 elements | Player Position X | supported | Project research |
| `0x004A5C70` | 4 bytes; stride 0x000010E0; 4 elements | Player Position Y | supported | Project research |
| `0x004A5CE4` | 4 bytes; stride 0x000010E0; 4 elements | Player Size | supported | Project research |
| `0x004A5E12` | 2 bytes; stride 0x000010E0; 4 elements | Player Room ID | validated | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004A6174` | 2 bytes; stride 0x000010E0; 4 elements | Player HP | validated | Project research |
| `0x004A6176` | 2 bytes; stride 0x000010E0; 4 elements | Player Max HP | supported | Project research |
| `0x004A67C8` | 1 bytes; stride 0x000010E0; 4 elements | Player Character Type | validated | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004A67CB` | 1 bytes | Player Animation Sequence | supported | Project research |
| `0x004A67D0` | 1 bytes; stride 0x000010E0; 4 elements | Player Status | supported | Project research |
| `0x004A67D1` | 1 bytes | Player State Flag1 | supported | Project research |
| `0x004A67D2` | 1 bytes | Player State Flag2 | supported | Project research |
| `0x004A67D3` | 1 bytes | Player State Flag3 | supported | Project research |
| `0x004A67D8` | 4 bytes | Player Speed2 | supported | Project research |
| `0x004A67E4` | 1 bytes; stride 0x000010E0; 4 elements | Player Name ID | supported | Project research |
| `0x004A67F0` | 4 bytes; stride 0x000010E0; 4 elements | Player Speed | validated | Project research |
| `0x004A67F4` | 4 bytes; stride 0x000010E0; 4 elements | Player Power | validated | Project research |
| `0x004A68E0` | 4 bytes | Player Walk Through Walls A | supported | Project research |
| `player +0x50` | f32 | Forward map Y component; offline geometry evidence | supported | Project research |
| `player +0x70` | f32 | Forward map X component; offline geometry evidence | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0047BD30` | anchor | Player 1 anchor; four slots, stride 0x1100 | documented | Original tracker |
| `0x0047CE30` | anchor | Player 2 anchor; four slots, stride 0x1100 | documented | Original tracker |
| `0x0047DF30` | anchor | Player 3 anchor; four slots, stride 0x1100 | documented | Original tracker |
| `0x0047F030` | anchor | Player 4 anchor; four slots, stride 0x1100 | documented | Original tracker |
| `player +0x0` | u8 | Player enabled flag | documented | Original tracker |
| `player +0x1` | u8 | Player in-game flag | documented | Original tracker |
| `player +0x38` | f32 | Horizontal X coordinate | documented | Original tracker |
| `player +0x3C` | float32 height | Player Position Z | supported | Project research |
| `player +0x40` | f32 | Horizontal map Y coordinate | documented | Original tracker |
| `player +0x50` | f32 | Horizontal rotation matrix component; forward map X uses +0x70, forward map Y uses +0x50 | supported | Project research |
| `player +0x58` | f32 | Horizontal rotation matrix component; forward map X uses +0x70, forward map Y uses +0x50 | supported | Project research |
| `player +0x70` | f32 | Horizontal rotation matrix component; forward map X uses +0x70, forward map Y uses +0x50 | supported | Project research |
| `player +0x78` | f32 | Horizontal rotation matrix component; forward map X uses +0x70, forward map Y uses +0x50 | supported | Project research |
| `player +0xB4` | f32 | Character size | documented | Original tracker |
| `player +0x1E2` | u16 | Player room ID | documented | Original tracker |
| `player +0x540` | u16 | Current HP | documented | Original tracker |
| `player +0x542` | u16 | Maximum HP | documented | Original tracker |
| `player +0xBB0` | u8 | Character type | documented | Original tracker |
| `player +0xBB8` | u8 | Character status | documented | Original tracker |
| `player +0xBC8` | u8 | Character name ID | documented | Original tracker |
| `player +0xBD4` | f32 | Critical bonus | documented | Original tracker |
| `player +0xBD8` | f32 | Movement speed | documented | Original tracker |
| `player +0xBDC` | f32 | Attack power | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
