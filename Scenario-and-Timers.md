# Scenario and Timers

Scenario identity, difficulty, state and countdowns.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003065AA` | u16 | Current scenario ID | documented | Tracker / research |
| `0x0048BF60` | u8 | Scenario/clear state | documented | Tracker / research |
| `0x0048BF78` | u32 | Scenario clock, 30 ticks per second | documented | Tracker / research |
| `0x0048C01A` | u8 | Current difficulty | documented | Tracker / research |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003243DA` | 2 bytes | Scenario ID | validated | Project research |
| `0x004BADD0` | 1 bytes | Scenario/clear state | validated | Project research |
| `0x004BADE8` | 4 bytes | Scenario clock, 30 ticks per second | validated | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004BAE8A` | 1 bytes | Difficulty | validated | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003137BA` | u16 | Current scenario ID | documented | Original tracker |
| `0x00491248` | u16 | Wild Things countdown | documented | Original tracker |
| `0x00491254` | source constant | Flashback timer constant; not read by current reader | documented | Original tracker |
| `0x00491256` | u16 | Escape countdown | documented | Original tracker |
| `0x004912A0` | u8 | Scenario/clear state | documented | Original tracker |
| `0x004912B8` | u32 | Scenario clock, 30 ticks per second | documented | Original tracker; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5762) |
| `0x0049135A` | u8 | Current difficulty | documented | Original tracker; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5762) |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
