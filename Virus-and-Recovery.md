# Virus and Recovery

Infection values and recovery effect timers.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

Offsets use the player anchors on [Players](Players).

Displayed virus percentage = raw infection ÷ the character-type maximum × 100. It is calculated, rather than stored as a percentage. Timer units are unspecified unless stated.

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x006E6C70` | i32 entries; stride 4 | Infection maximum indexed by character type | documented | Tracker / research |
| `player +0xBAC` | i32 | Raw infection counter | documented | Original tracker |
| `player +0xBB6` | u16 | Anti-virus timer | documented | Original tracker |
| `player +0xBB8` | u16 | Anti-virus G timer | documented | Original tracker |
| `player +0xBBA` | u16 | Herb effect timer | documented | Original tracker |
| `player +0xC5A` | u16 | Bleeding timer | documented | Original tracker |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x004A67DC` | 4 bytes; stride 0x000010E0; 4 elements | Player Virus Raw | validated | Project research |
| `0x004A67E8` | 2 bytes; stride 0x000010E0; 4 elements | Player Anti Virus GTime | validated | Project research |
| `0x004A67EA` | 2 bytes; stride 0x000010E0; 4 elements | Player Herb Time | validated | Project research |
| `0x004A688A` | 2 bytes; stride 0x000010E0; 4 elements | Player Bleed Time | validated | Project research |
| `0x0071ADB0` | i32[12]; stride 4 (first eight main characters) | Infection maximum indexed by character type | validated | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x00728500` | i32 entries; stride 4 | Infection maximum indexed by character type | documented | Original tracker |
| `player +0xBC4` | i32 | Raw infection counter | documented | Original tracker |
| `player +0xBCA` | u16 | Anti-virus timer | documented | Original tracker |
| `player +0xBCE` | u16 | Herb effect timer | documented | Original tracker |
| `player +0xC6A` | u16 | Bleeding timer | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
