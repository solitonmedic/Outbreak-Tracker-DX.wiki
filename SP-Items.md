# SP Items

SP collection counters, item IDs and room records.

[Memory Addresses](Memory-Addresses)

SP records belong to the loaded room. The list pointers are on [Items](Items). Collection also depends on the game's other item checks.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BB28` | 1 byte | SP set selector: bit 1 set = A, clear = B | DX notes |
| `0x0048AEA9` | u8 | Collected SP count | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x0048BE02` | u16[8] | Current-run collected SP IDs | DX notes |
| `0x006E3860` | u8[16] | SP choice table; index = difficulty × 4 + (selector & 3) | DX notes |
| `SP record +0x0` | i32[8] | Four XY corners of the SP interaction area | DX notes |
| `SP record +0x28` | u32 EE pointer | Next record | DX notes |
| `SP record +0x2C` | u32 EE pointer | Previous record | DX notes |
| `SP record +0x30` | u8 | Record class; SP records use class 5 | DX notes |
| `SP record +0x3C` | u8 | Enabled flag; cleared on collection | DX notes |
| `SP record +0x52` | u16 | SP tag; mask 0x3FFF for ID | DX notes |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x002B8DE8` | 1 byte | SP set selector: bit 1 set = A, clear = B | DX notes |
| `0x0031FB84` | bitset; 260 IDs | SP collection history bits | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x003B6D6C` | u32 code pointer | SP dialog function slot | DX notes |
| `0x003B6DB0` | u32 | Active SP dialog ID | DX notes |
| `0x003B6DB4` | u32 EE pointer | Active SP dialog object | DX notes |
| `0x004B9D19` | u8 | Collected SP count | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5761) |
| `0x004BAC72` | u16[8] | Current-run collected SP IDs | DX notes |
| `0x00717820` | u8[16] | SP choice table; index = difficulty × 4 + (selector & 3) | DX notes |
| `SP record +0x0` | i32[8] | Four XY corners of the SP interaction area | DX notes |
| `SP record +0x28` | u32 EE pointer | Next record | DX notes |
| `SP record +0x2C` | u32 EE pointer | Previous record | DX notes |
| `SP record +0x30` | u8 | Record class; SP records use class 5 | DX notes |
| `SP record +0x3C` | u8 | Enabled flag; cleared on collection | DX notes |
| `SP record +0x52` | u16 | SP tag; mask 0x3FFF for ID | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0038968C` | u32 code pointer | SP dialog function pointer | DX notes |
| `0x003896D0` | u32 | Active SP dialog ID | DX notes |
| `0x003896D4` | u32 EE pointer | Active SP dialog object | DX notes |
| `0x00490109` | u8 | Collected SP count | DX notes; [BahamutVoid](https://retroachievements.org/codenotes.php?g=5762) |
| `0x00491166` | u16[8]; stride 2 | Collected SP IDs | DX notes |
| `SP record +0x0` | i32[8] | Four corners of the SP interaction area | DX notes |
| `SP record +0x28` | u32 EE pointer | Next SP record | DX notes |
| `SP record +0x2C` | u32 EE pointer | Previous SP record | DX notes |
| `SP record +0x30` | u8 dispatch class = 5 | SP record class | DX notes |
| `SP record +0x3C` | u8 | SP record enabled flag | DX notes |
| `SP record +0x44` | float32 | SP reference X coordinate | DX notes |
| `SP record +0x48` | float32 | SP reference height | DX notes |
| `SP record +0x4C` | float32 | SP reference map Y coordinate | DX notes |
| `SP record +0x52` | u16 | SP tag; bit 0x4000, ID mask 0x1FFF; exclude 0x8000 / 0xFFFF | DX notes |

Sources: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). [Credits](Memory-Addresses#credits).
