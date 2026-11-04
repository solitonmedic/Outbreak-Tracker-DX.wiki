# Memory Addresses

Brief references for Japanese File 1, U.S. File 1 and Japanese File 2.

- [Players](Players) — Player identity, health, position, status and attributes.
- [Virus and Recovery](Virus-and-Recovery) — Infection values and recovery effect timers.
- [Items](Items) — Inventories, equipped items, pickups and room item records.
- [SP Items](SP-Items) — Special item collection state and loaded-room interaction records.
- [Enemies](Enemies) — Enemy slots, health, identity and list records.
- [Doors](Doors) — Door health and lock state words.
- [Rooms and Lobby](Rooms-and-Lobby) — Room listings, lobby players, occupancy and room authority.
- [Scenario and Timers](Scenario-and-Timers) — Scenario identity, difficulty, state and countdowns.
- [Puzzles](Puzzles) — Puzzle selection bytes, codes and puzzle-specific timers.
- [Events and Results](Events-and-Results) — Member Data events, completion flags and result counters.
- [Release and Update](Release-and-Update) — Release identification and community update variables.

## Conventions

Addresses are hexadecimal offsets in PS2 EE RAM, not PCSX2 host-process addresses. Relative offsets name their structure. `u8/u16/u32` are unsigned integers, `i32` is signed, and `f32` is a 32-bit float; multi-byte data is little-endian. Array strides are bytes.

Each field has one topic page. Shared meanings at the same address are aliases in one row; related pages link to the owner. Equal offsets in different structures or releases identify different fields.

**Documented** means present in tracker source. **Supported** and **validated** retain the research database status; neither automatically means every player, scenario or setting was compared with the live game. Unresolved research addresses are omitted.

Japanese releases: File 1 SLPM-65428 / 1.04; File 2 SLPM-65692 / 1.03. U.S. File 1: SLUS-20765 / 2.00. The general U.S. map was researched with community update Ver2.162; later Single Player SP checks also cover stock v2.00, without establishing stock compatibility for every field. No U.S. File 2 map is included.

Player, pickup, enemy and room anchors are defined on their owning pages. Pointer targets can move; an example object address is not a permanent field.
