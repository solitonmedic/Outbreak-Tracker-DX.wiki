# Release and Update

Release identification and community update variables.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x002321B3` | u8 | Japanese File 1 marker; expected byte 0x53 | documented | Project research |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x00250510` | ASCII[12] | U.S. File 1 marker BASLUS-20765 including terminator | supported | Project research |
| `0x003243F2` | byte | Update feature gate (always 1 once the update is loaded) | supported | Project research |
| `0x00367080` | ASCII[9] | Community update tag BIO-V1-2c (reader checks nine bytes) | supported | Project research |
| `0x003672F0` | text | Version text '2.162' | validated | Project research |
| `0x00367304` | text | Version text '2.162' | validated | Project research |
| `0x00368860` | word | Nightmare Mode active (cached) | validated | Project research |
| `0x0036D080` | text | Duplicate Characters menu label | validated | Project research |
| `0x0036D09C` | text | Nightmare Mode menu label | validated | Project research |
| `0x0036E070` | record | 'PLA1' frame-time record: tag, flag, last float, valid flag | supported | Project research |
| `0x0036E980` | text | Difficulty names: Easy, Normal, Hard, Very Hard (16 bytes each) | validated | Project research |
| `0x00645463` | byte | Duplicate Characters menu value | supported | Project research |
| `0x00645464` | byte | Nightmare Mode menu value | supported | Project research |
| `0x00679354` | word | Room flags word (local copy): bit 28 Duplicate Characters, bit 18 Nightmare Mode | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0023DFD3` | u8 | Japanese File 2 marker; expected byte 0x53 | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
