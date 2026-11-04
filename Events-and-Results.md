# Events and Results

Member Data events, completion flags and result counters.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

Event nodes are dynamically linked 24-byte records. Follow the header and node links; saved example node addresses are not fixed globals.

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003B84B4` | 4 bytes | Results Result Points | validated | Project research |
| `0x003B84F4` | 1 bytes | No-damage failure flag; 1 means failed (code-note interpretation) | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B84F5` | 1 bytes | No-weapon failure flag; 1 means failed (code-note interpretation) | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B84F6` | 1 bytes | Results Survivor | validated | Project research |
| `0x003B84F8` | 4 bytes | Results Completed Events | validated | Project research |
| `0x003B8505` | 1 bytes | Results New Best Points | supported | Project research |
| `0x003B8506` | 1 bytes | Results New Best Time | supported | Project research |
| `0x003B8507` | 1 bytes | Result rank byte (database alias: TimeRank) | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004B9C80` | 2 bytes | Files Collected | supported | Project research |
| `0x0056C810` | structure | Event Log Header | validated | Project research |
| `0x00814C68` | structure | Event Log Text Templates | supported | Project research |
| `event header +0x8` | u32 EE pointer | Newest Member Data event node | validated | Project research |
| `event header +0x10` | u32 EE pointer | Oldest Member Data event node | validated | Project research |
| `event node +0x0` | 4 bytes | Event Log Node Previous | validated | Project research |
| `event node +0x4` | 4 bytes | Event Log Node Next | validated | Project research |
| `event node +0x8` | 4 bytes | Event Log Node Ticks | validated | Project research |
| `event node +0xC` | 2 bytes | Event Log Node Value | validated | Project research |
| `event node +0xE` | 2 bytes | Event Log Node Kind | validated | Project research |
| `event node +0x10` | 2 bytes | Event Log Node Room | validated | Project research |
| `event node +0x12` | 2 bytes | Event Log Node Item | validated | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0038ADD4` | u32 | Result Points | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5762) |
| `0x00491188` | u8 × 4; stride 2 | Four coin counts summed by the reader | documented | Original tracker |
| `0x00491268` | u8 | Killed zombie count; Legacy Pass4 reader also reads two bytes at this counter | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
