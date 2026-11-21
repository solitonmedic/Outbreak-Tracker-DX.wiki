# SP Items

SP collection counters, item IDs and room records.

[Memory Addresses](Memory-Addresses)

Japanese and U.S. File 1 share the File 1 item names and IDs. Japanese and U.S. File 2 share the separate File 2 catalog. Each release has its own RAM addresses.

SP records are allocated as rooms load, so an individual item's record address can change. Follow the release's [list pointer](Items) and match the item ID to find its current record. Collection also depends on the game's other item checks.

## Japanese File 1

| Address / offset | Type | Description | Credit |
| --- | --- | --- | --- |
| `0x0023BB28` | 1 byte | SP set selector: bit 1 set = A, clear = B | DX notes |
| `0x00301D84` | bitset; 260 IDs | SP collection history bits | DX notes |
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
| `0x00311D58` | bitset; 260 IDs | SP collection history bits | DX notes |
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

## Individual SP Items

Each game has 260 SP IDs. Use the ID to identify an entry in the collected-ID list or a room record. Read only as many list entries as the collected count; ID 0 is valid.

Use the column for your release. Read the byte and test the mask: a nonzero result means the collection-history bit is set. The game merges collected IDs into history during result processing. Use the current-run list for pickups during the ongoing scenario.

### File 1 items

