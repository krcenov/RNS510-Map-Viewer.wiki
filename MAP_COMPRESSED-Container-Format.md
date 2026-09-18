# MAP_COMPRESSED Container Format

**Status: 🟡 Partially cracked** — the flat tile table is ✅ cracked and
validated at scale; the geo-index prefix is ⚪ not cracked.

The container used by `eeuz.mp0`, `.mg1`–`.mg4` (`files.cfg`
compressionType `2`). See [Tile Geometry and Topology](Tile-Geometry-and-Topology)
for what's actually *inside* a tile.

## Header

80 bytes, a different template from the plain `SIEMENS` header used
elsewhere: `(*$SIEMENS&^)` + `Copyright 1998` + version strings, no
padding after — directory data starts immediately at byte 80.

## Directory region (byte 80 → first tile)

Two sub-parts:

### 1. Geo-index prefix — ⚪ not cracked

Byte 80 → `table_start` (~87.7KB for `mg4`'s 6,110 tiles, ~14.4
bytes/tile). Variable-length records starting with an ascending uint32
counter, plus more fields; naive parsing becomes unreliable past the
first ~10 records (small integers collide). Some embedded 4-byte values,
divided by 100000, land in plausible Eastern-Europe lat/lon ranges — a
plausible-but-unproven lead that this is a geographic index mapping a
coordinate/grid cell to a row in the flat table below.

**This is what you'd need to look up "which tile covers lat/lon X,Y" from
the file's own index, or to register a brand-new tile where none exists
yet.** In the meantime, `build_geo_index()` (see below) provides a
practical workaround.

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

**Also noted**: `decompress_tile()`'s `consumed` byte count is unreliable
for ~13% of tiles with default settings (a zlib buffering quirk, not data
corruption — `declen`/content match is unaffected) — don't rely on
`consumed` for anything correctness-sensitive; use the flat table's own
`complen` field instead.

## Reader code

`research/map_compressed_reader.py` — `find_tiles()`, `find_first_tile()`,
`read_directory()`, `decompress_tile()`, `pack_table_entry()`,
`build_geo_index()`, `find_tile_for_coord()`.
