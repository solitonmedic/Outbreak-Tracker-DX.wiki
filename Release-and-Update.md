# Release and Update

Game release markers and Ver2.162 update settings.

[Memory Addresses](Memory-Addresses)

A retail version string does not identify the installed community update. Overlay addresses are meaningful only while the relevant module is loaded.

These Ver2.162 locations come from code and saved runs. Duplicate Characters has positive enabled-state evidence; Nightmare Mode was off in the checked U.S. runs, so its enabled behavior still needs a run. See [Update Hooks](Update-Hooks) for the patch sites.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x002321B3` | u8 | Japanese File 1 marker; expected byte 0x53 | DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00250510` | ASCII[12] | U.S. File 1 release marker: BASLUS-20765 plus a null terminator | DX notes |
| `0x003243F2` | byte | Update feature flag; 1 when the update is loaded | DX notes |
| `0x0035F08C` | patch records | Ver2.162 patch record table; second copy is 0x8000 higher | DX notes |
| `0x00367080` | ASCII[9] | Ver2.162 tag: BIO-V1-2c | DX notes |
| `0x0036708C` | patch records | Second copy of the patch record table | DX notes |
| `0x003672F0` | text | Version text '2.162' | DX notes |
| `0x00367304` | text | Version text '2.162' | DX notes |
| `0x00368860` | word | Cached Nightmare Mode setting | DX notes |
| `0x0036D080` | text | Duplicate Characters menu label | DX notes |
| `0x0036D09C` | text | Nightmare Mode menu label | DX notes |
| `0x0036D690` | MIPS code | Ver2.162 loader | DX notes |
| `0x0036E070` | record | PLA1 frame timing record: tag, flags and previous float value | DX notes |
| `0x0036E980` | text | Difficulty names: Easy, Normal, Hard, Very Hard (16 bytes each) | DX notes |
| `0x00645463` | byte | Duplicate Characters menu value | DX notes |
| `0x00645464` | byte | Nightmare Mode menu value | DX notes |
| `0x00679354` | word | Room settings: bit 28 enables Duplicate Characters; bit 18 enables Nightmare Mode | DX notes |
| `0x01FBBC00` | OSAS container | Loaded OSAA.BIN container; body starts 0x400 bytes later; Integrity check; target 0x0036A380 | DX notes |
| `0x01FBC000` | payload | HV42 payload body; the loader can clear its first word | DX notes |
| `0x01FD3820` | 4-word records | Hook-integrity table | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023DFD3` | u8 | Japanese File 2 marker; expected byte 0x53 | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
