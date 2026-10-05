# MAP_COMPRESSED Container Format

**Status: 🟡 Partially cracked** — the flat tile table is ✅ cracked and
validated at scale; the geo-index prefix is now CRACKED at the
structural level — a real, on-disk **k-d tree** (not the R-tree
hypothesized earlier from a different firmware trail — see the
reconciliation note below), via `DBAL.OUT` disassembly + decompilation,
validated with hard numeric matches against real file bytes. One real
field (the split coordinate's own numeric scale) remains open.

The container used by `eeuz.mp0`, `.mg1`–`.mg4` (`files.cfg`
compressionType `2`). See [Tile Geometry and Topology](Tile-Geometry-and-Topology)
for what's actually *inside* a tile.

## Header

80 bytes, a different template from the plain `SIEMENS` header used
elsewhere: `(*$SIEMENS&^)` + `Copyright 1998` + version strings, no
padding after — directory data starts immediately at byte 80.

## Directory region (byte 80 → first tile)

Two sub-parts:

### 1. Geo-index prefix — 🟡 structure CRACKED (a real k-d tree), `edge`'s scale is a proven hard wall

Byte 80 → `table_start` (~87.7KB for `mg4`'s 6,110 tiles, ~14.4
bytes/tile).

**An earlier session found real evidence of an R-tree** — mangled C++
symbols directly in the firmware's own `FHDD6.FLI` symbol table (see
[Firmware Reversing](Firmware-Reversing)): `MDCacheTIRTree`,
`findNode(MapRect)`, `enlargeMBR`, `splitNodeElements`,
`intersectsRecursive` — but could never reach the actual node/MBR byte
layout (every nearby function turned out to be a thin wrapper whose
real work happens past `FHDD6.FLI`'s own 9MB+ disassembly wall).

**A later session cracked the ACTUAL on-disk structure of this exact
region, via a completely different route — `DBAL.OUT` disassembly**
(the same small, unlinked, no-disassembly-wall object file that
cracked [`eeu.iof`](eeu-iof-Parallel-Road-Array)/[`eeu.rd`](eeu-rd-Road-Routing-Graph)),
**and it's a k-d tree, not an R-tree.** `db_kd_search`, `kd_pdecend`/
`kd_rdecend`, `db_page_kd_subtree`, and `db_upack_kd_top_node`/
`db_upack_kd_sub_node` all decompile fully — unlike `eeu.rd`/`eeu.iof`'s
own field extraction, these functions have NO external/black-box calls,
so their real logic was traced instruction-by-instruction, not guessed.
**These are very likely 2 genuinely different subsystems** — `MDCache`
("Map Data Cache") plausibly names a higher-level, in-memory/UI-side
spatial cache for live rendering, while `db_kd_search` is `DBAL`'s own
low-level mechanism for resolving a query rectangle against the
PARCELS actually stored in this specific file. Not reconciled further
than that; both findings stand as real, from independent evidence.

**The structure, each piece validated separately:**

```
byte 80 + [14-byte unidentified prefix] →
28-byte mapHeader:
    min_long, min_lat, max_long, max_lat   int32 LE each (16 bytes)
    layer                                   uint16 LE
    pcl_cnt                                 uint32 LE
    kd_cnt                                  uint32 LE
    kd_depth                                uint16 LE
→ kd_cnt × 13-byte interleaved node records:
    edge        int32 LE   -- the real split coordinate (see below)
    lo_index    int32 LE   -- dual-purpose, see below
    hi_index    int32 LE   -- dual-purpose, see below
    kd_info     1 byte     -- 7 packed flag bits, see below
```

- **`mapHeader`'s own position** was found empirically (no known fixed-
  offset formula yet) by scanning for the first `pcl_cnt`-shaped value
  that EXACTLY matches `read_directory(path)["num_tiles"]` — on `mg4`:
  found at relative offset 14, `pcl_cnt` = **6,110**, an exact match to
  the file's own independently-known real tile count. `kd_cnt` = 6,744,
  `kd_depth` = 22.
- **The total region size is independently validated a 2nd way**:
  `28 (mapHeader) + kd_cnt × 13` predicts the node array's end to
  within **4 bytes out of 87,718** (99.995%) against `table_start`
  (already established independently, from the flat tile table below)
  — 2 unrelated numeric signals landing almost exactly, not a
  coincidence.
