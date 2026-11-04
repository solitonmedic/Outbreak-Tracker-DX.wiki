# Enemies

Enemy slots, health, identity and list records.

[Memory Addresses](Memory-Addresses) · [Release conventions](Memory-Addresses#conventions)

## Japanese File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x00420000` | anchor | Enemy slot 1 anchor | documented | Original tracker |
| `0x00420D90` | anchor | Enemy slot 2 anchor | documented | Original tracker |
| `0x00421B20` | anchor | Enemy slot 3 anchor | documented | Original tracker |
| `0x004228B0` | anchor | Enemy slot 4 anchor | documented | Original tracker |
| `0x00423640` | anchor | Enemy slot 5 anchor | documented | Original tracker |
| `0x004243D0` | anchor | Enemy slot 6 anchor | documented | Original tracker |
| `0x00425160` | anchor | Enemy slot 7 anchor | documented | Original tracker |
| `0x00425EF0` | anchor | Enemy slot 8 anchor | documented | Original tracker |
| `0x00426C80` | anchor | Enemy slot 9 anchor | documented | Original tracker |
| `0x00427A10` | anchor | Enemy slot 10 anchor | documented | Original tracker |
| `0x004287A0` | anchor | Enemy slot 11 anchor | documented | Original tracker |
| `0x00429530` | anchor | Enemy slot 12 anchor | documented | Original tracker |
| `0x0071A030` | 96-byte entries | Enemy list, 80 entries | documented | Original tracker |
| `enemy +0x0` | u8 | Enemy enabled flag | documented | Original tracker |
| `enemy +0x1` | u8 | Enemy in-game flag | documented | Original tracker |
| `enemy +0x3` | u8 | Enemy name ID | documented | Original tracker |
| `enemy +0x32` | source constant | Enemy status offset; not read by the current reader | documented | Original tracker |
| `enemy +0x544` | u16 | Current enemy HP | documented | Original tracker |
| `enemy +0x546` | u16 | Maximum enemy HP | documented | Original tracker |
| `enemy +0xBBA` | u8 | Enemy type | documented | Original tracker |
| `enemy-list entry +0x0` | u8 | Enemy number | documented | Original tracker |
| `enemy-list entry +0x1` | u8 | Enemy list flag | documented | Original tracker |
| `enemy-list entry +0x2` | u8 | Enemy name ID | documented | Original tracker |
| `enemy-list entry +0x3` | u8 | Enemy type | documented | Original tracker |
| `enemy-list entry +0x1C` | u16 | Enemy HP | documented | Original tracker |
| `enemy-list entry +0x1E` | u16 | Maximum enemy HP | documented | Original tracker |
| `enemy-list entry +0x22` | u8 | Room ID | documented | Original tracker |
| `enemy-list entry +0x45` | u8 | Enemy status | documented | Original tracker |

## U.S. File 1

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x00458390` | 1 bytes; stride -0x0000D90; 12 elements | Enemy Enabled | validated | Project research |
| `0x00458391` | 1 bytes; stride -0x0000D90; 12 elements | Enemy In Game | validated | Project research |
| `0x00458393` | 1 bytes; stride -0x0000D90; 12 elements | Enemy Name ID | supported | Project research |
| `0x004588D4` | 2 bytes; stride -0x0000D90; 12 elements | Enemy HP | validated | Project research |
| `0x004588D6` | 2 bytes; stride -0x0000D90; 12 elements | Enemy Max HP | validated | Project research |
| `0x00458F4A` | 1 bytes; stride -0x0000D90; 12 elements | Enemy Type | validated | Project research |
| `0x0074F250` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Number | validated | Project research |
| `0x0074F251` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Flag | supported | Project research |
| `0x0074F252` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Name ID | validated | Project research |
| `0x0074F253` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Type | validated | Project research |
| `0x0074F26C` | 2 bytes; stride 0x00000060; 80 elements | Enemy List HP | validated | Project research |
| `0x0074F26E` | 2 bytes; stride 0x00000060; 80 elements | Enemy List Max HP | validated | Project research |
| `0x0074F272` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Room ID | validated | Project research |
| `0x0074F295` | 1 bytes; stride 0x00000060; 80 elements | Enemy List Status | supported | Project research |

## Japanese File 2

| Address / offset | Storage | Meaning | Status | Credit |
| --- | --- | --- | --- | --- |
| `0x004245D0` | anchor | Enemy slot 1 anchor | documented | Original tracker |
| `0x00425380` | anchor | Enemy slot 2 anchor | documented | Original tracker |
| `0x00426130` | anchor | Enemy slot 3 anchor | documented | Original tracker |
| `0x00426EE0` | anchor | Enemy slot 4 anchor | documented | Original tracker |
| `0x00427C90` | anchor | Enemy slot 5 anchor | documented | Original tracker |
| `0x00428A40` | anchor | Enemy slot 6 anchor | documented | Original tracker |
| `0x004297F0` | anchor | Enemy slot 7 anchor | documented | Original tracker |
| `0x0042A5A0` | anchor | Enemy slot 8 anchor | documented | Original tracker |
| `0x0042B350` | anchor | Enemy slot 9 anchor | documented | Original tracker |
| `0x0042C100` | anchor | Enemy slot 10 anchor | documented | Original tracker |
| `0x0042CEB0` | anchor | Enemy slot 11 anchor | documented | Original tracker |
| `0x0042DC60` | anchor | Enemy slot 12 anchor | documented | Original tracker |
| `0x00760630` | 96-byte entries | Enemy list, 80 entries | documented | Original tracker |
| `enemy +0x0` | u8 | Enemy enabled flag | documented | Original tracker |
| `enemy +0x1` | u8 | Enemy in-game flag | documented | Original tracker |
| `enemy +0x3` | u8 | Enemy name ID | documented | Original tracker |
| `enemy +0x32` | source constant | Enemy status offset; not read by the current reader | documented | Original tracker |
| `enemy +0x540` | u16 | Current enemy HP | documented | Original tracker |
| `enemy +0x542` | u16 | Maximum enemy HP | documented | Original tracker |
| `enemy +0xBD2` | u8 | Enemy type | documented | Original tracker |
| `enemy-list entry +0x0` | u8 | Enemy number | documented | Original tracker |
| `enemy-list entry +0x1` | u8 | Enemy list flag | documented | Original tracker |
| `enemy-list entry +0x2` | u8 | Enemy name ID | documented | Original tracker |
| `enemy-list entry +0x3` | u8 | Enemy type | documented | Original tracker |
| `enemy-list entry +0x1C` | u16 | Enemy HP | documented | Original tracker |
| `enemy-list entry +0x1E` | u16 | Maximum enemy HP | documented | Original tracker |
| `enemy-list entry +0x22` | u8 | Room ID | documented | Original tracker |
| `enemy-list entry +0x45` | u8 | Enemy status | documented | Original tracker |

## Sources and credits

Original tracker source contributors: **Fothsid, killme, phoe-nix and madgamer98** ([upstream credits](https://github.com/madgamer98/OutbreakTracker#credits)). These are collective source credits; individual address finders are unrecorded.

Source: [File 1 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1Addr.h), [File 2 map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F2Addr.h), [U.S. map](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/92b5ec33f8f9dbb8f3d28bb2032bbb14b62a1093/sources/main.c). Project research refers to the maintained address database and documented 2026-10-21–27 analyses; individual finders are unrecorded. Where shown, **BahamutVoid** is credited as the author of a corroborating RetroAchievements note (2026-10-23/24 snapshots), rather than an assumed original discoverer.
