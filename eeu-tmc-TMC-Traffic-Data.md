# `eeu.tmc` — TMC Traffic-Data File

**Status: ✅ Cracked** · 25.8 MB · NOT_COMPRESSED

`eeu.tmc` links TMC / ALERT-C traffic locations to the road network. For
each location in each of 44 location tables it stores, per direction,
the chains of [`eeuz.mp0`](MAP_COMPRESSED-Tiles-mp0-mg1-mg4) road
segments that the location covers. This is how a traffic message such as
"D01 location 12345, positive direction" is placed on a road.

Reader: `research/tmc_reader.py` (`TmcFile`). The viewer shows the
locations that start on a clicked road
([Map Viewer Tool](Map-Viewer-Tool#tmc-locations-in-click-identify)).

The handler is `db_tmc.cpp` (plus `db_tmc_deprecated.cpp`) in `dbal/`. The
firmware names the accessors `db_tmc_all_headers_V003`,
`db_tmc_all_headers_deprecated_V005` and `db_tmc_seg_V003`, so V003 /
V005 are on-disc format versions (see [`dbal/`](Disc-Root-Build-Script)).

## Layout

All numbers are **little-endian**. Field names are from the `"tmc file"`
block of [`eeu.mod`](eeu-mod-Database-Schema), including its bit-field
descriptors.

```
0      94-byte Siemens header
94     tmc_file_header (6 bytes)
100    44 x location_table_header (20 bytes)
980    per table: location_offset_table_p, then location_offset_table_n
8,584,500 .. EOF   location chain records
```

### tmc_file_header

| Field | Value | Status |
|---|---|---|
| `no_of_location_tables` u16 | 44 | matches the directory |
| `max_segment_chain_len` u16 | 1716 | the longest real `no_of_segments` is 1217, so its exact meaning is unconfirmed |
| `max_location_size` u16 | 240 | equals the largest real location record (240 bytes) |

### location_table_header (20 bytes)

```
char[4]  name                 3 characters + NUL
u32      start_location       number of the table's first location
u32      no_of_locations
u32      offset_of_location_offset_table_p
u32      offset_of_location_offset_table_n
```

`name` is the standard **ALERT-C table id**: the country code as one hex
digit followed by the 2-digit location table number. The table's
locations land in exactly that country:

| Table | Located segments fall in | Real ALERT-C country code |
|---|---|---|
| D01 | Germany (6.3–14.7 E, 47.6–54.8 N) | D = Germany |
| A01 | Austria (9.6–16.8 E, 46.5–48.7 N) | A = Austria |
| 909 | Denmark (8.3–12.7 E, 54.7–58.6 N) | 9 = Denmark |
| 305 | Poland (14.5–23.6 E, 49.4–54.6 N) | 3 = Poland |
| C43 | Lithuania (21.1–26.2 E, 53.9–56.3 N) | C = Lithuania |
| 633 | Ukraine (22.3–39.4 E, 44.5–51.9 N) | 6 = Ukraine |
| 723 | Russia, Moscow region | 7 = Russia |
| 801 | Bulgaria (Sofia) | 8 = Bulgaria |

(An earlier version of this page said the codes did not follow the ALERT-C
convention; they do.) A location's number is `start_location + index`.

### Location offset tables

Each table has two arrays of `no_of_locations + 1` u32 **absolute file
offsets**, one per ALERT-C direction (`p` positive, `n` negative).
Location *i* occupies `[t[i], t[i+1])`, and an empty range means no chains
in that direction. Both arrays are monotonic on all 44 tables, each `n`
array directly follows its `p` array, the first chain record starts
exactly where the last array ends (8,584,500), and the last offset is EOF.

### Location record (`segment_chains_for_one_location`)

```
u8   bits 0-3  total_no_of_chains
     bits 4-7  no_of_internal_chains
total_no_of_chains x segment_chain (7 bytes):
     u32  bits 0-30  vseg_id
          bit 31     side
     u16  no_of_segments
     u8   bits 0-2   start_exception_arm_no
          bit 3      start_exception_valid
          bits 4-6   end_exception_arm_no
          bit 7      end_exception_valid
then exploration_point bytes to the record end:
     u8   bits 0-2   arm0
          bits 3-5   arm1
```

**`vseg_id` = `eeuz.mp0` tile index << 12 | segment index.** The tile
index is the physical directory index of `eeuz.mp0`, and the segment
index is the parcel's own segment number (the same 12-bit `seg_idx` used
throughout the [parcel](Parcel-Core-Sections) sections). Checks:

- Over all 1,714,362 chains, the largest tile index is 194,629 (`eeuz.mp0`
  has 194,705 tiles) and the largest segment index is 802.
- In a random sample of 3,000 chains, every start segment exists in its
  tile.
- Consecutive locations of a table start a median 0.45–2.5 km apart, while
  locations 30 entries apart are 58–426 km apart. A location run follows
  a road.
- Each table's segments fall inside one country (table above).

`no_of_segments` counts segments **along the road from the start
segment**, not a range of consecutive segment numbers.

### Walking a chain

Using the [parcel](Parcel-Core-Sections) node table (each node lists its
segments as slots, each with a left/right end):

1. Start on the `vseg_id` segment. Leave it by its **right** end when
   `side` is 0, by its **left** end when `side` is 1.
2. At a node with two slots, continue on the other one.
3. At a node with **three or more** slots, take the next **decision**:
   the node slot (0-based) to leave by. The exploration-point bytes are a
   stream of decisions, **two per byte** (`arm0` first, then `arm1`). An
   odd count leaves a trailing `arm1` of 0 (always 0 in a check of 182
   such records).
4. A segment that crosses a tile border is stored in **both** tiles. Its
   border end in one tile (an `exc` position) is the exact coordinate of
   a real node in the neighbouring tile. There, the arriving slot is the
   copy whose other end is the coordinate of the node the walk came
   from. The crossing segment is counted once.
5. Stop after `no_of_segments` segments. In a location with several
   chains, the decisions continue from one chain to the next.

Checks on random samples:

| Sample | Walks completely, every decision used | Fails |
|---|---|---|
| 1,500 single-chain locations | 1,495 (614 tile crossings) | 3 border ends without a match, 2 impossible slots |
| 800 two-chain locations | 796 | 4 |
| 2,882 chains, any kind (`research/tmc_reader.py`) | 2,877 (99.8%) | 5 |

A walk that stays in one tile never fails. The first experiments without
rule 4 stopped at every tile border. Treating each decision as relative
to the entry slot, or as one decision per byte, leaves hundreds of walks
stranded.

Example, table 117 location 7001, positive direction: `01 f5414415 0500
8a 09` is 1 chain, `vseg_id` 356,794,869 (tile 87108, segment 501),
side 0, 5 segments, start arm 2 and end arm 0 (both valid), then one
exploration-point byte, i.e. decisions 1 and 1.

The earlier byte-by-byte statistics (byte 2's "16 × 3" split, byte 4's
"6 high-nibble values", byte 7's "excess-8" shape) are all explained by
this layout. Bytes 1–4 are one u32 (`vseg_id` + `side`), and byte 7 is
the `exception` byte, whose valid flags are bits 3 and 7.

## What is still open

- `no_of_internal_chains` (almost always `total_no_of_chains − 1`).
- The exception arms. A valid start arm is always a real slot at the
  chain's start junction (588 of 588), and never the chain's own
  segment. Which road it names doesn't follow the neighbouring locations
  (location numbers ±1): "neither" is the largest group at both ends.
- `max_segment_chain_len` (1716).
- The 0.2% of walks that fail (unmatched border ends, impossible slots).