Shared catalog for Japanese and U.S. File 1. Regional runtime reads: [Japanese File 1](#japanese-file-1) and [U.S. File 1](#us-file-1).

Names and U.S. collection bits: [BahamutVoid's File 1 notes](https://retroachievements.org/codenotes.php?g=5761). Japanese addresses: DX notes, traced from the Japanese disc code.

#### Kevin

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 0 | Football Tickets | `read_u8(0x00301D84) & 0x01` | `read_u8(0x0031FB84) & 0x01` | BahamutVoid; DX notes (JP) |
| 1 | Marksman Trophy | `read_u8(0x00301D84) & 0x02` | `read_u8(0x0031FB84) & 0x02` | BahamutVoid; DX notes (JP) |
| 2 | Racing Flag | `read_u8(0x00301D84) & 0x04` | `read_u8(0x0031FB84) & 0x04` | BahamutVoid; DX notes (JP) |
| 3 | High Grade Oil | `read_u8(0x00301D84) & 0x08` | `read_u8(0x0031FB84) & 0x08` | BahamutVoid; DX notes (JP) |
| 4 | Steering Wheel | `read_u8(0x00301D84) & 0x10` | `read_u8(0x0031FB84) & 0x10` | BahamutVoid; DX notes (JP) |
| 5 | New Sunglasses | `read_u8(0x00301D84) & 0x20` | `read_u8(0x0031FB84) & 0x20` | BahamutVoid; DX notes (JP) |
| 6 | S.T.A.R.S. Guide | `read_u8(0x00301D84) & 0x40` | `read_u8(0x0031FB84) & 0x40` | BahamutVoid; DX notes (JP) |
| 7 | Western Boots | `read_u8(0x00301D84) & 0x80` | `read_u8(0x0031FB84) & 0x80` | BahamutVoid; DX notes (JP) |
| 8 | White T-shirt | `read_u8(0x00301D85) & 0x01` | `read_u8(0x0031FB85) & 0x01` | BahamutVoid; DX notes (JP) |
| 9 | Faded Jeans | `read_u8(0x00301D85) & 0x02` | `read_u8(0x0031FB85) & 0x02` | BahamutVoid; DX notes (JP) |
| 10 | Leather Belt | `read_u8(0x00301D85) & 0x04` | `read_u8(0x0031FB85) & 0x04` | BahamutVoid; DX notes (JP) |
| 11 | Cowboy Hat | `read_u8(0x00301D85) & 0x08` | `read_u8(0x0031FB85) & 0x08` | BahamutVoid; DX notes (JP) |
| 12 | Old Cigarette Box | `read_u8(0x00301D85) & 0x10` | `read_u8(0x0031FB85) & 0x10` | BahamutVoid; DX notes (JP) |
| 13 | Car Magazine | `read_u8(0x00301D85) & 0x20` | `read_u8(0x0031FB85) & 0x20` | BahamutVoid; DX notes (JP) |
| 14 | Miniature Car | `read_u8(0x00301D85) & 0x40` | `read_u8(0x0031FB85) & 0x40` | BahamutVoid; DX notes (JP) |
| 15 | Polished Wheel | `read_u8(0x00301D85) & 0x80` | `read_u8(0x0031FB85) & 0x80` | BahamutVoid; DX notes (JP) |
| 16 | Car Navigator | `read_u8(0x00301D86) & 0x01` | `read_u8(0x0031FB86) & 0x01` | BahamutVoid; DX notes (JP) |
| 17 | Insurance Guide | `read_u8(0x00301D86) & 0x02` | `read_u8(0x0031FB86) & 0x02` | BahamutVoid; DX notes (JP) |
| 18 | Autographed Bat | `read_u8(0x00301D86) & 0x04` | `read_u8(0x0031FB86) & 0x04` | BahamutVoid; DX notes (JP) |
| 19 | Soft Blanket | `read_u8(0x00301D86) & 0x08` | `read_u8(0x0031FB86) & 0x08` | BahamutVoid; DX notes (JP) |

#### Mark

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 20 | Hair Growth Tonic | `read_u8(0x00301D86) & 0x10` | `read_u8(0x0031FB86) & 0x10` | BahamutVoid; DX notes (JP) |
| 21 | "Family Talk" | `read_u8(0x00301D86) & 0x20` | `read_u8(0x0031FB86) & 0x20` | BahamutVoid; DX notes (JP) |
| 22 | Army Photo | `read_u8(0x00301D86) & 0x40` | `read_u8(0x0031FB86) & 0x40` | BahamutVoid; DX notes (JP) |
| 23 | Power Vitamins | `read_u8(0x00301D86) & 0x80` | `read_u8(0x0031FB86) & 0x80` | BahamutVoid; DX notes (JP) |
| 24 | Polo Shirt | `read_u8(0x00301D87) & 0x01` | `read_u8(0x0031FB87) & 0x01` | BahamutVoid; DX notes (JP) |
| 25 | Sneakers | `read_u8(0x00301D87) & 0x02` | `read_u8(0x0031FB87) & 0x02` | BahamutVoid; DX notes (JP) |
| 26 | Bermuda Shorts | `read_u8(0x00301D87) & 0x04` | `read_u8(0x0031FB87) & 0x04` | BahamutVoid; DX notes (JP) |
| 27 | Brown Belt | `read_u8(0x00301D87) & 0x08` | `read_u8(0x0031FB87) & 0x08` | BahamutVoid; DX notes (JP) |
| 28 | Jeweled Ring | `read_u8(0x00301D87) & 0x10` | `read_u8(0x0031FB87) & 0x10` | BahamutVoid; DX notes (JP) |
| 29 | Skateboard | `read_u8(0x00301D87) & 0x20` | `read_u8(0x0031FB87) & 0x20` | BahamutVoid; DX notes (JP) |
| 30 | Travel Brochure | `read_u8(0x00301D87) & 0x40` | `read_u8(0x0031FB87) & 0x40` | BahamutVoid; DX notes (JP) |
| 31 | "Easy Photography" | `read_u8(0x00301D87) & 0x80` | `read_u8(0x0031FB87) & 0x80` | BahamutVoid; DX notes (JP) |
| 32 | "Easy Painting" | `read_u8(0x00301D88) & 0x01` | `read_u8(0x0031FB88) & 0x01` | BahamutVoid; DX notes (JP) |
| 33 | "Fun Gardening" | `read_u8(0x00301D88) & 0x02` | `read_u8(0x0031FB88) & 0x02` | BahamutVoid; DX notes (JP) |
| 34 | "Sports for Kids" | `read_u8(0x00301D88) & 0x04` | `read_u8(0x0031FB88) & 0x04` | BahamutVoid; DX notes (JP) |
| 35 | "Perfect Dad" | `read_u8(0x00301D88) & 0x08` | `read_u8(0x0031FB88) & 0x08` | BahamutVoid; DX notes (JP) |
| 36 | "Long Marriage" | `read_u8(0x00301D88) & 0x10` | `read_u8(0x0031FB88) & 0x10` | BahamutVoid; DX notes (JP) |
| 37 | "Discipline" | `read_u8(0x00301D88) & 0x20` | `read_u8(0x0031FB88) & 0x20` | BahamutVoid; DX notes (JP) |
| 38 | Flower Bouquet | `read_u8(0x00301D88) & 0x40` | `read_u8(0x0031FB88) & 0x40` | BahamutVoid; DX notes (JP) |
| 39 | Insurance | `read_u8(0x00301D88) & 0x80` | `read_u8(0x0031FB88) & 0x80` | BahamutVoid; DX notes (JP) |

#### Jim

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 40 | Pump-style Shoes | `read_u8(0x00301D89) & 0x01` | `read_u8(0x0031FB89) & 0x01` | BahamutVoid; DX notes (JP) |
| 41 | New Sneakers | `read_u8(0x00301D89) & 0x02` | `read_u8(0x0031FB89) & 0x02` | BahamutVoid; DX notes (JP) |
| 42 | Popular Sneakers | `read_u8(0x00301D89) & 0x04` | `read_u8(0x0031FB89) & 0x04` | BahamutVoid; DX notes (JP) |
| 43 | Cheap Shoes | `read_u8(0x00301D89) & 0x08` | `read_u8(0x0031FB89) & 0x08` | BahamutVoid; DX notes (JP) |
| 44 | Cheating Coin | `read_u8(0x00301D89) & 0x10` | `read_u8(0x0031FB89) & 0x10` | BahamutVoid; DX notes (JP) |
| 45 | Shoe Repair Kit | `read_u8(0x00301D89) & 0x20` | `read_u8(0x0031FB89) & 0x20` | BahamutVoid; DX notes (JP) |
| 46 | Crossword Magazine | `read_u8(0x00301D89) & 0x40` | `read_u8(0x0031FB89) & 0x40` | BahamutVoid; DX notes (JP) |
| 47 | Puzzle Ring | `read_u8(0x00301D89) & 0x80` | `read_u8(0x0031FB89) & 0x80` | BahamutVoid; DX notes (JP) |
| 48 | Subway Time Table | `read_u8(0x00301D8A) & 0x01` | `read_u8(0x0031FB8A) & 0x01` | BahamutVoid; DX notes (JP) |
| 49 | Model Train | `read_u8(0x00301D8A) & 0x02` | `read_u8(0x0031FB8A) & 0x02` | BahamutVoid; DX notes (JP) |
| 50 | Rare Shoes | `read_u8(0x00301D8A) & 0x04` | `read_u8(0x0031FB8A) & 0x04` | BahamutVoid; DX notes (JP) |
| 51 | Baggy Shorts | `read_u8(0x00301D8A) & 0x08` | `read_u8(0x0031FB8A) & 0x08` | BahamutVoid; DX notes (JP) |
| 52 | White Tanktop | `read_u8(0x00301D8A) & 0x10` | `read_u8(0x0031FB8A) & 0x10` | BahamutVoid; DX notes (JP) |
| 53 | Basketball Uniform | `read_u8(0x00301D8A) & 0x20` | `read_u8(0x0031FB8A) & 0x20` | BahamutVoid; DX notes (JP) |
| 54 | Signed Basketball | `read_u8(0x00301D8A) & 0x40` | `read_u8(0x0031FB8A) & 0x40` | BahamutVoid; DX notes (JP) |
| 55 | Friend's Shoes | `read_u8(0x00301D8A) & 0x80` | `read_u8(0x0031FB8A) & 0x80` | BahamutVoid; DX notes (JP) |
| 56 | Marine Sport Shoes | `read_u8(0x00301D8B) & 0x01` | `read_u8(0x0031FB8B) & 0x01` | BahamutVoid; DX notes (JP) |
| 57 | Rare Card | `read_u8(0x00301D8B) & 0x02` | `read_u8(0x0031FB8B) & 0x02` | BahamutVoid; DX notes (JP) |
| 58 | Japanese Clogs | `read_u8(0x00301D8B) & 0x04` | `read_u8(0x0031FB8B) & 0x04` | BahamutVoid; DX notes (JP) |
| 59 | Lightweight Shoes | `read_u8(0x00301D8B) & 0x08` | `read_u8(0x0031FB8B) & 0x08` | BahamutVoid; DX notes (JP) |

#### George

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 60 | Old Watch | `read_u8(0x00301D8B) & 0x10` | `read_u8(0x0031FB8B) & 0x10` | BahamutVoid; DX notes (JP) |
| 61 | Brand Name Watch | `read_u8(0x00301D8B) & 0x20` | `read_u8(0x0031FB8B) & 0x20` | BahamutVoid; DX notes (JP) |
| 62 | Decorated Watch | `read_u8(0x00301D8B) & 0x40` | `read_u8(0x0031FB8B) & 0x40` | BahamutVoid; DX notes (JP) |
| 63 | Pocket Watch | `read_u8(0x00301D8B) & 0x80` | `read_u8(0x0031FB8B) & 0x80` | BahamutVoid; DX notes (JP) |
| 64 | Belly Watch | `read_u8(0x00301D8C) & 0x01` | `read_u8(0x0031FB8C) & 0x01` | BahamutVoid; DX notes (JP) |
| 65 | Alarm Clock | `read_u8(0x00301D8C) & 0x02` | `read_u8(0x0031FB8C) & 0x02` | BahamutVoid; DX notes (JP) |
| 66 | Tasteless Watch | `read_u8(0x00301D8C) & 0x04` | `read_u8(0x0031FB8C) & 0x04` | BahamutVoid; DX notes (JP) |
| 67 | Cheap Watch | `read_u8(0x00301D8C) & 0x08` | `read_u8(0x0031FB8C) & 0x08` | BahamutVoid; DX notes (JP) |
| 68 | Canoe Catalog | `read_u8(0x00301D8C) & 0x10` | `read_u8(0x0031FB8C) & 0x10` | BahamutVoid; DX notes (JP) |
| 69 | Outdoor Shoes | `read_u8(0x00301D8C) & 0x20` | `read_u8(0x0031FB8C) & 0x20` | BahamutVoid; DX notes (JP) |
| 70 | Cargo Pants | `read_u8(0x00301D8C) & 0x40` | `read_u8(0x0031FB8C) & 0x40` | BahamutVoid; DX notes (JP) |
| 71 | Long Underwear | `read_u8(0x00301D8C) & 0x80` | `read_u8(0x0031FB8C) & 0x80` | BahamutVoid; DX notes (JP) |
| 72 | Yellow Parka | `read_u8(0x00301D8D) & 0x01` | `read_u8(0x0031FB8D) & 0x01` | BahamutVoid; DX notes (JP) |
| 73 | Sport Sunglasses | `read_u8(0x00301D8D) & 0x02` | `read_u8(0x0031FB8D) & 0x02` | BahamutVoid; DX notes (JP) |
| 74 | "Watch Fan" | `read_u8(0x00301D8D) & 0x04` | `read_u8(0x0031FB8D) & 0x04` | BahamutVoid; DX notes (JP) |
| 75 | Hand-wound Watch | `read_u8(0x00301D8D) & 0x08` | `read_u8(0x0031FB8D) & 0x08` | BahamutVoid; DX notes (JP) |
| 76 | Motion Watch | `read_u8(0x00301D8D) & 0x10` | `read_u8(0x0031FB8D) & 0x10` | BahamutVoid; DX notes (JP) |
| 77 | Tin Watch | `read_u8(0x00301D8D) & 0x20` | `read_u8(0x0031FB8D) & 0x20` | BahamutVoid; DX notes (JP) |
| 78 | Hi-tech Watch | `read_u8(0x00301D8D) & 0x40` | `read_u8(0x0031FB8D) & 0x40` | BahamutVoid; DX notes (JP) |
| 79 | Puzzle Watch | `read_u8(0x00301D8D) & 0x80` | `read_u8(0x0031FB8D) & 0x80` | BahamutVoid; DX notes (JP) |

#### David

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 80 | Rugged Pendant | `read_u8(0x00301D8E) & 0x01` | `read_u8(0x0031FB8E) & 0x01` | BahamutVoid; DX notes (JP) |
| 81 | Leather Jacket | `read_u8(0x00301D8E) & 0x02` | `read_u8(0x0031FB8E) & 0x02` | BahamutVoid; DX notes (JP) |
| 82 | Open-neck Shirt | `read_u8(0x00301D8E) & 0x04` | `read_u8(0x0031FB8E) & 0x04` | BahamutVoid; DX notes (JP) |
| 83 | Leather Pants | `read_u8(0x00301D8E) & 0x08` | `read_u8(0x0031FB8E) & 0x08` | BahamutVoid; DX notes (JP) |
| 84 | Boots | `read_u8(0x00301D8E) & 0x10` | `read_u8(0x0031FB8E) & 0x10` | BahamutVoid; DX notes (JP) |
| 85 | Lion Ring | `read_u8(0x00301D8E) & 0x20` | `read_u8(0x0031FB8E) & 0x20` | BahamutVoid; DX notes (JP) |
| 86 | Lion Bracelet | `read_u8(0x00301D8E) & 0x40` | `read_u8(0x0031FB8E) & 0x40` | BahamutVoid; DX notes (JP) |
| 87 | Lion Knife | `read_u8(0x00301D8E) & 0x80` | `read_u8(0x0031FB8E) & 0x80` | BahamutVoid; DX notes (JP) |
| 88 | Silver Nail | `read_u8(0x00301D8F) & 0x01` | `read_u8(0x0031FB8F) & 0x01` | BahamutVoid; DX notes (JP) |
| 89 | Nuts & Bolts | `read_u8(0x00301D8F) & 0x02` | `read_u8(0x0031FB8F) & 0x02` | BahamutVoid; DX notes (JP) |
| 90 | Gold Nail Puller | `read_u8(0x00301D8F) & 0x04` | `read_u8(0x0031FB8F) & 0x04` | BahamutVoid; DX notes (JP) |
| 91 | Switchblade Ring | `read_u8(0x00301D8F) & 0x08` | `read_u8(0x0031FB8F) & 0x08` | BahamutVoid; DX notes (JP) |
| 92 | Strainer | `read_u8(0x00301D8F) & 0x10` | `read_u8(0x0031FB8F) & 0x10` | BahamutVoid; DX notes (JP) |
| 93 | "Survival Tips" | `read_u8(0x00301D8F) & 0x20` | `read_u8(0x0031FB8F) & 0x20` | BahamutVoid; DX notes (JP) |
| 94 | Swiss Army Knife | `read_u8(0x00301D8F) & 0x40` | `read_u8(0x0031FB8F) & 0x40` | BahamutVoid; DX notes (JP) |
| 95 | Screwdriver Set | `read_u8(0x00301D8F) & 0x80` | `read_u8(0x0031FB8F) & 0x80` | BahamutVoid; DX notes (JP) |
| 96 | Steel Chain | `read_u8(0x00301D90) & 0x01` | `read_u8(0x0031FB90) & 0x01` | BahamutVoid; DX notes (JP) |
| 97 | Measuring Device | `read_u8(0x00301D90) & 0x02` | `read_u8(0x0031FB90) & 0x02` | BahamutVoid; DX notes (JP) |
| 98 | Work Gloves | `read_u8(0x00301D90) & 0x04` | `read_u8(0x0031FB90) & 0x04` | BahamutVoid; DX notes (JP) |
| 99 | Safety Shoes | `read_u8(0x00301D90) & 0x08` | `read_u8(0x0031FB90) & 0x08` | BahamutVoid; DX notes (JP) |

#### Alyssa

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 100 | Diet Meal | `read_u8(0x00301D90) & 0x10` | `read_u8(0x0031FB90) & 0x10` | BahamutVoid; DX notes (JP) |
| 101 | Cute Pen | `read_u8(0x00301D90) & 0x20` | `read_u8(0x0031FB90) & 0x20` | BahamutVoid; DX notes (JP) |
| 102 | Leather Datebook | `read_u8(0x00301D90) & 0x40` | `read_u8(0x0031FB90) & 0x40` | BahamutVoid; DX notes (JP) |
| 103 | Sportswear Top | `read_u8(0x00301D90) & 0x80` | `read_u8(0x0031FB90) & 0x80` | BahamutVoid; DX notes (JP) |
| 104 | Sportswear Bottom | `read_u8(0x00301D91) & 0x01` | `read_u8(0x0031FB91) & 0x01` | BahamutVoid; DX notes (JP) |
| 105 | Sport shoes | `read_u8(0x00301D91) & 0x02` | `read_u8(0x0031FB91) & 0x02` | BahamutVoid; DX notes (JP) |
| 106 | Women's Sunglasses | `read_u8(0x00301D91) & 0x04` | `read_u8(0x0031FB91) & 0x04` | BahamutVoid; DX notes (JP) |
| 107 | Small Camera | `read_u8(0x00301D91) & 0x08` | `read_u8(0x0031FB91) & 0x08` | BahamutVoid; DX notes (JP) |
| 108 | Red Dress | `read_u8(0x00301D91) & 0x10` | `read_u8(0x0031FB91) & 0x10` | BahamutVoid; DX notes (JP) |
| 109 | Stiletto Heels | `read_u8(0x00301D91) & 0x20` | `read_u8(0x0031FB91) & 0x20` | BahamutVoid; DX notes (JP) |
| 110 | Red Lipstick | `read_u8(0x00301D91) & 0x40` | `read_u8(0x0031FB91) & 0x40` | BahamutVoid; DX notes (JP) |
| 111 | Expensive Makeup | `read_u8(0x00301D91) & 0x80` | `read_u8(0x0031FB91) & 0x80` | BahamutVoid; DX notes (JP) |
| 112 | Necklace | `read_u8(0x00301D92) & 0x01` | `read_u8(0x0031FB92) & 0x01` | BahamutVoid; DX notes (JP) |
| 113 | Dumbbell | `read_u8(0x00301D92) & 0x02` | `read_u8(0x0031FB92) & 0x02` | BahamutVoid; DX notes (JP) |
| 114 | Small Massager | `read_u8(0x00301D92) & 0x04` | `read_u8(0x0031FB92) & 0x04` | BahamutVoid; DX notes (JP) |
| 115 | Vinyl Sheet | `read_u8(0x00301D92) & 0x08` | `read_u8(0x0031FB92) & 0x08` | BahamutVoid; DX notes (JP) |
| 116 | Sit-up Machine | `read_u8(0x00301D92) & 0x10` | `read_u8(0x0031FB92) & 0x10` | BahamutVoid; DX notes (JP) |
| 117 | Diet Pills | `read_u8(0x00301D92) & 0x20` | `read_u8(0x0031FB92) & 0x20` | BahamutVoid; DX notes (JP) |
| 118 | Incense | `read_u8(0x00301D92) & 0x40` | `read_u8(0x0031FB92) & 0x40` | BahamutVoid; DX notes (JP) |
| 119 | Vitamin Tabs | `read_u8(0x00301D92) & 0x80` | `read_u8(0x0031FB92) & 0x80` | BahamutVoid; DX notes (JP) |

#### Yoko

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 120 | "Take Control!" | `read_u8(0x00301D93) & 0x01` | `read_u8(0x0031FB93) & 0x01` | BahamutVoid; DX notes (JP) |
| 121 | Green Dress | `read_u8(0x00301D93) & 0x02` | `read_u8(0x0031FB93) & 0x02` | BahamutVoid; DX notes (JP) |
| 122 | Cute Sneakers | `read_u8(0x00301D93) & 0x04` | `read_u8(0x0031FB93) & 0x04` | BahamutVoid; DX notes (JP) |
| 123 | Exercise Uniform | `read_u8(0x00301D93) & 0x08` | `read_u8(0x0031FB93) & 0x08` | BahamutVoid; DX notes (JP) |
| 124 | Gym Shorts | `read_u8(0x00301D93) & 0x10` | `read_u8(0x0031FB93) & 0x10` | BahamutVoid; DX notes (JP) |
| 125 | Exercise Shoes | `read_u8(0x00301D93) & 0x20` | `read_u8(0x0031FB93) & 0x20` | BahamutVoid; DX notes (JP) |
| 126 | Manly Handkerchief | `read_u8(0x00301D93) & 0x40` | `read_u8(0x0031FB93) & 0x40` | BahamutVoid; DX notes (JP) |
| 127 | "Knowledge Book" | `read_u8(0x00301D93) & 0x80` | `read_u8(0x0031FB93) & 0x80` | BahamutVoid; DX notes (JP) |
| 128 | Thick Glasses | `read_u8(0x00301D94) & 0x01` | `read_u8(0x0031FB94) & 0x01` | BahamutVoid; DX notes (JP) |
| 129 | Advanced Glasses | `read_u8(0x00301D94) & 0x02` | `read_u8(0x0031FB94) & 0x02` | BahamutVoid; DX notes (JP) |
| 130 | "Love Yourself" | `read_u8(0x00301D94) & 0x04` | `read_u8(0x0031FB94) & 0x04` | BahamutVoid; DX notes (JP) |
| 131 | Cute Strap | `read_u8(0x00301D94) & 0x08` | `read_u8(0x0031FB94) & 0x08` | BahamutVoid; DX notes (JP) |
| 132 | Awful Strap | `read_u8(0x00301D94) & 0x10` | `read_u8(0x0031FB94) & 0x10` | BahamutVoid; DX notes (JP) |
| 133 | "Programming Tips" | `read_u8(0x00301D94) & 0x20` | `read_u8(0x0031FB94) & 0x20` | BahamutVoid; DX notes (JP) |
| 134 | "From Sea to Land" | `read_u8(0x00301D94) & 0x40` | `read_u8(0x0031FB94) & 0x40` | BahamutVoid; DX notes (JP) |
| 135 | "Evolution" | `read_u8(0x00301D94) & 0x80` | `read_u8(0x0031FB94) & 0x80` | BahamutVoid; DX notes (JP) |
| 136 | "DNA Diagrams" | `read_u8(0x00301D95) & 0x01` | `read_u8(0x0031FB95) & 0x01` | BahamutVoid; DX notes (JP) |
| 137 | "Seize Tomorrow!" | `read_u8(0x00301D95) & 0x02` | `read_u8(0x0031FB95) & 0x02` | BahamutVoid; DX notes (JP) |
| 138 | High-capacity HDD | `read_u8(0x00301D95) & 0x04` | `read_u8(0x0031FB95) & 0x04` | BahamutVoid; DX notes (JP) |
| 139 | "Unlock the Brain" | `read_u8(0x00301D95) & 0x08` | `read_u8(0x0031FB95) & 0x08` | BahamutVoid; DX notes (JP) |

#### Cindy

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 140 | Title Certificate | `read_u8(0x00301D95) & 0x10` | `read_u8(0x0031FB95) & 0x10` | BahamutVoid; DX notes (JP) |
| 141 | Will's Recipe | `read_u8(0x00301D95) & 0x20` | `read_u8(0x0031FB95) & 0x20` | BahamutVoid; DX notes (JP) |
| 142 | Hiding Place Memo | `read_u8(0x00301D95) & 0x40` | `read_u8(0x0031FB95) & 0x40` | BahamutVoid; DX notes (JP) |
| 143 | Hand Cream | `read_u8(0x00301D95) & 0x80` | `read_u8(0x0031FB95) & 0x80` | BahamutVoid; DX notes (JP) |
| 144 | Coffee Maker | `read_u8(0x00301D96) & 0x01` | `read_u8(0x0031FB96) & 0x01` | BahamutVoid; DX notes (JP) |
| 145 | Lovely Brooch | `read_u8(0x00301D96) & 0x02` | `read_u8(0x0031FB96) & 0x02` | BahamutVoid; DX notes (JP) |
| 146 | Mr. Raccoon Doll | `read_u8(0x00301D96) & 0x04` | `read_u8(0x0031FB96) & 0x04` | BahamutVoid; DX notes (JP) |
| 147 | Light Blue Shirt | `read_u8(0x00301D96) & 0x08` | `read_u8(0x0031FB96) & 0x08` | BahamutVoid; DX notes (JP) |
| 148 | White Pants | `read_u8(0x00301D96) & 0x10` | `read_u8(0x0031FB96) & 0x10` | BahamutVoid; DX notes (JP) |
| 149 | Sandals | `read_u8(0x00301D96) & 0x20` | `read_u8(0x0031FB96) & 0x20` | BahamutVoid; DX notes (JP) |
| 150 | Bracelet | `read_u8(0x00301D96) & 0x40` | `read_u8(0x0031FB96) & 0x40` | BahamutVoid; DX notes (JP) |
| 151 | Cool Sunglasses | `read_u8(0x00301D96) & 0x80` | `read_u8(0x0031FB96) & 0x80` | BahamutVoid; DX notes (JP) |
| 152 | Bunny Ears | `read_u8(0x00301D97) & 0x01` | `read_u8(0x0031FB97) & 0x01` | BahamutVoid; DX notes (JP) |
| 153 | Bunny Costume | `read_u8(0x00301D97) & 0x02` | `read_u8(0x0031FB97) & 0x02` | BahamutVoid; DX notes (JP) |
| 154 | Bunny cuffs | `read_u8(0x00301D97) & 0x04` | `read_u8(0x0031FB97) & 0x04` | BahamutVoid; DX notes (JP) |
| 155 | Fishnet Tights | `read_u8(0x00301D97) & 0x08` | `read_u8(0x0031FB97) & 0x08` | BahamutVoid; DX notes (JP) |
| 156 | High Heels | `read_u8(0x00301D97) & 0x10` | `read_u8(0x0031FB97) & 0x10` | BahamutVoid; DX notes (JP) |
| 157 | Bunny Bow Tie | `read_u8(0x00301D97) & 0x20` | `read_u8(0x0031FB97) & 0x20` | BahamutVoid; DX notes (JP) |
| 158 | Sexy Lipstick | `read_u8(0x00301D97) & 0x40` | `read_u8(0x0031FB97) & 0x40` | BahamutVoid; DX notes (JP) |
| 159 | Mr. Raccoon Badge | `read_u8(0x00301D97) & 0x80` | `read_u8(0x0031FB97) & 0x80` | BahamutVoid; DX notes (JP) |

#### Outbreak

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 160 | Jack's favorite brew | `read_u8(0x00301D98) & 0x01` | `read_u8(0x0031FB98) & 0x01` | BahamutVoid; DX notes (JP) |
| 161 | Favorite record | `read_u8(0x00301D98) & 0x02` | `read_u8(0x0031FB98) & 0x02` | BahamutVoid; DX notes (JP) |
| 162 | Credit slip | `read_u8(0x00301D98) & 0x04` | `read_u8(0x0031FB98) & 0x04` | BahamutVoid; DX notes (JP) |
| 163 | Bean soup recipe | `read_u8(0x00301D98) & 0x08` | `read_u8(0x0031FB98) & 0x08` | BahamutVoid; DX notes (JP) |
| 164 | Will's diary | `read_u8(0x00301D98) & 0x10` | `read_u8(0x0031FB98) & 0x10` | BahamutVoid; DX notes (JP) |
| 165 | Happy times photo | `read_u8(0x00301D98) & 0x20` | `read_u8(0x0031FB98) & 0x20` | BahamutVoid; DX notes (JP) |
| 166 | Golden umbrella | `read_u8(0x00301D98) & 0x40` | `read_u8(0x0031FB98) & 0x40` | BahamutVoid; DX notes (JP) |
| 167 | Barry's bottle | `read_u8(0x00301D98) & 0x80` | `read_u8(0x0031FB98) & 0x80` | BahamutVoid; DX notes (JP) |
| 168 | Book on herb cultivation | `read_u8(0x00301D99) & 0x01` | `read_u8(0x0031FB99) & 0x01` | BahamutVoid; DX notes (JP) |
| 169 | Black list memo | `read_u8(0x00301D99) & 0x02` | `read_u8(0x0031FB99) & 0x02` | BahamutVoid; DX notes (JP) |
| 170 | Jack's diary | `read_u8(0x00301D99) & 0x04` | `read_u8(0x0031FB99) & 0x04` | BahamutVoid; DX notes (JP) |
| 171 | R.P.D. cap | `read_u8(0x00301D99) & 0x08` | `read_u8(0x0031FB99) & 0x08` | BahamutVoid; DX notes (JP) |
| 172 | Will's secret savings | `read_u8(0x00301D99) & 0x10` | `read_u8(0x0031FB99) & 0x10` | BahamutVoid; DX notes (JP) |
| 173 | Dart score chart | `read_u8(0x00301D99) & 0x20` | `read_u8(0x0031FB99) & 0x20` | BahamutVoid; DX notes (JP) |
| 174 | Mark's bottle | `read_u8(0x00301D99) & 0x40` | `read_u8(0x0031FB99) & 0x40` | BahamutVoid; DX notes (JP) |
| 175 | Scissors | `read_u8(0x00301D99) & 0x80` | `read_u8(0x0031FB99) & 0x80` | BahamutVoid; DX notes (JP) |
| 176 | Glasses | `read_u8(0x00301D9A) & 0x01` | `read_u8(0x0031FB9A) & 0x01` | BahamutVoid; DX notes (JP) |
| 177 | Slot coins | `read_u8(0x00301D9A) & 0x02` | `read_u8(0x0031FB9A) & 0x02` | BahamutVoid; DX notes (JP) |
| 178 | City guide | `read_u8(0x00301D9A) & 0x04` | `read_u8(0x0031FB9A) & 0x04` | BahamutVoid; DX notes (JP) |
| 179 | Resturant invitation | `read_u8(0x00301D9A) & 0x08` | `read_u8(0x0031FB9A) & 0x08` | BahamutVoid; DX notes (JP) |

#### Below Freezing Point

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 180 | Empty ink ribbon | `read_u8(0x00301D9A) & 0x10` | `read_u8(0x0031FB9A) & 0x10` | BahamutVoid; DX notes (JP) |
| 181 | Fax | `read_u8(0x00301D9A) & 0x20` | `read_u8(0x0031FB9A) & 0x20` | BahamutVoid; DX notes (JP) |
| 182 | Bloody lab coat | `read_u8(0x00301D9A) & 0x40` | `read_u8(0x0031FB9A) & 0x40` | BahamutVoid; DX notes (JP) |
| 183 | Blue umbrella | `read_u8(0x00301D9A) & 0x80` | `read_u8(0x0031FB9A) & 0x80` | BahamutVoid; DX notes (JP) |
| 184 | Hunter's claw | `read_u8(0x00301D9B) & 0x01` | `read_u8(0x0031FB9B) & 0x01` | BahamutVoid; DX notes (JP) |
| 185 | Silver framed photo stand | `read_u8(0x00301D9B) & 0x02` | `read_u8(0x0031FB9B) & 0x02` | BahamutVoid; DX notes (JP) |
| 186 | Yoko's lab coat | `read_u8(0x00301D9B) & 0x04` | `read_u8(0x0031FB9B) & 0x04` | BahamutVoid; DX notes (JP) |
| 187 | Backup glasses | `read_u8(0x00301D9B) & 0x08` | `read_u8(0x0031FB9B) & 0x08` | BahamutVoid; DX notes (JP) |
| 188 | Name plate 1 | `read_u8(0x00301D9B) & 0x10` | `read_u8(0x0031FB9B) & 0x10` | BahamutVoid; DX notes (JP) |
| 189 | Frozen seeds | `read_u8(0x00301D9B) & 0x20` | `read_u8(0x0031FB9B) & 0x20` | BahamutVoid; DX notes (JP) |
| 190 | DNA model | `read_u8(0x00301D9B) & 0x40` | `read_u8(0x0031FB9B) & 0x40` | BahamutVoid; DX notes (JP) |
| 191 | Rainbow color ring | `read_u8(0x00301D9B) & 0x80` | `read_u8(0x0031FB9B) & 0x80` | BahamutVoid; DX notes (JP) |
| 192 | Chess chart | `read_u8(0x00301D9C) & 0x01` | `read_u8(0x0031FB9C) & 0x01` | BahamutVoid; DX notes (JP) |
| 193 | Chess watch | `read_u8(0x00301D9C) & 0x02` | `read_u8(0x0031FB9C) & 0x02` | BahamutVoid; DX notes (JP) |
| 194 | Different color shoes | `read_u8(0x00301D9C) & 0x04` | `read_u8(0x0031FB9C) & 0x04` | BahamutVoid; DX notes (JP) |
| 195 | Name plate 2 | `read_u8(0x00301D9C) & 0x08` | `read_u8(0x0031FB9C) & 0x08` | BahamutVoid; DX notes (JP) |
| 196 | Monica's barrette | `read_u8(0x00301D9C) & 0x10` | `read_u8(0x0031FB9C) & 0x10` | BahamutVoid; DX notes (JP) |
| 197 | Dangerous liquid | `read_u8(0x00301D9C) & 0x20` | `read_u8(0x0031FB9C) & 0x20` | BahamutVoid; DX notes (JP) |
| 198 | Name plate 3 | `read_u8(0x00301D9C) & 0x40` | `read_u8(0x0031FB9C) & 0x40` | BahamutVoid; DX notes (JP) |
| 199 | Expired ID card | `read_u8(0x00301D9C) & 0x80` | `read_u8(0x0031FB9C) & 0x80` | BahamutVoid; DX notes (JP) |

#### The Hive

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 200 | Wonder nurse's hat | `read_u8(0x00301D9D) & 0x01` | `read_u8(0x0031FB9D) & 0x01` | BahamutVoid; DX notes (JP) |
| 201 | Deformed body model | `read_u8(0x00301D9D) & 0x02` | `read_u8(0x0031FB9D) & 0x02` | BahamutVoid; DX notes (JP) |
| 202 | Black umbrella | `read_u8(0x00301D9D) & 0x04` | `read_u8(0x0031FB9D) & 0x04` | BahamutVoid; DX notes (JP) |
| 203 | Gold auscultator | `read_u8(0x00301D9D) & 0x08` | `read_u8(0x0031FB9D) & 0x08` | BahamutVoid; DX notes (JP) |
| 204 | Tomato juice | `read_u8(0x00301D9D) & 0x10` | `read_u8(0x0031FB9D) & 0x10` | BahamutVoid; DX notes (JP) |
| 205 | Health promo poster | `read_u8(0x00301D9D) & 0x20` | `read_u8(0x0031FB9D) & 0x20` | BahamutVoid; DX notes (JP) |
| 206 | Earthworm toy | `read_u8(0x00301D9D) & 0x40` | `read_u8(0x0031FB9D) & 0x40` | BahamutVoid; DX notes (JP) |
| 207 | Blue leech figurine | `read_u8(0x00301D9D) & 0x80` | `read_u8(0x0031FB9D) & 0x80` | BahamutVoid; DX notes (JP) |
| 208 | Red leech figurine | `read_u8(0x00301D9E) & 0x01` | `read_u8(0x0031FB9E) & 0x01` | BahamutVoid; DX notes (JP) |
| 209 | Angel set | `read_u8(0x00301D9E) & 0x02` | `read_u8(0x0031FB9E) & 0x02` | BahamutVoid; DX notes (JP) |
| 210 | Hursh's razor | `read_u8(0x00301D9E) & 0x04` | `read_u8(0x0031FB9E) & 0x04` | BahamutVoid; DX notes (JP) |
| 211 | Ceramic scalpel | `read_u8(0x00301D9E) & 0x08` | `read_u8(0x0031FB9E) & 0x08` | BahamutVoid; DX notes (JP) |
| 212 | Thermometer | `read_u8(0x00301D9E) & 0x10` | `read_u8(0x0031FB9E) & 0x10` | BahamutVoid; DX notes (JP) |
| 213 | Stockings (white) | `read_u8(0x00301D9E) & 0x20` | `read_u8(0x0031FB9E) & 0x20` | BahamutVoid; DX notes (JP) |
| 214 | Chris's X-ray picture | `read_u8(0x00301D9E) & 0x40` | `read_u8(0x0031FB9E) & 0x40` | BahamutVoid; DX notes (JP) |
| 215 | Chris's medical chart | `read_u8(0x00301D9E) & 0x80` | `read_u8(0x0031FB9E) & 0x80` | BahamutVoid; DX notes (JP) |
| 216 | Hair Growth Formula | `read_u8(0x00301D9F) & 0x01` | `read_u8(0x0031FB9F) & 0x01` | BahamutVoid; DX notes (JP) |
| 217 | Surgical gloves | `read_u8(0x00301D9F) & 0x02` | `read_u8(0x0031FB9F) & 0x02` | BahamutVoid; DX notes (JP) |
| 218 | Doctor's ID card | `read_u8(0x00301D9F) & 0x04` | `read_u8(0x0031FB9F) & 0x04` | BahamutVoid; DX notes (JP) |
| 219 | Allegation Memo | `read_u8(0x00301D9F) & 0x08` | `read_u8(0x0031FB9F) & 0x08` | BahamutVoid; DX notes (JP) |

#### Hellfire

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 220 | Ben's datebook | `read_u8(0x00301D9F) & 0x10` | `read_u8(0x0031FB9F) & 0x10` | BahamutVoid; DX notes (JP) |
| 221 | Umbrella noodles | `read_u8(0x00301D9F) & 0x20` | `read_u8(0x0031FB9F) & 0x20` | BahamutVoid; DX notes (JP) |
| 222 | Ben's passport | `read_u8(0x00301D9F) & 0x40` | `read_u8(0x0031FB9F) & 0x40` | BahamutVoid; DX notes (JP) |
| 223 | Hotel register | `read_u8(0x00301D9F) & 0x80` | `read_u8(0x0031FB9F) & 0x80` | BahamutVoid; DX notes (JP) |
| 224 | Red umbrella | `read_u8(0x00301DA0) & 0x01` | `read_u8(0x0031FBA0) & 0x01` | BahamutVoid; DX notes (JP) |
| 225 | Apple Inn towel | `read_u8(0x00301DA0) & 0x02` | `read_u8(0x0031FBA0) & 0x02` | BahamutVoid; DX notes (JP) |
| 226 | Fish dish fair pass | `read_u8(0x00301DA0) & 0x04` | `read_u8(0x0031FBA0) & 0x04` | BahamutVoid; DX notes (JP) |
| 227 | Meat dish fair pass | `read_u8(0x00301DA0) & 0x08` | `read_u8(0x0031FBA0) & 0x08` | BahamutVoid; DX notes (JP) |
| 228 | Japanese food pass | `read_u8(0x00301DA0) & 0x10` | `read_u8(0x0031FBA0) & 0x10` | BahamutVoid; DX notes (JP) |
| 229 | Chinese food pass | `read_u8(0x00301DA0) & 0x20` | `read_u8(0x0031FBA0) & 0x20` | BahamutVoid; DX notes (JP) |
| 230 | Tasty cookies | `read_u8(0x00301DA0) & 0x40` | `read_u8(0x0031FBA0) & 0x40` | BahamutVoid; DX notes (JP) |
| 231 | Fire warning | `read_u8(0x00301DA0) & 0x80` | `read_u8(0x0031FBA0) & 0x80` | BahamutVoid; DX notes (JP) |
| 232 | Mr. Raccoon's postcard | `read_u8(0x00301DA1) & 0x01` | `read_u8(0x0031FBA1) & 0x01` | BahamutVoid; DX notes (JP) |
| 233 | Big E's ring | `read_u8(0x00301DA1) & 0x02` | `read_u8(0x0031FBA1) & 0x02` | BahamutVoid; DX notes (JP) |
| 234 | Memorial medal 1 | `read_u8(0x00301DA1) & 0x04` | `read_u8(0x0031FBA1) & 0x04` | BahamutVoid; DX notes (JP) |
| 235 | Memorial medal 2 | `read_u8(0x00301DA1) & 0x08` | `read_u8(0x0031FBA1) & 0x08` | BahamutVoid; DX notes (JP) |
| 236 | Memorial medal 3 | `read_u8(0x00301DA1) & 0x10` | `read_u8(0x0031FBA1) & 0x10` | BahamutVoid; DX notes (JP) |
| 237 | Free Lodging Pass | `read_u8(0x00301DA1) & 0x20` | `read_u8(0x0031FBA1) & 0x20` | BahamutVoid; DX notes (JP) |
| 238 | Owner's notes | `read_u8(0x00301DA1) & 0x40` | `read_u8(0x0031FBA1) & 0x40` | BahamutVoid; DX notes (JP) |
| 239 | Land deed | `read_u8(0x00301DA1) & 0x80` | `read_u8(0x0031FBA1) & 0x80` | BahamutVoid; DX notes (JP) |

#### Decisions, Decisions

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 240 | White umbrella | `read_u8(0x00301DA2) & 0x01` | `read_u8(0x0031FBA2) & 0x01` | BahamutVoid; DX notes (JP) |
| 241 | UBCS beret cap | `read_u8(0x00301DA2) & 0x02` | `read_u8(0x0031FBA2) & 0x02` | BahamutVoid; DX notes (JP) |
| 242 | School emblem | `read_u8(0x00301DA2) & 0x04` | `read_u8(0x0031FBA2) & 0x04` | BahamutVoid; DX notes (JP) |
| 243 | Identification paper | `read_u8(0x00301DA2) & 0x08` | `read_u8(0x0031FBA2) & 0x08` | BahamutVoid; DX notes (JP) |
| 244 | Club invitation flyer | `read_u8(0x00301DA2) & 0x10` | `read_u8(0x0031FBA2) & 0x10` | BahamutVoid; DX notes (JP) |
| 245 | Overworn boots | `read_u8(0x00301DA2) & 0x20` | `read_u8(0x0031FBA2) & 0x20` | BahamutVoid; DX notes (JP) |
| 246 | Cell phone strap | `read_u8(0x00301DA2) & 0x40` | `read_u8(0x0031FBA2) & 0x40` | BahamutVoid; DX notes (JP) |
| 247 | Brand new pencils | `read_u8(0x00301DA2) & 0x80` | `read_u8(0x0031FBA2) & 0x80` | BahamutVoid; DX notes (JP) |
| 248 | Peter's article | `read_u8(0x00301DA3) & 0x01` | `read_u8(0x0031FBA3) & 0x01` | BahamutVoid; DX notes (JP) |
| 249 | Mr. Raccoon's ring | `read_u8(0x00301DA3) & 0x02` | `read_u8(0x0031FBA3) & 0x02` | BahamutVoid; DX notes (JP) |
| 250 | Greg's fountain pen | `read_u8(0x00301DA3) & 0x04` | `read_u8(0x0031FBA3) & 0x04` | BahamutVoid; DX notes (JP) |
| 251 | Mental computation trophy | `read_u8(0x00301DA3) & 0x08` | `read_u8(0x0031FBA3) & 0x08` | BahamutVoid; DX notes (JP) |
| 252 | Preserved bee | `read_u8(0x00301DA3) & 0x10` | `read_u8(0x0031FBA3) & 0x10` | BahamutVoid; DX notes (JP) |
| 253 | Small gold principal statue 1 | `read_u8(0x00301DA3) & 0x20` | `read_u8(0x0031FBA3) & 0x20` | BahamutVoid; DX notes (JP) |
| 254 | Small gold principal statue 2 | `read_u8(0x00301DA3) & 0x40` | `read_u8(0x0031FBA3) & 0x40` | BahamutVoid; DX notes (JP) |
| 255 | Small gold principal statue 3 | `read_u8(0x00301DA3) & 0x80` | `read_u8(0x0031FBA3) & 0x80` | BahamutVoid; DX notes (JP) |
| 256 | Small gold principal statue 4 | `read_u8(0x00301DA4) & 0x01` | `read_u8(0x0031FBA4) & 0x01` | BahamutVoid; DX notes (JP) |
| 257 | Peter's notebook | `read_u8(0x00301DA4) & 0x02` | `read_u8(0x0031FBA4) & 0x02` | BahamutVoid; DX notes (JP) |
| 258 | Bed restraints | `read_u8(0x00301DA4) & 0x04` | `read_u8(0x0031FBA4) & 0x04` | BahamutVoid; DX notes (JP) |
| 259 | Peter's photo | `read_u8(0x00301DA4) & 0x08` | `read_u8(0x0031FBA4) & 0x08` | BahamutVoid; DX notes (JP) |

### File 2 items

Shared catalog for Japanese and U.S. File 2. Regional runtime reads: [Japanese File 2](#japanese-file-2).

Names and U.S. collection bits: [BahamutVoid's File 2 notes](https://retroachievements.org/codenotes.php?g=5762). Japanese addresses: DX notes, traced from the Japanese disc code.

#### Kevin

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 0 | Used Jeans | `read_u8(0x00311D58) & 0x01` | `read_u8(0x002FEEC8) & 0x01` | BahamutVoid; DX notes (JP) |
| 1 | Vintage Jacket | `read_u8(0x00311D58) & 0x02` | `read_u8(0x002FEEC8) & 0x02` | BahamutVoid; DX notes (JP) |
| 2 | Flannel Shirt | `read_u8(0x00311D58) & 0x04` | `read_u8(0x002FEEC8) & 0x04` | BahamutVoid; DX notes (JP) |
| 3 | Hairspray | `read_u8(0x00311D58) & 0x08` | `read_u8(0x002FEEC8) & 0x08` | BahamutVoid; DX notes (JP) |
| 4 | Basketball Shoes | `read_u8(0x00311D58) & 0x10` | `read_u8(0x002FEEC8) & 0x10` | BahamutVoid; DX notes (JP) |
| 5 | Car Air Freshener | `read_u8(0x00311D58) & 0x20` | `read_u8(0x002FEEC8) & 0x20` | BahamutVoid; DX notes (JP) |
| 6 | Race Poster | `read_u8(0x00311D58) & 0x40` | `read_u8(0x002FEEC8) & 0x40` | BahamutVoid; DX notes (JP) |
| 7 | Sparkplug Lighter | `read_u8(0x00311D58) & 0x80` | `read_u8(0x002FEEC8) & 0x80` | BahamutVoid; DX notes (JP) |
| 8 | Cigarette Warning | `read_u8(0x00311D59) & 0x01` | `read_u8(0x002FEEC9) & 0x01` | BahamutVoid; DX notes (JP) |
| 9 | "Ultimate Clean" | `read_u8(0x00311D59) & 0x02` | `read_u8(0x002FEEC9) & 0x02` | BahamutVoid; DX notes (JP) |
| 10 | Dustcloth | `read_u8(0x00311D59) & 0x04` | `read_u8(0x002FEEC9) & 0x04` | BahamutVoid; DX notes (JP) |
| 11 | Ball cap | `read_u8(0x00311D59) & 0x08` | `read_u8(0x002FEEC9) & 0x08` | BahamutVoid; DX notes (JP) |
| 12 | Beer Coupon | `read_u8(0x00311D59) & 0x10` | `read_u8(0x002FEEC9) & 0x10` | BahamutVoid; DX notes (JP) |
| 13 | Old Baseball | `read_u8(0x00311D59) & 0x20` | `read_u8(0x002FEEC9) & 0x20` | BahamutVoid; DX notes (JP) |
| 14 | "Hedonism" | `read_u8(0x00311D59) & 0x40` | `read_u8(0x002FEEC9) & 0x40` | BahamutVoid; DX notes (JP) |
| 15 | Strong Glove | `read_u8(0x00311D59) & 0x80` | `read_u8(0x002FEEC9) & 0x80` | BahamutVoid; DX notes (JP) |
| 16 | Portable Ashtray | `read_u8(0x00311D5A) & 0x01` | `read_u8(0x002FEECA) & 0x01` | BahamutVoid; DX notes (JP) |
| 17 | S.T.A.R.S. Badge | `read_u8(0x00311D5A) & 0x02` | `read_u8(0x002FEECA) & 0x02` | BahamutVoid; DX notes (JP) |
| 18 | Key Case | `read_u8(0x00311D5A) & 0x04` | `read_u8(0x002FEECA) & 0x04` | BahamutVoid; DX notes (JP) |
| 19 | "Make Up for Loss" | `read_u8(0x00311D5A) & 0x08` | `read_u8(0x002FEECA) & 0x08` | BahamutVoid; DX notes (JP) |

#### Mark

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 20 | Army Pants | `read_u8(0x00311D5A) & 0x10` | `read_u8(0x002FEECA) & 0x10` | BahamutVoid; DX notes (JP) |
| 21 | Leather Shoes | `read_u8(0x00311D5A) & 0x20` | `read_u8(0x002FEECA) & 0x20` | BahamutVoid; DX notes (JP) |
| 22 | Army Cap | `read_u8(0x00311D5A) & 0x40` | `read_u8(0x002FEECA) & 0x40` | BahamutVoid; DX notes (JP) |
| 23 | Army Shirt | `read_u8(0x00311D5A) & 0x80` | `read_u8(0x002FEECA) & 0x80` | BahamutVoid; DX notes (JP) |
| 24 | Medal | `read_u8(0x00311D5B) & 0x01` | `read_u8(0x002FEECB) & 0x01` | BahamutVoid; DX notes (JP) |
| 25 | "EZ Cooking 4 Men" | `read_u8(0x00311D5B) & 0x02` | `read_u8(0x002FEECB) & 0x02` | BahamutVoid; DX notes (JP) |
| 26 | Forbidden Recipe | `read_u8(0x00311D5B) & 0x04` | `read_u8(0x002FEECB) & 0x04` | BahamutVoid; DX notes (JP) |
| 27 | Cooking Set | `read_u8(0x00311D5B) & 0x08` | `read_u8(0x002FEECB) & 0x08` | BahamutVoid; DX notes (JP) |
| 28 | "Criminal Mind" | `read_u8(0x00311D5B) & 0x10` | `read_u8(0x002FEECB) & 0x10` | BahamutVoid; DX notes (JP) |
| 29 | Afro Wig | `read_u8(0x00311D5B) & 0x20` | `read_u8(0x002FEECB) & 0x20` | BahamutVoid; DX notes (JP) |
| 30 | Town Info Magazine | `read_u8(0x00311D5B) & 0x40` | `read_u8(0x002FEECB) & 0x40` | BahamutVoid; DX notes (JP) |
| 31 | Hair Pamphlet | `read_u8(0x00311D5B) & 0x80` | `read_u8(0x002FEECB) & 0x80` | BahamutVoid; DX notes (JP) |
| 32 | Special Detergent | `read_u8(0x00311D5C) & 0x01` | `read_u8(0x002FEECC) & 0x01` | BahamutVoid; DX notes (JP) |
| 33 | Sale Flyer | `read_u8(0x00311D5C) & 0x02` | `read_u8(0x002FEECC) & 0x02` | BahamutVoid; DX notes (JP) |
| 34 | Club Tickets | `read_u8(0x00311D5C) & 0x04` | `read_u8(0x002FEECC) & 0x04` | BahamutVoid; DX notes (JP) |
| 35 | Army Guide | `read_u8(0x00311D5C) & 0x08` | `read_u8(0x002FEECC) & 0x08` | BahamutVoid; DX notes (JP) |
| 36 | Opera Tickets | `read_u8(0x00311D5C) & 0x10` | `read_u8(0x002FEECC) & 0x10` | BahamutVoid; DX notes (JP) |
| 37 | Liquor Ad | `read_u8(0x00311D5C) & 0x20` | `read_u8(0x002FEECC) & 0x20` | BahamutVoid; DX notes (JP) |
| 38 | Nice Flask | `read_u8(0x00311D5C) & 0x40` | `read_u8(0x002FEECC) & 0x40` | BahamutVoid; DX notes (JP) |
| 39 | "Justice" | `read_u8(0x00311D5C) & 0x80` | `read_u8(0x002FEECC) & 0x80` | BahamutVoid; DX notes (JP) |

#### Jim

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 40 | Waterproof Parka | `read_u8(0x00311D5D) & 0x01` | `read_u8(0x002FEECD) & 0x01` | BahamutVoid; DX notes (JP) |
| 41 | Biking Shoes | `read_u8(0x00311D5D) & 0x02` | `read_u8(0x002FEECD) & 0x02` | BahamutVoid; DX notes (JP) |
| 42 | Racing Pants | `read_u8(0x00311D5D) & 0x04` | `read_u8(0x002FEECD) & 0x04` | BahamutVoid; DX notes (JP) |
| 43 | Racing Helmet | `read_u8(0x00311D5D) & 0x08` | `read_u8(0x002FEECD) & 0x08` | BahamutVoid; DX notes (JP) |
| 44 | Fanny Pack | `read_u8(0x00311D5D) & 0x10` | `read_u8(0x002FEECD) & 0x10` | BahamutVoid; DX notes (JP) |
| 45 | Crossword Cards | `read_u8(0x00311D5D) & 0x20` | `read_u8(0x002FEECD) & 0x20` | BahamutVoid; DX notes (JP) |
| 46 | Stopwatch | `read_u8(0x00311D5D) & 0x40` | `read_u8(0x002FEECD) & 0x40` | BahamutVoid; DX notes (JP) |
| 47 | Perfect Dictionary | `read_u8(0x00311D5D) & 0x80` | `read_u8(0x002FEECD) & 0x80` | BahamutVoid; DX notes (JP) |
| 48 | "Puzzle 100" | `read_u8(0x00311D5E) & 0x01` | `read_u8(0x002FEECE) & 0x01` | BahamutVoid; DX notes (JP) |
| 49 | Custom Shoes | `read_u8(0x00311D5E) & 0x02` | `read_u8(0x002FEECE) & 0x02` | BahamutVoid; DX notes (JP) |
| 50 | Luxurious Shoehorn | `read_u8(0x00311D5E) & 0x04` | `read_u8(0x002FEECE) & 0x04` | BahamutVoid; DX notes (JP) |
| 51 | Wooden Clogs | `read_u8(0x00311D5E) & 0x08` | `read_u8(0x002FEECE) & 0x08` | BahamutVoid; DX notes (JP) |
| 52 | Basketball Ticket | `read_u8(0x00311D5E) & 0x10` | `read_u8(0x002FEECE) & 0x10` | BahamutVoid; DX notes (JP) |
| 53 | Memorial Sneakers | `read_u8(0x00311D5E) & 0x20` | `read_u8(0x002FEECE) & 0x20` | BahamutVoid; DX notes (JP) |
| 54 | Light-up Shoes | `read_u8(0x00311D5E) & 0x40` | `read_u8(0x002FEECE) & 0x40` | BahamutVoid; DX notes (JP) |
| 55 | "Shoes Monthly" | `read_u8(0x00311D5E) & 0x80` | `read_u8(0x002FEECE) & 0x80` | BahamutVoid; DX notes (JP) |
| 56 | Wristband | `read_u8(0x00311D5F) & 0x01` | `read_u8(0x002FEECF) & 0x01` | BahamutVoid; DX notes (JP) |
| 57 | Chicken Sneakers | `read_u8(0x00311D5F) & 0x02` | `read_u8(0x002FEECF) & 0x02` | BahamutVoid; DX notes (JP) |
| 58 | Deodorizing Spray | `read_u8(0x00311D5F) & 0x04` | `read_u8(0x002FEECF) & 0x04` | BahamutVoid; DX notes (JP) |
| 59 | Cyber Shoes | `read_u8(0x00311D5F) & 0x08` | `read_u8(0x002FEECF) & 0x08` | BahamutVoid; DX notes (JP) |

#### George

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 60 | Exam Set | `read_u8(0x00311D5F) & 0x10` | `read_u8(0x002FEECF) & 0x10` | BahamutVoid; DX notes (JP) |
| 61 | Loafers | `read_u8(0x00311D5F) & 0x20` | `read_u8(0x002FEECF) & 0x20` | BahamutVoid; DX notes (JP) |
| 62 | O.R. Scrubs | `read_u8(0x00311D5F) & 0x40` | `read_u8(0x002FEECF) & 0x40` | BahamutVoid; DX notes (JP) |
| 63 | Super Stethoscope | `read_u8(0x00311D5F) & 0x80` | `read_u8(0x002FEECF) & 0x80` | BahamutVoid; DX notes (JP) |
| 64 | Space-age T-shirt | `read_u8(0x00311D60) & 0x01` | `read_u8(0x002FEED0) & 0x01` | BahamutVoid; DX notes (JP) |
| 65 | "World Medicine" | `read_u8(0x00311D60) & 0x02` | `read_u8(0x002FEED0) & 0x02` | BahamutVoid; DX notes (JP) |
| 66 | Chipped Scalpel | `read_u8(0x00311D60) & 0x04` | `read_u8(0x002FEED0) & 0x04` | BahamutVoid; DX notes (JP) |
| 67 | Nurse's Watch | `read_u8(0x00311D60) & 0x08` | `read_u8(0x002FEED0) & 0x08` | BahamutVoid; DX notes (JP) |
| 68 | "Outdoor Guide" | `read_u8(0x00311D60) & 0x10` | `read_u8(0x002FEED0) & 0x10` | BahamutVoid; DX notes (JP) |
| 69 | Instant Photograph | `read_u8(0x00311D60) & 0x20` | `read_u8(0x002FEED0) & 0x20` | BahamutVoid; DX notes (JP) |
| 70 | Rabbit Pocket Watch | `read_u8(0x00311D60) & 0x40` | `read_u8(0x002FEED0) & 0x40` | BahamutVoid; DX notes (JP) |
| 71 | "Modern Medicine" | `read_u8(0x00311D60) & 0x80` | `read_u8(0x002FEED0) & 0x80` | BahamutVoid; DX notes (JP) |
| 72 | Emergency Penlight | `read_u8(0x00311D61) & 0x01` | `read_u8(0x002FEED1) & 0x01` | BahamutVoid; DX notes (JP) |
| 73 | Climbing Spikes | `read_u8(0x00311D61) & 0x02` | `read_u8(0x002FEED1) & 0x02` | BahamutVoid; DX notes (JP) |
| 74 | Mr. Raccoon Watch | `read_u8(0x00311D61) & 0x04` | `read_u8(0x002FEED1) & 0x04` | BahamutVoid; DX notes (JP) |
| 75 | Imperial Watch | `read_u8(0x00311D61) & 0x08` | `read_u8(0x002FEED1) & 0x08` | BahamutVoid; DX notes (JP) |
| 76 | "Lost Love" | `read_u8(0x00311D61) & 0x10` | `read_u8(0x002FEED1) & 0x10` | BahamutVoid; DX notes (JP) |
| 77 | Pill Case Watch | `read_u8(0x00311D61) & 0x20` | `read_u8(0x002FEED1) & 0x20` | BahamutVoid; DX notes (JP) |
| 78 | Large Watch | `read_u8(0x00311D61) & 0x40` | `read_u8(0x002FEED1) & 0x40` | BahamutVoid; DX notes (JP) |
| 79 | Old Magazine | `read_u8(0x00311D61) & 0x80` | `read_u8(0x002FEED1) & 0x80` | BahamutVoid; DX notes (JP) |

#### David

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 80 | Suede Pants | `read_u8(0x00311D62) & 0x01` | `read_u8(0x002FEED2) & 0x01` | BahamutVoid; DX notes (JP) |
| 81 | "The Body's Limit" | `read_u8(0x00311D62) & 0x02` | `read_u8(0x002FEED2) & 0x02` | BahamutVoid; DX notes (JP) |
| 82 | Wild Cologne | `read_u8(0x00311D62) & 0x04` | `read_u8(0x002FEED2) & 0x04` | BahamutVoid; DX notes (JP) |
| 83 | "Barefoot Healing" | `read_u8(0x00311D62) & 0x08` | `read_u8(0x002FEED2) & 0x08` | BahamutVoid; DX notes (JP) |
| 84 | Wild Briefs | `read_u8(0x00311D62) & 0x10` | `read_u8(0x002FEED2) & 0x10` | BahamutVoid; DX notes (JP) |
| 85 | Camera Wrench | `read_u8(0x00311D62) & 0x20` | `read_u8(0x002FEED2) & 0x20` | BahamutVoid; DX notes (JP) |
| 86 | Lion Wrench | `read_u8(0x00311D62) & 0x40` | `read_u8(0x002FEED2) & 0x40` | BahamutVoid; DX notes (JP) |
| 87 | Long Wrench | `read_u8(0x00311D62) & 0x80` | `read_u8(0x002FEED2) & 0x80` | BahamutVoid; DX notes (JP) |
| 88 | Tool Cleaner | `read_u8(0x00311D63) & 0x01` | `read_u8(0x002FEED3) & 0x01` | BahamutVoid; DX notes (JP) |
| 89 | Bloody Goggles | `read_u8(0x00311D63) & 0x02` | `read_u8(0x002FEED3) & 0x02` | BahamutVoid; DX notes (JP) |
| 90 | "Survive!" | `read_u8(0x00311D63) & 0x04` | `read_u8(0x002FEED3) & 0x04` | BahamutVoid; DX notes (JP) |
| 91 | Beast Claw | `read_u8(0x00311D63) & 0x08` | `read_u8(0x002FEED3) & 0x08` | BahamutVoid; DX notes (JP) |
| 92 | 3 Minute Cement | `read_u8(0x00311D63) & 0x10` | `read_u8(0x002FEED3) & 0x10` | BahamutVoid; DX notes (JP) |
| 93 | Nanomeasure | `read_u8(0x00311D63) & 0x20` | `read_u8(0x002FEED3) & 0x20` | BahamutVoid; DX notes (JP) |
| 94 | "School Spirt" | `read_u8(0x00311D63) & 0x40` | `read_u8(0x002FEED3) & 0x40` | BahamutVoid; DX notes (JP) |
| 95 | Japanese Jacket | `read_u8(0x00311D63) & 0x80` | `read_u8(0x002FEED3) & 0x80` | BahamutVoid; DX notes (JP) |
| 96 | Small File | `read_u8(0x00311D64) & 0x01` | `read_u8(0x002FEED4) & 0x01` | BahamutVoid; DX notes (JP) |
| 97 | "Super Pliers" | `read_u8(0x00311D64) & 0x02` | `read_u8(0x002FEED4) & 0x02` | BahamutVoid; DX notes (JP) |
| 98 | Mermaid Claw | `read_u8(0x00311D64) & 0x04` | `read_u8(0x002FEED4) & 0x04` | BahamutVoid; DX notes (JP) |
| 99 | Lion Wooden Sword | `read_u8(0x00311D64) & 0x08` | `read_u8(0x002FEED4) & 0x08` | BahamutVoid; DX notes (JP) |

#### Alyssa

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 100 | Forgotten Gi | `read_u8(0x00311D64) & 0x10` | `read_u8(0x002FEED4) & 0x10` | BahamutVoid; DX notes (JP) |
| 101 | Olympic Book | `read_u8(0x00311D64) & 0x20` | `read_u8(0x002FEED4) & 0x20` | BahamutVoid; DX notes (JP) |
| 102 | Black Belt | `read_u8(0x00311D64) & 0x40` | `read_u8(0x002FEED4) & 0x40` | BahamutVoid; DX notes (JP) |
| 103 | Thermal Underwear | `read_u8(0x00311D64) & 0x80` | `read_u8(0x002FEED4) & 0x80` | BahamutVoid; DX notes (JP) |
| 104 | Japanese Cloth | `read_u8(0x00311D65) & 0x01` | `read_u8(0x002FEED5) & 0x01` | BahamutVoid; DX notes (JP) |
| 105 | Auto Card Case | `read_u8(0x00311D65) & 0x02` | `read_u8(0x002FEED5) & 0x02` | BahamutVoid; DX notes (JP) |
| 106 | Digital Camera | `read_u8(0x00311D65) & 0x04` | `read_u8(0x002FEED5) & 0x04` | BahamutVoid; DX notes (JP) |
| 107 | Suspicious Film | `read_u8(0x00311D65) & 0x08` | `read_u8(0x002FEED5) & 0x08` | BahamutVoid; DX notes (JP) |
| 108 | Pain Patch | `read_u8(0x00311D65) & 0x10` | `read_u8(0x002FEED5) & 0x10` | BahamutVoid; DX notes (JP) |
| 109 | Tears of Aglaia | `read_u8(0x00311D65) & 0x20` | `read_u8(0x002FEED5) & 0x20` | BahamutVoid; DX notes (JP) |
| 110 | Diet Patch | `read_u8(0x00311D65) & 0x40` | `read_u8(0x002FEED5) & 0x40` | BahamutVoid; DX notes (JP) |
| 111 | Antique Pen | `read_u8(0x00311D65) & 0x80` | `read_u8(0x002FEED5) & 0x80` | BahamutVoid; DX notes (JP) |
| 112 | Bullet Lipstick | `read_u8(0x00311D66) & 0x01` | `read_u8(0x002FEED6) & 0x01` | BahamutVoid; DX notes (JP) |
| 113 | Fancy Meal Coupon | `read_u8(0x00311D66) & 0x02` | `read_u8(0x002FEED6) & 0x02` | BahamutVoid; DX notes (JP) |
| 114 | Slimming Necklace | `read_u8(0x00311D66) & 0x04` | `read_u8(0x002FEED6) & 0x04` | BahamutVoid; DX notes (JP) |
| 115 | Anti-fart Patch | `read_u8(0x00311D66) & 0x08` | `read_u8(0x002FEED6) & 0x08` | BahamutVoid; DX notes (JP) |
| 116 | Chin Patch | `read_u8(0x00311D66) & 0x10` | `read_u8(0x002FEED6) & 0x10` | BahamutVoid; DX notes (JP) |
| 117 | Rose Oil | `read_u8(0x00311D66) & 0x20` | `read_u8(0x002FEED6) & 0x20` | BahamutVoid; DX notes (JP) |
| 118 | Herbal Medicine | `read_u8(0x00311D66) & 0x40` | `read_u8(0x002FEED6) & 0x40` | BahamutVoid; DX notes (JP) |
| 119 | Treasure Map | `read_u8(0x00311D66) & 0x80` | `read_u8(0x002FEED6) & 0x80` | BahamutVoid; DX notes (JP) |

#### Yoko

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 120 | Kung Fu Pants | `read_u8(0x00311D67) & 0x01` | `read_u8(0x002FEED7) & 0x01` | BahamutVoid; DX notes (JP) |
| 121 | Chinese Cap | `read_u8(0x00311D67) & 0x02` | `read_u8(0x002FEED7) & 0x02` | BahamutVoid; DX notes (JP) |
| 122 | "Simple Chinese" | `read_u8(0x00311D67) & 0x04` | `read_u8(0x002FEED7) & 0x04` | BahamutVoid; DX notes (JP) |
| 123 | Kung Fu Top | `read_u8(0x00311D67) & 0x08` | `read_u8(0x002FEED7) & 0x08` | BahamutVoid; DX notes (JP) |
| 124 | Kung Fu Shoes | `read_u8(0x00311D67) & 0x10` | `read_u8(0x002FEED7) & 0x10` | BahamutVoid; DX notes (JP) |
| 125 | Flowery Yukata | `read_u8(0x00311D67) & 0x20` | `read_u8(0x002FEED7) & 0x20` | BahamutVoid; DX notes (JP) |
| 126 | Make-up Set | `read_u8(0x00311D67) & 0x40` | `read_u8(0x002FEED7) & 0x40` | BahamutVoid; DX notes (JP) |
| 127 | Salon Pamphlet | `read_u8(0x00311D67) & 0x80` | `read_u8(0x002FEED7) & 0x80` | BahamutVoid; DX notes (JP) |
| 128 | Floppy Disk | `read_u8(0x00311D68) & 0x01` | `read_u8(0x002FEED8) & 0x01` | BahamutVoid; DX notes (JP) |
| 129 | "Making Friends" | `read_u8(0x00311D68) & 0x02` | `read_u8(0x002FEED8) & 0x02` | BahamutVoid; DX notes (JP) |
| 130 | Young Girls' Comic | `read_u8(0x00311D68) & 0x04` | `read_u8(0x002FEED8) & 0x04` | BahamutVoid; DX notes (JP) |
| 131 | "Get Over It" | `read_u8(0x00311D68) & 0x08` | `read_u8(0x002FEED8) & 0x08` | BahamutVoid; DX notes (JP) |
| 132 | Tattered Notebook | `read_u8(0x00311D68) & 0x10` | `read_u8(0x002FEED8) & 0x10` | BahamutVoid; DX notes (JP) |
| 133 | "Being Open" | `read_u8(0x00311D68) & 0x20` | `read_u8(0x002FEED8) & 0x20` | BahamutVoid; DX notes (JP) |
| 134 | Old Photo | `read_u8(0x00311D68) & 0x40` | `read_u8(0x002FEED8) & 0x40` | BahamutVoid; DX notes (JP) |
| 135 | Lab Uniform | `read_u8(0x00311D68) & 0x80` | `read_u8(0x002FEED8) & 0x80` | BahamutVoid; DX notes (JP) |
| 136 | Ad Pamphlet | `read_u8(0x00311D69) & 0x01` | `read_u8(0x002FEED9) & 0x01` | BahamutVoid; DX notes (JP) |
| 137 | Gold Glasses | `read_u8(0x00311D69) & 0x02` | `read_u8(0x002FEED9) & 0x02` | BahamutVoid; DX notes (JP) |
| 138 | Headache Medicine | `read_u8(0x00311D69) & 0x04` | `read_u8(0x002FEED9) & 0x04` | BahamutVoid; DX notes (JP) |
| 139 | Prescription Slip | `read_u8(0x00311D69) & 0x08` | `read_u8(0x002FEED9) & 0x08` | BahamutVoid; DX notes (JP) |

#### Cindy

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 140 | Short Boots | `read_u8(0x00311D69) & 0x10` | `read_u8(0x002FEED9) & 0x10` | BahamutVoid; DX notes (JP) |
| 141 | Tight Jacket | `read_u8(0x00311D69) & 0x20` | `read_u8(0x002FEED9) & 0x20` | BahamutVoid; DX notes (JP) |
| 142 | Leather Belt | `read_u8(0x00311D69) & 0x40` | `read_u8(0x002FEED9) & 0x40` | BahamutVoid; DX notes (JP) |
| 143 | Leather Pants | `read_u8(0x00311D69) & 0x80` | `read_u8(0x002FEED9) & 0x80` | BahamutVoid; DX notes (JP) |
| 144 | "Biker Gals" | `read_u8(0x00311D6A) & 0x01` | `read_u8(0x002FEEDA) & 0x01` | BahamutVoid; DX notes (JP) |
| 145 | Zoo Coaster | `read_u8(0x00311D6A) & 0x02` | `read_u8(0x002FEEDA) & 0x02` | BahamutVoid; DX notes (JP) |
| 146 | "Sleepy Raccoon" | `read_u8(0x00311D6A) & 0x04` | `read_u8(0x002FEEDA) & 0x04` | BahamutVoid; DX notes (JP) |
| 147 | Raccoon Cookies | `read_u8(0x00311D6A) & 0x08` | `read_u8(0x002FEEDA) & 0x08` | BahamutVoid; DX notes (JP) |
| 148 | "Acquaintances" | `read_u8(0x00311D6A) & 0x10` | `read_u8(0x002FEEDA) & 0x10` | BahamutVoid; DX notes (JP) |
| 149 | Aphrodite Cosmetic | `read_u8(0x00311D6A) & 0x20` | `read_u8(0x002FEEDA) & 0x20` | BahamutVoid; DX notes (JP) |
| 150 | Energy Drink | `read_u8(0x00311D6A) & 0x40` | `read_u8(0x002FEEDA) & 0x40` | BahamutVoid; DX notes (JP) |
| 151 | Beauty Jelly | `read_u8(0x00311D6A) & 0x80` | `read_u8(0x002FEEDA) & 0x80` | BahamutVoid; DX notes (JP) |
| 152 | Herb Tea | `read_u8(0x00311D6B) & 0x01` | `read_u8(0x002FEEDB) & 0x01` | BahamutVoid; DX notes (JP) |
| 153 | Deluxe Sunblock | `read_u8(0x00311D6B) & 0x02` | `read_u8(0x002FEEDB) & 0x02` | BahamutVoid; DX notes (JP) |
| 154 | Plant Foundation | `read_u8(0x00311D6B) & 0x04` | `read_u8(0x002FEEDB) & 0x04` | BahamutVoid; DX notes (JP) |
| 155 | Beauty Cream | `read_u8(0x00311D6B) & 0x08` | `read_u8(0x002FEEDB) & 0x08` | BahamutVoid; DX notes (JP) |
| 156 | Cute Apron | `read_u8(0x00311D6B) & 0x10` | `read_u8(0x002FEEDB) & 0x10` | BahamutVoid; DX notes (JP) |
| 157 | Moisturizer | `read_u8(0x00311D6B) & 0x20` | `read_u8(0x002FEEDB) & 0x20` | BahamutVoid; DX notes (JP) |
| 158 | Herb Cream | `read_u8(0x00311D6B) & 0x40` | `read_u8(0x002FEEDB) & 0x40` | BahamutVoid; DX notes (JP) |
| 159 | Changing Doll | `read_u8(0x00311D6B) & 0x80` | `read_u8(0x002FEEDB) & 0x80` | BahamutVoid; DX notes (JP) |

#### Wild Things

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 160 | Green Umbrella | `read_u8(0x00311D6C) & 0x01` | `read_u8(0x002FEEDC) & 0x01` | BahamutVoid; DX notes (JP) |
| 161 | Pay Stub | `read_u8(0x00311D6C) & 0x02` | `read_u8(0x002FEEDC) & 0x02` | BahamutVoid; DX notes (JP) |
| 162 | "Raccoon Snacks" | `read_u8(0x00311D6C) & 0x04` | `read_u8(0x002FEEDC) & 0x04` | BahamutVoid; DX notes (JP) |
| 163 | Admission Ticket | `read_u8(0x00311D6C) & 0x08` | `read_u8(0x002FEEDC) & 0x08` | BahamutVoid; DX notes (JP) |
| 164 | Silver Spoon | `read_u8(0x00311D6C) & 0x10` | `read_u8(0x002FEEDC) & 0x10` | BahamutVoid; DX notes (JP) |
| 165 | Wetsuit | `read_u8(0x00311D6C) & 0x20` | `read_u8(0x002FEEDC) & 0x20` | BahamutVoid; DX notes (JP) |
| 166 | Plush Elephant | `read_u8(0x00311D6C) & 0x40` | `read_u8(0x002FEEDC) & 0x40` | BahamutVoid; DX notes (JP) |
| 167 | Plush Lion | `read_u8(0x00311D6C) & 0x80` | `read_u8(0x002FEEDC) & 0x80` | BahamutVoid; DX notes (JP) |
| 168 | Snake Ashtray | `read_u8(0x00311D6D) & 0x01` | `read_u8(0x002FEEDD) & 0x01` | BahamutVoid; DX notes (JP) |
| 169 | "Power Manure" | `read_u8(0x00311D6D) & 0x02` | `read_u8(0x002FEEDD) & 0x02` | BahamutVoid; DX notes (JP) |
| 170 | High-tech Planter | `read_u8(0x00311D6D) & 0x04` | `read_u8(0x002FEEDD) & 0x04` | BahamutVoid; DX notes (JP) |
| 171 | "Expand Your Mind" | `read_u8(0x00311D6D) & 0x08` | `read_u8(0x002FEEDD) & 0x08` | BahamutVoid; DX notes (JP) |
| 172 | Bird Tie Tack | `read_u8(0x00311D6D) & 0x10` | `read_u8(0x002FEEDD) & 0x10` | BahamutVoid; DX notes (JP) |
| 173 | Alligator Handbag | `read_u8(0x00311D6D) & 0x20` | `read_u8(0x002FEEDD) & 0x20` | BahamutVoid; DX notes (JP) |
| 174 | Restaurant Coupon | `read_u8(0x00311D6D) & 0x40` | `read_u8(0x002FEEDD) & 0x40` | BahamutVoid; DX notes (JP) |
| 175 | Snakeskin Tie | `read_u8(0x00311D6D) & 0x80` | `read_u8(0x002FEEDD) & 0x80` | BahamutVoid; DX notes (JP) |
| 176 | Tusk Knife | `read_u8(0x00311D6E) & 0x01` | `read_u8(0x002FEEDE) & 0x01` | BahamutVoid; DX notes (JP) |
| 177 | Gator Washboard | `read_u8(0x00311D6E) & 0x02` | `read_u8(0x002FEEDE) & 0x02` | BahamutVoid; DX notes (JP) |
| 178 | Feather Pen | `read_u8(0x00311D6E) & 0x04` | `read_u8(0x002FEEDE) & 0x04` | BahamutVoid; DX notes (JP) |
| 179 | Sun Visor | `read_u8(0x00311D6E) & 0x08` | `read_u8(0x002FEEDE) & 0x08` | BahamutVoid; DX notes (JP) |

#### Underbelly

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 180 | Silver Umbrella | `read_u8(0x00311D6E) & 0x10` | `read_u8(0x002FEEDE) & 0x10` | BahamutVoid; DX notes (JP) |
| 181 | Commuter Pass | `read_u8(0x00311D6E) & 0x20` | `read_u8(0x002FEEDE) & 0x20` | BahamutVoid; DX notes (JP) |
| 182 | Evacuation Guide | `read_u8(0x00311D6E) & 0x40` | `read_u8(0x002FEEDE) & 0x40` | BahamutVoid; DX notes (JP) |
| 183 | Employee List | `read_u8(0x00311D6E) & 0x80` | `read_u8(0x002FEEDE) & 0x80` | BahamutVoid; DX notes (JP) |
| 184 | "99 Questions" | `read_u8(0x00311D6F) & 0x01` | `read_u8(0x002FEEDF) & 0x01` | BahamutVoid; DX notes (JP) |
| 185 | Ad Poster | `read_u8(0x00311D6F) & 0x02` | `read_u8(0x002FEEDF) & 0x02` | BahamutVoid; DX notes (JP) |
| 186 | Ticket Book | `read_u8(0x00311D6F) & 0x04` | `read_u8(0x002FEEDF) & 0x04` | BahamutVoid; DX notes (JP) |
| 187 | Button | `read_u8(0x00311D6F) & 0x08` | `read_u8(0x002FEEDF) & 0x08` | BahamutVoid; DX notes (JP) |
| 188 | Test Book | `read_u8(0x00311D6F) & 0x10` | `read_u8(0x002FEEDF) & 0x10` | BahamutVoid; DX notes (JP) |
| 189 | Manners Poster | `read_u8(0x00311D6F) & 0x20` | `read_u8(0x002FEEDF) & 0x20` | BahamutVoid; DX notes (JP) |
| 190 | Employee ID Card | `read_u8(0x00311D6F) & 0x40` | `read_u8(0x002FEEDF) & 0x40` | BahamutVoid; DX notes (JP) |
| 191 | Red Orb | `read_u8(0x00311D6F) & 0x80` | `read_u8(0x002FEEDF) & 0x80` | BahamutVoid; DX notes (JP) |
| 192 | "Molemen Attack!" | `read_u8(0x00311D70) & 0x01` | `read_u8(0x002FEEE0) & 0x01` | BahamutVoid; DX notes (JP) |
| 193 | "Fear of the Dark" | `read_u8(0x00311D70) & 0x02` | `read_u8(0x002FEEE0) & 0x02` | BahamutVoid; DX notes (JP) |
| 194 | Wet Matches | `read_u8(0x00311D70) & 0x04` | `read_u8(0x002FEEE0) & 0x04` | BahamutVoid; DX notes (JP) |
| 195 | Emergency Rations | `read_u8(0x00311D70) & 0x08` | `read_u8(0x002FEEE0) & 0x08` | BahamutVoid; DX notes (JP) |
| 196 | Subway Cap | `read_u8(0x00311D70) & 0x10` | `read_u8(0x002FEEE0) & 0x10` | BahamutVoid; DX notes (JP) |
| 197 | Rulebook | `read_u8(0x00311D70) & 0x20` | `read_u8(0x002FEEE0) & 0x20` | BahamutVoid; DX notes (JP) |
| 198 | "The Inquisitor" | `read_u8(0x00311D70) & 0x40` | `read_u8(0x002FEEE0) & 0x40` | BahamutVoid; DX notes (JP) |
| 199 | Road Map | `read_u8(0x00311D70) & 0x80` | `read_u8(0x002FEEE0) & 0x80` | BahamutVoid; DX notes (JP) |

#### Flashback

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 200 | Crimson Umbrella | `read_u8(0x00311D71) & 0x01` | `read_u8(0x002FEEE1) & 0x01` | BahamutVoid; DX notes (JP) |
| 201 | Patient List | `read_u8(0x00311D71) & 0x02` | `read_u8(0x002FEEE1) & 0x02` | BahamutVoid; DX notes (JP) |
| 202 | Torn nurse Uniform | `read_u8(0x00311D71) & 0x04` | `read_u8(0x002FEEE1) & 0x04` | BahamutVoid; DX notes (JP) |
| 203 | Rusty Stethoscope | `read_u8(0x00311D71) & 0x08` | `read_u8(0x002FEEE1) & 0x08` | BahamutVoid; DX notes (JP) |
| 204 | Medicine Bottle | `read_u8(0x00311D71) & 0x10` | `read_u8(0x002FEEE1) & 0x10` | BahamutVoid; DX notes (JP) |
| 205 | Exam Poster | `read_u8(0x00311D71) & 0x20` | `read_u8(0x002FEEE1) & 0x20` | BahamutVoid; DX notes (JP) |
| 206 | Flower Blocks | `read_u8(0x00311D71) & 0x40` | `read_u8(0x002FEEE1) & 0x40` | BahamutVoid; DX notes (JP) |
| 207 | Fine Stethoscope | `read_u8(0x00311D71) & 0x80` | `read_u8(0x002FEEE1) & 0x80` | BahamutVoid; DX notes (JP) |
| 208 | "Talk to Plants" | `read_u8(0x00311D72) & 0x01` | `read_u8(0x002FEEE2) & 0x01` | BahamutVoid; DX notes (JP) |
| 209 | Protest Handbill | `read_u8(0x00311D72) & 0x02` | `read_u8(0x002FEEE2) & 0x02` | BahamutVoid; DX notes (JP) |
| 210 | Flower Bookmark | `read_u8(0x00311D72) & 0x04` | `read_u8(0x002FEEE2) & 0x04` | BahamutVoid; DX notes (JP) |
| 211 | Guide sign | `read_u8(0x00311D72) & 0x08` | `read_u8(0x002FEEE2) & 0x08` | BahamutVoid; DX notes (JP) |
| 212 | Nitroglycerine | `read_u8(0x00311D72) & 0x10` | `read_u8(0x002FEEE2) & 0x10` | BahamutVoid; DX notes (JP) |
| 213 | Nametag | `read_u8(0x00311D72) & 0x20` | `read_u8(0x002FEEE2) & 0x20` | BahamutVoid; DX notes (JP) |
| 214 | Old Pills | `read_u8(0x00311D72) & 0x40` | `read_u8(0x002FEEE2) & 0x40` | BahamutVoid; DX notes (JP) |
| 215 | Rusty Ring | `read_u8(0x00311D72) & 0x80` | `read_u8(0x002FEEE2) & 0x80` | BahamutVoid; DX notes (JP) |
| 216 | Rusty Nightstick | `read_u8(0x00311D73) & 0x01` | `read_u8(0x002FEEE3) & 0x01` | BahamutVoid; DX notes (JP) |
| 217 | "Last Moments" | `read_u8(0x00311D73) & 0x02` | `read_u8(0x002FEEE3) & 0x02` | BahamutVoid; DX notes (JP) |
| 218 | Sketchbook | `read_u8(0x00311D73) & 0x04` | `read_u8(0x002FEEE3) & 0x04` | BahamutVoid; DX notes (JP) |
| 219 | Bait Worm | `read_u8(0x00311D73) & 0x08` | `read_u8(0x002FEEE3) & 0x08` | BahamutVoid; DX notes (JP) |

#### Desperate Times

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 220 | Sky Blue Umbrella | `read_u8(0x00311D73) & 0x10` | `read_u8(0x002FEEE3) & 0x10` | BahamutVoid; DX notes (JP) |
| 221 | R.P.D. Mascot | `read_u8(0x00311D73) & 0x20` | `read_u8(0x002FEEE3) & 0x20` | BahamutVoid; DX notes (JP) |
| 222 | Collapsing Baton | `read_u8(0x00311D73) & 0x40` | `read_u8(0x002FEEE3) & 0x40` | BahamutVoid; DX notes (JP) |
| 223 | Marvin's Card | `read_u8(0x00311D73) & 0x80` | `read_u8(0x002FEEE3) & 0x80` | BahamutVoid; DX notes (JP) |
| 224 | Indigestion Pills | `read_u8(0x00311D74) & 0x01` | `read_u8(0x002FEEE4) & 0x01` | BahamutVoid; DX notes (JP) |
| 225 | New Recruit List | `read_u8(0x00311D74) & 0x02` | `read_u8(0x002FEEE4) & 0x02` | BahamutVoid; DX notes (JP) |
| 226 | "Raccoon Weekly" | `read_u8(0x00311D74) & 0x04` | `read_u8(0x002FEEE4) & 0x04` | BahamutVoid; DX notes (JP) |
| 227 | Kevin's Bottle | `read_u8(0x00311D74) & 0x08` | `read_u8(0x002FEEE4) & 0x08` | BahamutVoid; DX notes (JP) |
| 228 | "Sit, Stay, Beg" | `read_u8(0x00311D74) & 0x10` | `read_u8(0x002FEEE4) & 0x10` | BahamutVoid; DX notes (JP) |
| 229 | Search List | `read_u8(0x00311D74) & 0x20` | `read_u8(0x002FEEE4) & 0x20` | BahamutVoid; DX notes (JP) |
| 230 | Paperwork | `read_u8(0x00311D74) & 0x40` | `read_u8(0x002FEEE4) & 0x40` | BahamutVoid; DX notes (JP) |
| 231 | Complaint List | `read_u8(0x00311D74) & 0x80` | `read_u8(0x002FEEE4) & 0x80` | BahamutVoid; DX notes (JP) |
| 232 | "Pleasant Garden" | `read_u8(0x00311D75) & 0x01` | `read_u8(0x002FEEE5) & 0x01` | BahamutVoid; DX notes (JP) |
| 233 | Donuts | `read_u8(0x00311D75) & 0x02` | `read_u8(0x002FEEE5) & 0x02` | BahamutVoid; DX notes (JP) |
| 234 | Irons' Liquor | `read_u8(0x00311D75) & 0x04` | `read_u8(0x002FEEE5) & 0x04` | BahamutVoid; DX notes (JP) |
| 235 | Autobiography | `read_u8(0x00311D75) & 0x08` | `read_u8(0x002FEEE5) & 0x08` | BahamutVoid; DX notes (JP) |
| 236 | R.P.D. Badge | `read_u8(0x00311D75) & 0x10` | `read_u8(0x002FEEE5) & 0x10` | BahamutVoid; DX notes (JP) |
| 237 | Memento Photo | `read_u8(0x00311D75) & 0x20` | `read_u8(0x002FEEE5) & 0x20` | BahamutVoid; DX notes (JP) |
| 238 | Credit Card | `read_u8(0x00311D75) & 0x40` | `read_u8(0x002FEEE5) & 0x40` | BahamutVoid; DX notes (JP) |
| 239 | Expense Report | `read_u8(0x00311D75) & 0x80` | `read_u8(0x002FEEE5) & 0x80` | BahamutVoid; DX notes (JP) |

#### End of the Road

| ID | Item | Japanese collection read | U.S. collection read | Credit |
| --- | --- | --- | --- | --- |
| 240 | Violet Umbrella | `read_u8(0x00311D76) & 0x01` | `read_u8(0x002FEEE6) & 0x01` | BahamutVoid; DX notes (JP) |
| 241 | U.B.C.S. Vest | `read_u8(0x00311D76) & 0x02` | `read_u8(0x002FEEE6) & 0x02` | BahamutVoid; DX notes (JP) |
| 242 | U.S.S. Armband | `read_u8(0x00311D76) & 0x04` | `read_u8(0x002FEEE6) & 0x04` | BahamutVoid; DX notes (JP) |
| 243 | Danger List | `read_u8(0x00311D76) & 0x08` | `read_u8(0x002FEEE6) & 0x08` | BahamutVoid; DX notes (JP) |
| 244 | "Landmine Tactics" | `read_u8(0x00311D76) & 0x10` | `read_u8(0x002FEEE6) & 0x10` | BahamutVoid; DX notes (JP) |
| 245 | "Traps" | `read_u8(0x00311D76) & 0x20` | `read_u8(0x002FEEE6) & 0x20` | BahamutVoid; DX notes (JP) |
| 246 | Bloody Doll | `read_u8(0x00311D76) & 0x40` | `read_u8(0x002FEEE6) & 0x40` | BahamutVoid; DX notes (JP) |
| 247 | Toy Shovel | `read_u8(0x00311D76) & 0x80` | `read_u8(0x002FEEE6) & 0x80` | BahamutVoid; DX notes (JP) |
| 248 | Movie Ticket Stub | `read_u8(0x00311D77) & 0x01` | `read_u8(0x002FEEE7) & 0x01` | BahamutVoid; DX notes (JP) |
| 249 | Sealed Eye Mask | `read_u8(0x00311D77) & 0x02` | `read_u8(0x002FEEE7) & 0x02` | BahamutVoid; DX notes (JP) |
| 250 | Dried Food | `read_u8(0x00311D77) & 0x04` | `read_u8(0x002FEEE7) & 0x04` | BahamutVoid; DX notes (JP) |
| 251 | Detective Manual | `read_u8(0x00311D77) & 0x08` | `read_u8(0x002FEEE7) & 0x08` | BahamutVoid; DX notes (JP) |
| 252 | Attendance Sheet | `read_u8(0x00311D77) & 0x10` | `read_u8(0x002FEEE7) & 0x10` | BahamutVoid; DX notes (JP) |
| 253 | Hypno Glasses | `read_u8(0x00311D77) & 0x20` | `read_u8(0x002FEEE7) & 0x20` | BahamutVoid; DX notes (JP) |
| 254 | Laughing Gas Spray | `read_u8(0x00311D77) & 0x40` | `read_u8(0x002FEEE7) & 0x40` | BahamutVoid; DX notes (JP) |
| 255 | Torn ID Card | `read_u8(0x00311D77) & 0x80` | `read_u8(0x002FEEE7) & 0x80` | BahamutVoid; DX notes (JP) |
| 256 | Hurried Note | `read_u8(0x00311D78) & 0x01` | `read_u8(0x002FEEE8) & 0x01` | BahamutVoid; DX notes (JP) |
| 257 | Universal Remote | `read_u8(0x00311D78) & 0x02` | `read_u8(0x002FEEE8) & 0x02` | BahamutVoid; DX notes (JP) |
| 258 | Capsule Ring | `read_u8(0x00311D78) & 0x04` | `read_u8(0x002FEEE8) & 0x04` | BahamutVoid; DX notes (JP) |
| 259 | Temp Regulator | `read_u8(0x00311D78) & 0x08` | `read_u8(0x002FEEE8) & 0x08` | BahamutVoid; DX notes (JP) |

Published tracker source: [Japanese File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1Addr.h), [Japanese File 2](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F2Addr.h), [U.S. File 1](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/F1USAddr.h), [reader](https://github.com/solitonmedic/Outbreak-Tracker-DX/blob/79526050fbae2ecc98ede3c88a9805dc3187468b/sources/main.c). DX additions also use disc-code and saved-run research. [Credits](Memory-Addresses#credits).