- **`kd_info`'s 7 real bits**, traced directly from `kd_pdecend`'s own
  branch logic: `cut`(0), `lo_is_subtree`(1), `lo_empty`(2), `lo_leaf`(3),
  [unused(4)], `hi_is_subtree`(5), `hi_empty`(6), `hi_leaf`(7) — matches
  [`eeu.mod`](eeu-mod-Database-Schema)'s own declared bit offsets for
  the 4 it separately names (2, 3, 6, 7) exactly; bits 1 and 5 aren't
  named in `eeu.mod`'s schema but are real, confirmed by the code.
- **`lo_index`/`hi_index` are dual-purpose**, confirmed by tracing both
  branches: when neither the corresponding `_leaf` nor `_subtree` flag
  is set, the FULL 32-bit value is a plain recursive index into the
  SAME node array (empirically: `hi_index` lands in `[0, kd_cnt)` 100%
  of the time). When the `_is_subtree` flag is set instead, only the
  LOW BYTE is used — as a cache-slot id passed into
  `db_page_kd_subtree`, whose own decompiled code is a real LRU
  subtree cache (`oslib_MutexGet(&s_KdCache_Lock)`, `find_oldest_
  subtree`, a fixed-size slot table) — i.e. most of the tree lives on
  disk as separate, lazily-loaded SUBTREES, not one flat array; this
  file's own node array (`kd_cnt`=6,744 entries) is just the TOP level.
- **`edge` is confirmed to be the real split coordinate** by tracing
  exactly where it's used: during descent, `kd_pdecend` copies the
  CURRENT query rectangle into both a "lo" and "hi" candidate
  rectangle, then — depending on `cut` (which axis) — overwrites ONE
  shared boundary field of each with `edge` (the hi rectangle's lower
  bound becomes `edge+1`; the lo rectangle's upper bound becomes
  `edge`) — textbook k-d tree splitting. **Its own numeric SCALE is
  NOT yet resolved**: real `edge` values do NOT fall inside
  `mapHeader`'s own `[min_long,max_long]`/`[min_lat,max_lat]` range
  (tested at 0%, even restricted to pure-internal, non-leaf/non-
  subtree nodes) — so splits are not stored as plain `/100000`-degree
  integers the way every other coordinate on this disc is. Most of
  `edge`'s own 4 bytes are 0 in practice (2 of them always-zero across
  the full `mg4` node array), with the real content concentrated in 1-2
  bytes — consistent with a small, QUANTIZED/normalized grid coordinate
  rather than a raw geographic one, but the exact scale/origin wasn't
  pinned down this session.

**The real query architecture, traced to its entry point** —
`map_search__FPC6DBRectPFPC6DBRectUl_iRi` calls
`db_kd_search(direction, map_type, mapdirID, query_rect, 0, 0,
pcl_sect_cover, pcl_found, ...)`:
- `pcl_sect_cover__FPC6DBRectPCcT1` is the intersection-test callback
  `kd_pdecend`/`kd_rdecend` call at each node — decompiled in full, and
  it's a pure, textbook axis-aligned rectangle overlap test on raw
  `int32`s (`DBRect = {min_axis0, min_axis1, max_axis0, max_axis1}`,
  compared via plain signed-int arithmetic). **No embedded scale
  conversion of any kind** — confirms the query rect and `edge` are
  required to already share the same raw unit; whatever that unit is,
  it's shared across the whole structure, not converted per-call.
- `pcl_found__FPC6DBRectiPcP6DBRectiPCc` (the leaf-match callback) does
  NOT return a raw leaf index directly — it calls
  `db_vid_set_mappcl_id__FRUlUsUl(..., mapdirID, leaf_index)` to turn it
  into a real VID first. A raw `lo_index`/`hi_index` value, even once
  correctly decoded, is one more conversion away from a usable tile id.
