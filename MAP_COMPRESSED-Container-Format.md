# MAP_COMPRESSED Container Format

**Status: 🟡 Partially cracked** — the flat tile table is ✅ cracked and
validated at scale; the geo-index prefix's real ARCHITECTURE is known
(a genuine R-tree, confirmed via firmware disassembly) and ~42-46% of
its individual records are byte-decoded and validated, but the full
byte-level node/MBR layout is not reached.

The container used by `eeuz.mp0`, `.mg1`–`.mg4` (`files.cfg`
compressionType `2`). See [Tile Geometry and Topology](Tile-Geometry-and-Topology)
for what's actually *inside* a tile.

## Header

80 bytes, a different template from the plain `SIEMENS` header used
elsewhere: `(*$SIEMENS&^)` + `Copyright 1998` + version strings, no
padding after — directory data starts immediately at byte 80.

## Directory region (byte 80 → first tile)

Two sub-parts:

### 1. Geo-index prefix — 🟡 architecture known, partially byte-cracked

Byte 80 → `table_start` (~87.7KB for `mg4`'s 6,110 tiles, ~14.4
bytes/tile). Variable-length records starting with an ascending uint32
counter, plus more fields; naive parsing becomes unreliable past the
first ~10 records (small integers collide) — this is now explained,
not just observed (below).

**The real ARCHITECTURE is confirmed, not guessed**: this is a genuine
**R-tree** — real, mangled C++ symbols found directly in the
firmware's own `FHDD6.FLI` via its symbol table (see
[Firmware Reversing](Firmware-Reversing)): `MDCacheTIRTree`,
`findNode(MapRect)`, `enlargeMBR`, `splitNodeElements`,
`intersectsRecursive`. This directly explains 2 properties already
observed empirically: the region's variable-length per-tile records
(real R-tree nodes hold a variable child count) and why a naive
ascending-counter walk collides after only ~10-32 entries (multiple
interleaved counters at different tree levels, not one flat sequence,
is exactly what a real multi-level tree produces). The exact byte-
level node/MBR layout was NOT reached — every nearby function in the
disassemblable (<9MB) range turned out to be a thin wrapper (RPC
proxy, mutex lock/unlock, sort helper) whose real work happens via a
call into the same unreachable 9MB+ region already documented on the
[Firmware Reversing](Firmware-Reversing) page — confirmed directly by
resolving `getVisibleArea`'s own computed call targets, landing at
~12.84MB with zero decodable code. This is now confirmed to be the
SAME wall as the routing-graph one, not a separate, narrower problem.

**Pivoted from "read the firmware code" (blocked) to "use the now-
known R-tree architecture to make a smarter guess at the raw bytes,
then validate at scale"** — found that a large fraction of the
region's small-integer pairs are literally `(tile_id, tile_id + 1)`,
i.e. leaf-level records reference tiles by the SAME numbering the flat
directory table uses, not a separately-sorted spatial rank (a more
exciting-looking rival hypothesis — a trailing field being a recursive
child pointer to another record instance — was tested at scale on
2,275 real records and REFUTED: 0.6% hit rate, indistinguishable from
noise).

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
confirmed). A future session needs a genuinely new idea here, not more
trial-and-error.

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

**This is what you'd need to look up "which tile covers lat/lon X,Y"
from the file's own index, or to register a brand-new tile where none
exists yet, without decompressing anything.** In the meantime,
`build_geo_index()`/`build_bbox_index()` (below) provide practical,
validated workarounds built from already-decodable tile content.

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
`find_tile_for_coord_bbox()`, `scan_native_geo_hints()`.
