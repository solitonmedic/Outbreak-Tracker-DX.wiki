# Puzzles

Puzzle selection bytes, codes and puzzle-specific timers.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

Selectors are interpreted by scenario and release. U.S. Ver2.162 changes puzzles; Japanese selector rules do not establish U.S. codes.

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0023BBA0` | u8 | Low byte of shared item/puzzle generator state | documented | Tracker / research |
| `0x0048AC13` | u8 | Below Freezing Point / The Hive code selector | documented | Tracker / research |
| `0x0048AC14` | u8 | Hellfire / Decisions, Decisions selector | documented | Tracker / research |
| `0x0048AC15` | u8 | Decisions, Decisions selector | documented | Tracker / research |
| `0x0048AC17` | u8 | Below Freezing Point chemical selector | documented | Tracker / research |
| `0x0048AC1A` | u16 | Hellfire room-availability value | documented | Tracker / research |
| `0x0048AC1B` | u8 | Legacy Pass5 value; interpretation unspecified | documented | Tracker / research |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x003244B8` | 1 bytes | Low byte of shared item/puzzle generator state | supported | Project research |
| `0x004B9A84` | 1 bytes | Decisions, Decisions selector (Pass3) | validated | Project research |
| `0x004B9A85` | 1 bytes | Decisions, Decisions selector (Pass6) | validated | Project research |
| `0x004B9A87` | 1 bytes | Pass2 state byte; U.S. puzzle meaning unconfirmed | supported | Project research |
| `0x007087E0` | u8[24] | Hive code digits: B2F and roof, each repeated three times | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x0024ADB0` | u8 | Desperate Times gas selector; Low byte of shared item/puzzle generator state | documented | Original tracker |
| `0x0048FE70` | u8 | Desperate Times ad-lib selector | documented | Original tracker |
| `0x0048FE76` | u8 | Underbelly ad-lib selector | documented | Original tracker |
| `0x0048FE7B` | u8 | Wild Things puzzle selector | documented | Original tracker |
| `0x0048FFFC` | u32 | Desperate Times gas flags | documented | Original tracker |
| `0x00490070` | u16 | Desperate Times code selector | documented | Original tracker |
| `0x00490072` | u8 | Desperate Times code selector | documented | Original tracker |
| `0x00490073` | u16 | Underbelly code selector | documented | Original tracker |
| `0x00490075` | u8 | Underbelly code selector | documented | Original tracker |
| `0x0049124E` | u16 | Desperate Times second fight timer | documented | Original tracker |
| `0x0049126C` | u32 | Desperate Times fight timer | documented | Original tracker |
| `0x00491270` | u32 | Desperate Times garage timer | documented | Original tracker |
| `0x00491278` | u32 | Desperate Times gas timer | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