- `db_pclcov_V005` calls `map_search`, but has NO caller anywhere
  inside `DBAL.OUT` — the real lon/lat → `DBRect` conversion (the thing
  that would pin down `edge`'s unit directly, by comparison) lives in
  `FHDD6.FLI`, behind that file's already-documented 9MB+ disassembly
  wall. A related function, `setup_db_search_rect__FP14SegCoverStruct`,
  builds a padded query rect with a FIXED half-width of `0xabe`=2750
  (one axis) / `0x73a`=1850 (the other) around a `SegCoverStruct`'s own
  center — whose ratio (≈1.486) is physically consistent with a
  cos(latitude)-corrected real-world buffer at a plausible ~47.7°
  latitude for this dataset, suggestive but not sufficient on its own
  to pin the scale (the `SegCoverStruct` input rect these half-widths
  get added to has no traceable origin within `DBAL.OUT` either).

**`edge`'s scale is now a confirmed, proven hard wall — the same class
already documented for [`eeu.rd`](eeu-rd-Road-Routing-Graph)/
[`eeu.iof`](eeu-iof-Parallel-Road-Array), not an open tracing gap.**
`db_upack_kd_sub_node`/`db_upack_kd_top_node`/`db_upack_kd_sub_info`/
`db_upack_kd_top_info` — the functions that actually turn on-disk bytes
into the `edge`/`lo_index`/`hi_index`/`kd_info` values used above — all
decompile to the exact same opaque pattern as `eeu.rd`/`eeu.iof`'s own
field extraction (and `db_upack_map_dir`, `mapHeader`'s own unpacker):
a call through `mapView_o`/`getDataItem__C7DBFViewPCc` into a vtable at
fixed byte offsets (`+0x134`, `+0x154`, `+0x15c`, `+0x174`) on an opaque
"field accessor" object — i.e. a generic, schema-driven reader whose
real per-field bit width/position is data DBAL.OUT does not contain.
This was re-confirmed empirically this session: assuming the 3×int32 +
1-byte interleaved 13-byte layout above (which independently matches
the region's total byte budget to within 4 bytes, strong evidence the
13-byte STRIDE itself is right) and walking the tree from node 0,
`hi_index`'s field decodes correctly (100% of plain references land in
`[0, kd_cnt)`, 96%+ of leaf references land in `[0, pcl_cnt)` — matches
`hi_leaf` AND `lo_leaf` equally well when only one side of a node is
"plain" at a time), but the SECOND field needed whenever BOTH sides of
a node are simultaneously plain (6.3% of nodes, 427/6,744) does not
resolve under any tested byte layout: every interleaved field order,
every fully-separated struct-of-arrays split, every byte-level shift,
and both endiannesses were tried and scored by whether the resulting
parent→child references reconstruct ONE connected tree from node 0 —
none do (best case: 5,607 disconnected fragments, largest only 102
nodes, out of 6,744 total). Node 0 itself only reaches 1 other node
under the best-supported layout, meaning either it isn't really the
traversal root (a "top" vs "sub" tree distinction — see `lo_index`/
`hi_index` dual-purpose note above — may mean the real bulk of the
tree isn't reachable from this file's own top-level array at all
without correctly paging in subtrees, which requires the same unknown
schema to locate), or the second field is bit-packed/non-byte-aligned
in a way brute-force byte-layout search can't discover blind. Further
progress needs either the external schema descriptor itself (wherever
it's stored — not investigated) or a working subtree-paging
implementation, not more guessing at DBAL.OUT's own code, which has
been read in full on this question.

**This is what you'd need to look up "which tile covers lat/lon X,Y"
from the file's own index, or to register a brand-new tile where none
exists yet, without decompressing anything.** In the meantime,
`build_geo_index()`/`build_bbox_index()` (below) provide practical,
validated workarounds built from already-decodable tile content.

**Reader code for the above**: `research/map_compressed_reader.py`'s
`read_kd_geo_index()` — parses and returns the full mapHeader + node
array, validated against the real ISO.

#### A separate, earlier finding in the same region — `scan_native_geo_hints()`, still real and still useful

Before the k-d tree structure above was understood, a still-earlier
session found that a large fraction of this region's small-integer
pairs are literally `(tile_id, tile_id + 1)` — i.e. some records
reference tiles by the SAME numbering the flat directory table uses (a
rival "recursive child pointer" hypothesis was tested at scale on 2,275
real records and REFUTED: 0.6% hit rate, noise). This is NOT
superseded by the k-d tree finding above — it's a different, real
signal in the same byte range, not yet reconciled with the node
records (possibly part of the leaf-level payload the `lo_leaf`/
`hi_leaf`-flagged entries point at, not yet traced that far).

`scan_native_geo_hints()` (`research/map_compressed_reader.py`) scans
for `[coord][n][n+1]` triples on this finding, with NO tile
decompression at all. **Validated directly against `build_bbox_index()`'s**
(below) **own already-validated bounds, on 2 independent files**:
`mg4` 2,796 candidates, 1,151/2,729 checkable exact-matched a real
`lon_max`/`lat_max` (42.2%); `mg3` 8,000 candidates, 3,316/7,881
checkable matched (42.1%) — both files landing within 0.1 points of
each other confirms this is real and reproducible. **~20-100x faster
than full decompression** (0.29s vs 6.6s on `mg3`'s 16,503 tiles).
**Honestly scoped**: recovers ONE bound (`lon_max` OR `lat_max`, not
distinguishable from the value alone — confirmed this mechanism
encodes only MAX-corner coordinates, never min-corner ones: 0/3,034
candidates matched a real min, vs. 652+499 matching a max, consistent
with `enlargeMBR`'s own real semantics, a running maximum) for
~42-46% of tiles, not a full bbox and not every tile.

**4 more structural hypotheses tested against the real region bytes,
all REFUTED**: a width/height delta hidden in another record field
(0/500 tiles); a tile storing BOTH axes as 2 separate records (0/705
tiles with a confirmed hit had a 2nd one); consecutive `tile_id`s
sharing an STR-bulk-load "strip" axis (median 1.4° spread across
5-consecutive-`tile_id` windows, nowhere near strip-tight — re-
confirms `tile_id` file order isn't a clean spatial order). **Still
open, no hypothesis queued**: why a tile's record picks `lon_max` vs.
`lat_max` (no discriminating rule found), and what the ~40% of non-
matching candidates actually are (plausibly scan false positives, not
confirmed).

**Wired into the map viewer's live tile-selection path, then
REVERTED the same session — a real, measured performance regression,
walked back honestly**: testing a hint's single, axis-ambiguous
coordinate against a query bbox's lon-OR-lat range independently
looked fine on a small hand-picked test box but inflated real pooled-
tile counts **4.5-10x** at realistic viewport scale (confirmed
structural from ~170m to ~21km box spans, not a large-viewport-only
issue) — every extra tile costs a real decode, exactly the reported
slowdown. See [Map Viewer Tool](Map-Viewer-Tool)'s own "v32 → v37"
changelog entry for the full add-then-revert story.
`scan_native_geo_hints()` itself is unaffected and still built (cheap,
~4.35s), just no longer consumed by the viewer's tile selection. The
natural next step, if revisited, is a fast first-pass hint layer with
a properly 2D-correlated containment test (not 2 independent 1D
tests), falling back to full decompression only where that doesn't
resolve.

### 2. Flat offset/length table — ✅ cracked, validated at scale

`table_start` → first tile: a fixed **8-byte record per tile**, in
physical tile order:

```
uint32 LE offset            -- absolute file offset of the tile
uint16 LE decompressed_len
uint16 LE compressed_len    -- == byte gap to the next tile
```

Validated by exact match against real decompressed data: 6,110/6,110
tiles on `mg4`, 16,503/16,503 on `mg3`, 34,209/34,209 on `mg2`, 80/80
sampled on `mp0`. Caveat: lengths are uint16, capping any single tile at
65,535 bytes (comfortably true on every file checked so far).

**This is enough to resize/relocate/edit a tile that already exists and
is already known by ID** — rewrite its entry, shift every later tile's
offset by the size delta.

### `eeuz.fea` does not use this table format

Its first real tile was found fine, but the literal offset value doesn't
appear anywhere in its ~11.8MB pre-tile region — a genuinely different
directory encoding. See [`eeuz.fea`](eeuz-fea-Place-Name-Gazetteer).

## Tile data

After the directory: hundreds of thousands of **independent, standard
RFC1950 zlib streams**, packed back-to-back with **zero padding** between
them (verified: each tile's consumed byte length exactly equals the
offset gap to the next one).

## Practical geo-index workaround

Since every tile carries its own absolute anchor coordinate (see
[Tile Geometry and Topology](Tile-Geometry-and-Topology)),
`build_geo_index(path)` sidesteps the uncracked geo-index prefix entirely:
decompress every tile, extract its anchor, return
`{tile_id: (lon, lat, method)}`; `find_tile_for_coord()` does a
nearest-anchor lookup over that.

**Why this workaround wasn't replaced by the k-d tree above, a still
later session's deliberate call**: the k-d tree's structure is real and
validated, but 2 real gaps remain — `edge`'s own numeric scale doesn't
match plain degrees (tested, 0% match), and `kd_pdecend`/`kd_rdecend`
turn out to be a full rectangle-intersection RANGE query with a
caller-supplied callback, not a simple point descent, so a correct
single-point lookup isn't even fully specified yet from what's been
traced. Swapping it in now would risk silently WRONG tile resolution —
worse than slow-but-correct. Shipped instead: `build_geo_index_cached()`/
`build_bbox_index_cached()` (same module) — thin, persistent on-disk
cache wrappers around the real builders (unchanged, still pure/directly
testable), keyed by the ISO's own identity + the exact byte span being
indexed. `rns510_map_viewer.py`'s `MapData` now has a real persistent
`geo_index_cache_dir` (not its existing `self.workdir`, a fresh tempdir
every run) and both call sites use the cached wrappers — re-opening the
SAME disc a second time no longer re-pays the decode-every-tile cost at
all. **Verified**: cached and freshly-built results are bit-for-bit
identical for both indexes; a full `load()` dropped from 37.76s to
6.89s on a second run against the real reference ISO, and a single
layer's `geo_index` alone dropped from 1.30s to 0.010s (130x) once
cached.

Coverage on **full-file runs** (not samples): 6,106/6,110 (99.93%) on
`mg4` (~0.6s), 16,495/16,503 (99.95%) on `mg3`, 34,200/34,209 (99.97%) on
`mg2`, 63,970/63,996 (99.96%) on `mg1`, and **194,650/194,705 (99.97%) on
the full 2.14GB `mp0`** (~55s).

**Known caveat**: nearest-anchor is not true bounding-box containment (no
tile extent was recovered), so a coordinate near a tile boundary might
not resolve to the tile that actually renders it at a given zoom level.

**A real, validated, statistical alternative to nearest-anchor**: no
stored tile width/height FIELD exists (the `0x02-0x17` per-tile header
once suspected as "the likely home for this" is now fully accounted
for by `decode_tile_header()` — see
[Tile Geometry and Topology](Tile-Geometry-and-Topology) — none of its
12 words are a width/height; that lead is closed). But real road
geometry is clipped exactly at tile boundaries, so a tile's own
decoded CONTENT bbox (`decode_features()`'s point-cloud envelope,
nothing new to crack) frequently extends to the tile's true edge on
any side with a populated neighbor. **Measured at full-layer scale**,
both `mg3` (16,203/16,503 tiles) and `mg2` (33,677/34,209 tiles), both
lon and lat directions: median gap between geographically-adjacent
tiles' own content bboxes is **8-24 meters** in every case — roughly
half of all measured neighbor pairs touch within ~85m, 61-66% within
170m, 72-78% within 425m. `build_bbox_index()` +
`find_tile_for_coord_bbox(bbox_index, geo_index, lon, lat,
pad_deg=0.002)` prefers a tile whose own (padded) content bbox
actually contains the query point, falling back to plain nearest-
anchor when no bbox matches — a strict improvement, never worse.
Validated: a point drawn from inside a known tile's own content
correctly resolves back to that tile; a point in open ocean correctly
falls back to nearest-anchor rather than a false containment match;
200 random real interior points across `mg3` resolved to their own
originating tile 196/200 times (98%) via the `"bbox"` method, the 4
misses being genuine small-tile-inside-larger-tile overlap ambiguity,
not a bug. Wired into the map viewer's own `tile_ids_in_bbox()` — see
[Map Viewer Tool](Map-Viewer-Tool)'s "v32 → v33" changelog entry.
**Honestly scoped**: a statistically validated proxy built from
already-decodable data, not a decoded format field — a sparse/rural
tile whose content doesn't reach a particular edge will under-report
its true extent on that side (why the nearest-anchor fallback exists,
rather than ever trusting a bbox *miss* as proof).

**Also noted**: `decompress_tile()`'s `consumed` byte count is unreliable
for ~13% of tiles with default settings (a zlib buffering quirk, not data
corruption — `declen`/content match is unaffected) — don't rely on
`consumed` for anything correctness-sensitive; use the flat table's own
`complen` field instead.

## Reader code

`research/map_compressed_reader.py` — `find_tiles()`, `find_first_tile()`,
`read_directory()`, `decompress_tile()`, `pack_table_entry()`,
`build_geo_index()`, `find_tile_for_coord()`, `build_bbox_index()`,
`find_tile_for_coord_bbox()`, `scan_native_geo_hints()`,
`read_kd_geo_index()` (the real k-d tree parser above),
`build_geo_index_cached()`/`build_bbox_index_cached()` (persistent
disk-cache wrappers around the two decode-every-tile builders).
