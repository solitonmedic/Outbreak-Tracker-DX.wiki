# Release and Update

Game release markers and Ver2.162 update settings.

[Memory Addresses](Memory-Addresses)

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x002321B3` | u8 | Japanese File 1 marker; expected byte 0x53 | DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00250510` | ASCII[12] | U.S. File 1 release marker: BASLUS-20765 plus a null terminator | DX notes |
| `0x003243F2` | byte | Update feature flag; 1 when the update is loaded | DX notes |
| `0x00367080` | ASCII[9] | Ver2.162 tag: BIO-V1-2c | DX notes |
| `0x003672F0` | text | Version text '2.162' | DX notes |
| `0x00367304` | text | Version text '2.162' | DX notes |
| `0x00368860` | word | Cached Nightmare Mode setting | DX notes |
| `0x0036D080` | text | Duplicate Characters menu label | DX notes |
| `0x0036D09C` | text | Nightmare Mode menu label | DX notes |
| `0x0036E070` | record | PLA1 frame timing record: tag, flags and previous float value | DX notes |
| `0x0036E980` | text | Difficulty names: Easy, Normal, Hard, Very Hard (16 bytes each) | DX notes |
| `0x00645463` | byte | Duplicate Characters menu value | DX notes |
| `0x00645464` | byte | Nightmare Mode menu value | DX notes |
| `0x00679354` | word | Room settings: bit 28 enables Duplicate Characters; bit 18 enables Nightmare Mode | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023DFD3` | u8 | Japanese File 2 marker; expected byte 0x53 | Tracker |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
