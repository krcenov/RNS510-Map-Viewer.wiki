# `eeu.il` — Name / Intersection Index

**Status: ✅ Cracked** · 39 MB · NOT_COMPRESSED

A lightweight index that lets you look up an `eeu.rd` record by name
without scanning the whole 590MB road file.

## Layout

- Same 94-byte header as every NOT_COMPRESSED file.
- **Variable-length entries**: `[11-byte prefix][ASCII name][0x00]`.
- `bytes[0:4]` of the prefix (little-endian uint32) is a **verified exact
  record index into `eeu.rd`** — it points at that same entry's name.
  Confirmed by decoding 20 real entries and cross-checking against
  `eeu.rd` (this corrected an earlier off-by-one guess from an older
  session).
- **Bytes 4–7: `vnodeID` = `eeuz.mp0` tile index << 12 | node id** —
  the junction where this road meets another one. `eeu.mod` names the
  entry fields `roadID` (u32), `vnodeID` (u32), `prefix` (3 bytes, always 0
  on the reference disc), then the name. Checks:
  - The largest tile index is 194,620 (`eeuz.mp0` has 194,705 tiles).
  - All 400 sampled `vnodeID`s name a node that exists in its tile. The
    node lies a median 0.22 km from the road's own `eeu.rd` coordinate
    (90% within 1.3 km). Splitting at bit 11 instead puts it a median
    990 km away.
  - 98.8% of the referenced nodes are real junctions with 3 or more arms,
    against 57% of all nodes.
  - Example (tile 88146, central Sofia): node 216 carries BULEVARD HRISTO
    BOTEV and BULEVARD ALEKSANDAR STAMBOLIYSKI, node 208 ULITSA DAMYAN
    GRUEV and ULITSA POZITANO. These are real crossings.

  So `eeu.il` (`intersectionListFile`) is literally a list of
  intersections: 1,448,723 entries over 624,096 distinct junctions. It
  covers named crossings, not every junction (tile 88146 has 19 entries
  for 239 nodes). Earlier sessions traced the firmware's `vnodeID` path
  (`db_vid_get_map_id_V000`/`db_vid_get_pcl_id_V000` → `db_find_node` →
  `VNode` → `readNodeMP0`), which this encoding fits. The node id is the
  parcel's own node number, and `positions[node]` is its coordinate.
- When the GUI tool appends a new `.il` entry, it copies bytes 4–10 from a
  nearby similar entry, i.e. it reuses that entry's junction.

## Practical notes

- `eeu.il` can contain **multiple entries pointing at the same `eeu.rd`
  record index** (observed on the real disc) — don't assume a 1:1
  mapping when building a UI row id from a search result; use the row's
  own position, not the record index.
- This is a separate, much smaller catalog than `eeuz.rl`/`.prl` (see
  [Name Search Catalog](Name-Search-Catalog-rt-rl-prl)) — `.il` looks like
  a simple lookup index, while `.rl`/`.prl` is ~5.3x bigger than `eeu.rd`
  itself and carries sort-key-rewritten variants of each name. Which one
  (if either) the real unit's on-screen address-entry search actually
  uses is unconfirmed on hardware.

## Reader code

`research/il_reader.py` (`IntersectionList`: entries as arrays, `entries_at(tile, node)`); `rns510_core.py` (the GUI editing tool's search feature). The viewer names the roads met at a clicked road's ends ([Map Viewer Tool](Map-Viewer-Tool#junction-names-in-click-identify)).
