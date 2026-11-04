# Puzzles

Puzzle codes, selectors and timers.

[Memory Addresses](Memory-Addresses)

Puzzle values depend on the scenario and release. Ver2.162 changes some U.S. puzzles.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BBA0` | u8 | Low byte of the shared item and puzzle generator | Tracker / DX notes |
| `0x0048AC13` | u8 | Below Freezing Point / The Hive code selector | Tracker / DX notes |
| `0x0048AC14` | u8 | Hellfire / Decisions, Decisions selector | Tracker / DX notes |
| `0x0048AC15` | u8 | Decisions, Decisions selector | Tracker / DX notes |
| `0x0048AC17` | u8 | Below Freezing Point chemical selector | Tracker / DX notes |
| `0x0048AC1A` | u16 | Hellfire room-availability value | Tracker / DX notes |
| `0x0048AC1B` | u8 | Legacy Pass5 value | Tracker / DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x003244B8` | 1 byte | Low byte of the shared item and puzzle generator | DX notes |
| `0x004B9A84` | 1 byte | Decisions, Decisions selector (Pass3) | DX notes |
| `0x004B9A85` | 1 byte | Decisions, Decisions selector (Pass6) | DX notes |
| `0x004B9A87` | 1 byte | Pass2 state byte | DX notes |
| `0x007087E0` | u8[24] | The Hive B2F and roof codes; four digits each, with three copies of each code | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0024ADB0` | u8 | Desperate Times gas selector; shares the low byte of the puzzle generator | Tracker |
| `0x0048FE70` | u8 | Desperate Times ad-lib selector | Tracker |
| `0x0048FE76` | u8 | Underbelly ad-lib selector | Tracker |
| `0x0048FE7B` | u8 | Wild Things puzzle selector | Tracker |
| `0x0048FFFC` | u32 | Desperate Times gas flags | Tracker |
| `0x00490070` | u16 | Desperate Times code selector | Tracker |
| `0x00490072` | u8 | Desperate Times code selector | Tracker |
| `0x00490073` | u16 | Underbelly code selector | Tracker |
| `0x00490075` | u8 | Underbelly code selector | Tracker |
| `0x0049124E` | u16 | Desperate Times second fight timer | Tracker |
| `0x0049126C` | u32 | Desperate Times fight timer | Tracker |
| `0x00491270` | u32 | Desperate Times garage timer | Tracker |
| `0x00491278` | u32 | Desperate Times gas timer | Tracker |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
