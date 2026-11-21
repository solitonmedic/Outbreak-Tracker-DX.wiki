# Memory Addresses

Memory addresses for Japanese File 1, U.S. File 1 and Japanese File 2. Updated 2026-11-21.

Start with [Players](Players), the [local slot and loaded room](Rooms-and-Lobby), and the [scenario clock](Scenario-and-Timers). Each address or structure field has one owning page.

- [Players](Players): Player HP, character IDs, positions and movement values.
- [Virus and Recovery](Virus-and-Recovery): Virus counters, infection limits and recovery timers.
- [Items](Items): Pickup records, item types and room item lists.
- [Inventory](Inventory): Inventory slots, equipped items and special storage.
- [Inventory Item IDs](Inventory-Item-IDs): Item type IDs and names for File 1 and File 2.
- [SP Items](SP-Items): SP collection counters, item IDs and room records.
- [Enemies](Enemies): Enemy HP, IDs, flags and spawn records.
- [Doors](Doors): Door HP and lock flags.
- [Interaction Records](Interaction-Records): Room interaction areas and lock-pick counters.
- [Rooms and Lobby](Rooms-and-Lobby): Room lists, player counts, lobby cards and room masters.
- [Scenario and Timers](Scenario-and-Timers): Scenario IDs, difficulty, game state and countdowns.
- [Puzzles](Puzzles): Puzzle codes, selectors and timers.
- [Events and Results](Events-and-Results): Member Data logs, scores and clear bonuses.
- [Release and Update](Release-and-Update): Game release markers and Ver2.162 update settings.
- [Update Hooks](Update-Hooks): The 78 real Ver2.162 patch sites.
- [Map Coordinates](Map-Coordinates): World axes, floor selection and the game map format.

## Reading the tables

Addresses are hexadecimal offsets in PS2 EE RAM. A label such as `player + offset` starts from that structure's base address. Stride is the distance in bytes between array entries.

`u8`, `u16` and `u32` are unsigned integers; `i16` and `i32` are signed integers. `f32` is a 32-bit float. Multi-byte values use little-endian order. EE pointers and offsets address the 32 MiB EE memory space, not emulator-process addresses.

The tables include established tracker fields and findings checked through game code or saved runs. Page notes distinguish those checks from comparisons with the live game. Unresolved candidates are omitted.

## Releases

Japanese File 1: SLPM-65428 / 1.04 / CRC 32088394. U.S. File 1: SLUS-20765 / 2.00 / CRC 0245ef6d. Japanese File 2: SLPM-65692 / 1.03 / CRC 70c0f696.

Alternate File 1 boot CRCs 32097c02 (Japanese) and 0244e76c (U.S.) were checked for particular reader/SP paths. A matching serial alone does not establish compatibility with another build. There is no single Japanese-to-U.S. address shift.

The U.S. tables come from Ver2.162 runs, with additional SP checks on stock v2.00 in Single Player. Those SP checks cover only the fields they used.

The individual SP lists also include U.S. File 2 collection bits from the linked RetroAchievements notes.

## Credits

Tracker refers to the [original OutbreakTracker](https://github.com/madgamer98/OutbreakTracker#credits), which credits Fothsid, killme, phoe-nix and madgamer98. DX notes refers to this project's address research. These sources do not name every individual address finder.

BahamutVoid wrote the RetroAchievements notes linked in the tables. Inventory item names come from the [Outbreak item documentation](https://outbreak-research.github.io/Documentation/game%20data/items/), credited to Machi, IgusaTaro, hill73n, Despair and dchaps.
