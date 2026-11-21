# Update Hooks

The 78 real Ver2.162 patch sites.

[Memory Addresses](Memory-Addresses)

U.S. File 1, Ver2.162 only. These are the 78 sites identified by the update record table and checked jump targets. The earlier 181-jump scan also included the update’s own instructions and chance matches in data.

“Target” names the replacement routine when identified. For 21 sites, the patch location is known but its purpose remains unresolved. Main-executable originals were compared with the disc; overlay originals were not recovered in this research pass. Live behavior was not checked for every patch.

The container-header patch shares the payload base listed on [Release and Update](Release-and-Update); the other 77 sites are below. That page also has the loader, tables and option flags.

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x001C53F8` | main executable; 20 bytes | Code skipped or forced | DX notes |
| `0x001C6C2C` | main executable; 8 bytes | Network receive check; target 0x0036DCD8 | DX notes |
| `0x001C7334` | main executable; 8 bytes | Network receive check; target 0x0036E080 | DX notes |
| `0x001CC03C` | main executable; 4 bytes | Poll retry wrapper; target 0x00369500 | DX notes |
| `0x001CC094` | main executable; 4 bytes | Poll retry wrapper; target 0x00369500 | DX notes |
| `0x001F7160` | main executable; 8 bytes | Hook chain / loader; target 0x003698D0 | DX notes |
| `0x001F71F0` | main executable; 8 bytes | Hook chain / loader; target 0x00369888 | DX notes |
| `0x00252A18` | main executable; 8 bytes | Data / constant patch | DX notes |
| `0x0037D784` | game memory (0x34xxxx-0x38xxxx); 8 bytes | Nightmare Mode balance; target 0x0036831C | DX notes |
| `0x0057AE28` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C8B4 | DX notes |
| `0x0057FB10` | overlay (0x57xxxx-0x6Fxxxx); 16 bytes | Data / constant patch | DX notes |
| `0x00585574` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x00367D54 | DX notes |
| `0x00587520` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x005878F0` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x0036D280 | DX notes |
| `0x00587FA8` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C7E0 | DX notes |
| `0x00588E28` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room / lobby handling; target 0x0036D424 | DX notes |
| `0x00589648` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C794 | DX notes |
| `0x00589674` | overlay (0x57xxxx-0x6Fxxxx); 12 bytes | Purpose unresolved; target 0x0036D3FC | DX notes |
| `0x00589678` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x0036D3FC | DX notes |
| `0x00589D18` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x0036D3BC | DX notes |
| `0x0058A600` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C680 | DX notes |
| `0x0058A7F4` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C690 | DX notes |
| `0x0058B080` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x00368180 | DX notes |
| `0x0058CB44` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x00367B88 | DX notes |
| `0x00592170` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x01FBF200 | DX notes |
| `0x00599C94` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room / lobby handling; target 0x0036D4D4 | DX notes |
| `0x00599F20` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room / lobby handling; target 0x0036D46C | DX notes |
| `0x0059A18C` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room / lobby handling; target 0x0036D544 | DX notes |
| `0x0059B538` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x005B22E8` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Nightmare Mode balance; target 0x003682CC | DX notes |
| `0x005CBA84` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x005CBD3C` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x0036A2CC | DX notes |
| `0x005CCD38` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x005CDF78` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Room options (Duplicate Characters, Nightmare Mode); target 0x0036C80C | DX notes |
| `0x005CF4D4` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Difficulty label; target 0x0036D594 | DX notes |
| `0x005CF708` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Difficulty label; target 0x0036D5F4 | DX notes |
| `0x005D28CC` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x005DD5E4` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x005EB4E4` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x01FBE800 | DX notes |
| `0x005EB798` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Temporary self-patch; target 0x0036ED10 | DX notes |
| `0x005F14E8` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x00367B5C | DX notes |
| `0x005FF9C4` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x01FBC248 | DX notes |
| `0x00600C00` | overlay (0x57xxxx-0x6Fxxxx); 12 bytes | Code skipped or forced; target 0x00600C38 | DX notes |
| `0x00600D48` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Slot data copy | DX notes |
| `0x00600D54` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Slot data copy; target 0x00368080 | DX notes |
| `0x00600D74` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Slot data copy | DX notes |
| `0x00600D80` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Slot data copy; target 0x00368080 | DX notes |
| `0x00604908` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x00604BE4` | overlay (0x57xxxx-0x6Fxxxx); 12 bytes | Data / constant patch | DX notes |
| `0x00604C04` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x00604C48` | overlay (0x57xxxx-0x6Fxxxx); 12 bytes | Data / constant patch | DX notes |
| `0x00609750` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Code skipped or forced | DX notes |
| `0x0060A63C` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x006207F4` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x0063ACA0` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x00368BC4 | DX notes |
| `0x0065EBD8` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x00367CC8 | DX notes |
| `0x00660498` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Nightmare Mode balance; target 0x003683EC | DX notes |
| `0x00660798` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Nightmare Mode balance; target 0x003683AC | DX notes |
| `0x00660FE8` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Nightmare Mode balance; target 0x00368228 | DX notes |
| `0x0066317C` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x00664F78` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x00369490 | DX notes |
| `0x006651F0` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Item / action filter; target 0x0036D034 | DX notes |
| `0x0066835C` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Nightmare Mode balance; target 0x0036823C | DX notes |
| `0x0066B68C` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Purpose unresolved; target 0x0036E9F4 | DX notes |
| `0x0066B7B8` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Item / action filter; target 0x00369DD0 | DX notes |
| `0x006729DE` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Data / constant patch | DX notes |
| `0x00678EFC` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Item / action filter; target 0x0036A024 | DX notes |
| `0x0067F0C0` | overlay (0x57xxxx-0x6Fxxxx); 8 bytes | Item / action filter; target 0x0036EED4 | DX notes |
| `0x0068DAC4` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x01FBFA00 | DX notes |
| `0x0068DB0C` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Code skipped or forced | DX notes |
| `0x0069652C` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x003690D0 | DX notes |
| `0x00696554` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x00368880 | DX notes |
| `0x006D8274` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x01FBC3E4 | DX notes |
| `0x006E1A08` | overlay (0x57xxxx-0x6Fxxxx); 4 bytes | Purpose unresolved; target 0x0036AD80 | DX notes |
| `0x01FBBBDC` | payload edge; 4 bytes | Integrity check; target 0x0036A380 | DX notes |
| `0x01FBBCC8` | payload edge; 4 bytes | Integrity check; target 0x0036A380 | DX notes |
| `0x01FBBCE4` | payload edge; 4 bytes | Purpose unresolved; target 0x01FD36A0 | DX notes |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
