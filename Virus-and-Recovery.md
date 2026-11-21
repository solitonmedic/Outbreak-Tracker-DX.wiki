# Virus and Recovery

Virus counters, infection limits and recovery timers.

[Memory Addresses](Memory-Addresses)

Player offsets use the bases on [Players](Players).

Virus percentage = raw infection ÷ character maximum × 100. Timer units are unspecified unless listed.

Japanese File 2 online human partners send four infection bands: below 50%, 50–<80%, 80–<90%, and 90% upward. The receiver reconstructs 0/50/80/90% of the character maximum, then adds 5 to the raw counter. An apparent 0.00% partner reading can therefore mean anything below 50%. Local infection still uses the exact counter.

The band conversion was traced in disc code; saved online samples exercised only the lowest band. File 1 has not been checked for this behavior.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x006E6C70` | i32 entries; stride 4 | Infection maximum indexed by character type | Tracker / DX notes |
| `player +0xBAC` | i32 | Raw infection counter | Tracker |
| `player +0xBB6` | u16 | Anti-virus timer | Tracker |
| `player +0xBB8` | u16 | Anti-virus G timer | Tracker |
| `player +0xBBA` | u16 | Herb effect timer | Tracker |
| `player +0xC5A` | u16 | Bleeding timer | Tracker |

## U.S. File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x004A67DC` | 4 bytes; stride 0x10E0; 4 elements | Raw infection counter | DX notes |
| `0x004A67E8` | 2 bytes; stride 0x10E0; 4 elements | Anti-virus G timer | DX notes |
| `0x004A67EA` | 2 bytes; stride 0x10E0; 4 elements | Herb effect timer | DX notes |
| `0x004A688A` | 2 bytes; stride 0x10E0; 4 elements | Bleeding timer | DX notes |
| `0x0071ADB0` | i32[12]; stride 4 (first eight main characters) | Infection maximum indexed by character type | DX notes |

## Japanese File 2

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x00728500` | i32 entries; stride 4 | Infection maximum indexed by character type | Tracker |
| `player +0xBC4` | i32 | Raw infection counter | Tracker |
| `player +0xBCA` | u16 | Anti-virus timer | Tracker |
| `player +0xBCE` | u16 | Herb effect timer | Tracker |
| `player +0xC6A` | u16 | Bleeding timer | Tracker |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
