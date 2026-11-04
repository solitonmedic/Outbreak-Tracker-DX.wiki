# SP Items

Special item collection state and loaded-room interaction records.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

The shared list pointers are on [Items](Items). Records belong to the loaded room; enabled records alone do not prove collection eligibility.

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0023BB28` | 1 bytes | SP set selector: bit 1 set = A, clear = B | supported | Project research |
| `0x0048AEA9` | u8 | Collected SP count | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x0048BE02` | u16[8] | Current-run collected SP IDs | supported | Project research |
| `0x006E3860` | u8[16] | SP choice table indexed by difficulty × 4 + (selector & 3) | supported | Project research |
| `SP record +0x0` | i32[8] | Four XY interaction polygon corners | supported | Project research |
| `SP record +0x28` | u32 EE pointer | Next record | supported | Project research |
| `SP record +0x2C` | u32 EE pointer | Previous record | supported | Project research |
| `SP record +0x30` | u8 | Record class; SP records use class 5 | supported | Project research |
| `SP record +0x3C` | u8 | Enabled flag; cleared on collection | supported | Project research |
| `SP record +0x52` | u16 | SP tag; mask 0x3FFF for ID | supported | Project research |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x002B8DE8` | 1 bytes | SP set selector: bit 1 set = A, clear = B | supported | Project research |
| `0x0031FB84` | bitset; 260 IDs | SP collection history; memory-card persistence untested | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B6D6C` | u32 code pointer | SP dialog function slot | supported | Project research |
| `0x003B6DB0` | u32 | Active SP dialog ID | supported | Project research |
| `0x003B6DB4` | u32 EE pointer | Active SP dialog object | supported | Project research |
| `0x004B9D19` | u8 | Collected SP count | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004BAC72` | u16[8] | Current-run collected SP IDs | supported | Project research |
| `0x00717820` | u8[16] | SP choice table indexed by difficulty × 4 + (selector & 3) | supported | Project research |
| `SP record +0x0` | i32[8] | Four XY interaction polygon corners | supported | Project research |
| `SP record +0x28` | u32 EE pointer | Next record | supported | Project research |
| `SP record +0x2C` | u32 EE pointer | Previous record | supported | Project research |
| `SP record +0x30` | u8 | Record class; SP records use class 5 | supported | Project research |
| `SP record +0x3C` | u8 | Enabled flag; cleared on collection | supported | Project research |
| `SP record +0x52` | u16 | SP tag; mask 0x3FFF for ID | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0038968C` | u32 code pointer | SP Dialog Function Slot | supported | Project research |
| `0x003896D0` | u32 | SP Dialog Id | supported | Project research |
| `0x003896D4` | u32 EE pointer | SP Dialog Object | supported | Project research |
| `0x00490109` | u8 | SP Count | supported | Project research; [BahamutVoid (note)](https://retroachievements.org/codenotes.php?g=5762) |
| `0x00491166` | u16[8]; stride 2 | SP Collected Ids | supported | Project research |
| `SP record +0x0` | i32[8] | SP record Polygon | supported | Project research |
| `SP record +0x28` | u32 EE pointer | SP record Next | supported | Project research |
| `SP record +0x2C` | u32 EE pointer | SP record Previous | supported | Project research |
| `SP record +0x30` | u8 dispatch class = 5 | SP record Class | supported | Project research |
| `SP record +0x3C` | u8 | SP record Enabled | supported | Project research |
| `SP record +0x44` | float32 | SP record Reference X | supported | Project research |
| `SP record +0x48` | float32 | SP record Vertical | supported | Project research |
| `SP record +0x4C` | float32 | SP record Reference Map Y | supported | Project research |
| `SP record +0x52` | u16 | SP tag; bit 0x4000, ID mask 0x1FFF; exclude 0x8000 / 0xFFFF | supported | Project research |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
