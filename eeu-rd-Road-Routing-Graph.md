# `eeu.rd` — Road / Routing Graph

**Status: ✅ Cracked** (core fields) · 590 MB · NOT_COMPRESSED · Reference
disc: 8,809,081 records · A later session cracked 2 more fields
(`delta_long`/`delta_lat`, this segment's real bounding-box extent) via
[`eeu.mod`](eeu-mod-Database-Schema)'s own schema; the remaining 14
named fields (`cityAndCountryID` through `interchange`) still pack into
just 8 unresolved bytes.

The core road database — one record per named road segment, with its
coordinates and name.

## Layout

- **Header**: 94 bytes, ASCII `SIEMENS` / `(C) SIEMENS AG` / version strings — the same header template used by every NOT_COMPRESSED file on this disc.
- **Body**: fixed **67-byte records**, no gaps. `(filesize - 94) / 67` divides exactly (8,809,081 on the reference disc).
- Each record = **24-byte binary header + 43-byte NUL-padded ASCII name**.

### The 24-byte header

| Bytes | Field | Status |
|---|---|---|
| `[0]` | — | Unresolved (high entropy, 256 distinct values) |
| `[1:5]` | candidate road-class / one-way flags | Unresolved — cross-checked against `eeu.typ`, no match found. **Corrected**: a full-file-scale scan finds 6,174 distinct values (not "~5 distinct patterns" as this page previously reported from a much smaller sample) — no single value covers more than 0.41% of records. Also checked against [`eeu.si`](eeu-si-Segment-Classification-Table)'s `seginfo` table (a real road-classification table, since cracked): decoding `bytes[1]` with `eeu.si`'s own exact bit layout produces values filling the full available range rather than `eeu.si`'s own bounded ranges — not the same encoding. No correlation found with [`eeu.iof`](eeu-iof-Parallel-Road-Array)'s own `count` field either (`r ≈ -0.02`). |
| `[5:8]` | 3-byte LE, candidate shared-geometry pointer | Unresolved — often shared across same-name records |
| `[8:12]` | **longitude** (segment's own min/start corner), int32 LE, degrees = value / 100000 | ✅ Verified |
| `[12:16]` | **latitude** (segment's own min/start corner), int32 LE, degrees = value / 100000 | ✅ Verified |
| `[16:20]` | **`delta_long`** — ✅ CRACKED (a later session) | int32 LE, same /100000 convention, always **non-negative** (0 violations/20,000-record full-file random sample) — a bounding-box **width**, not a signed vector |
| `[20:24]` | **`delta_lat`** — ✅ CRACKED (a later session) | same as `delta_long` above |

## `delta_long`/`delta_lat` — cracked via `eeu.mod`'s own schema, validated at scale

[`eeu.mod`](eeu-mod-Database-Schema) names this table `road`
(`research/mod_reader.py`'s `extract_blocks()`, token `['rd']`), with a
real, ordered field list for the per-record `data` block:

```
cityAndCountryID, cityID, countryID, affixID, suffixID, prefixID,
typeID, roadInfo, highway, preferred, explicate, ramp, "name type",
interchange, min_long, min_lat, delta_long, delta_lat, name,
phoneRoadOffset, roadListIdMain
```

`min_long`/`min_lat` sit exactly where the already-verified longitude/
latitude fields are (bytes `[8:16]`), and `delta_long`/`delta_lat` come
immediately after, in the same position as the 2 fields this page
previously listed as "unresolved, small values" — bytes `[16:20]`/
`[20:24]`.

**Validated, not just position-matched**: a real 20,000-record random
sample across the whole 8,809,081-record file shows **zero negative
values** for either field (consistent with a bounding-box width/height,
which by definition can't be negative — no separate sign/quadrant field
needed anywhere). The implied segment diagonal (this segment's real
geographic extent, `[longitude, longitude+delta_long] × [latitude,
latitude+delta_lat]`, cos(lat)-corrected) has **median 350m, mean
1.1km**, with **96.8% under 5km** and **99.9% under 50km** — exactly
the real-world range of real named road-segment lengths, not noise.
`rns510_core.py`'s `RoadRecord` now exposes `delta_lon`/`delta_lat`
directly (same naming convention as its existing `lon`/`lat`),
confirmed working end-to-end through the real `MapProject.get_record()`
path, not just a standalone script.

**What's still open**: the first 14 named fields above
(`cityAndCountryID` through `interchange`) must pack into the
*remaining* 8 unresolved bytes (`[0]` + `[1:5]` + `[5:8]`) — mostly
small IDs/single-bit flags by name and position, several plausibly
cross-referencing `eeu.cty`/`eeu.ctr`/`eeu.typ` (`typeID` is a strong
candidate for an index into `eeu.typ`'s own 2,574 real entries, not yet
tested). **Tested and refuted**: `highway` as a single bit of byte
`[0]` — every one of its 8 bits is set in ~50% of records with
essentially identical route-like-name rates regardless of value
(~0.06 for all 8, using `research/iof_reader.py`'s
`is_route_like_name()`, 20,000-record sample) — zero correlation, not
simply one bit of byte `[0]` alone. The real packing of all 14 fields
across 8 bytes remains unresolved.

**Checked the firmware side too (as the user specifically asked)**:
the firmware's `dbal/DBAL.OUT` binaries (`research/dbal_reader.py`,
already found in an earlier session) confirm real compiled source
files for this table — `db_road.cpp`/`db_road_list.cpp`/
`db_road_cache.cpp`/`db_road_sel_char.cpp` — and one directly relevant
accessor name, `db_road_NameListDataByIndex_V004`. Unlike
[`eeu.si`](eeu-si-Segment-Classification-Table)'s rich `db_seg_*`
per-field accessor catalog (`db_seg_rank_V004`, `db_seg_speed_V004`,
...), no further per-field road-classification accessors were found
there — the firmware confirms the real handler code exists but doesn't
hand over a field-by-field breakdown for `eeu.rd` specifically. (Also:
`research/swl_5238_reader.py` already documents that even where a
relevant function NAME is known — `db_seg_rank_V004` itself — its
actual code address falls outside the disassemblable region of
`FHDD6.FLI`, confirmed across 3 independent firmware builds; bit-level
semantics aren't recoverable from the firmware by disassembly for
these classification-style fields, only field-name corroboration.)

The 43-byte name field is NUL-padded ASCII and **never includes the
localized street-type word** (e.g. `VIA`, `CONTRADA`) — those live only in
`eeu.typ`. E.g. a road near Linosa, Sicily is stored here as the bare name
`"GUITGIA"`, not `"CONTRADA GUITGIA"`.

## Validation

Coordinates verified against two independent real locations: records near
the start of the file decode to Linosa, Sicily; records ~300MB in decode
to Timișoara, Romania. Both match real street names at those exact
coordinates.

## Practical notes

- `eeu.rd` is **not spatially sorted** — looking up "what roads are near
  (lon, lat)" means scanning the whole 590MB file (or building your own
  index; see [Road Naming Join](Road-Naming-Join) for the in-memory
  numpy-vectorized approach the map viewer uses).
- Editing an existing record (name/coordinates) is fully supported by the
  GUI tool (`rns510_gui.py`/`rns510_core.py`) — the unresolved header
  fields are preserved byte-for-byte on edit. Note: editing just
  `lon`/`lat` does NOT recompute `delta_long`/`delta_lat` — the
  segment's real geographic extent shifts with its start corner but
  keeps the same width/height (the existing default, now a known,
  documented behavior rather than an unexamined one).
- Appending a brand-new road record works too, but is explicitly
  experimental: `eeu.il` (the name index) is updated, but the name-search
  trie/catalog (`eeuz.rt`/`.rl`/`.prl`) and the rendering tiles
  (`eeuz.mp0`/`.mg1`-`.mg4`) are **not**, so a new road may not render on
  the map display or be found by the unit's own address-entry search.

## Reader code

`rns510_core.py` (`RoadRecord`, read/edit/append) — `RoadRecord` now
exposes `delta_lon`/`delta_lat` directly alongside `lon`/`lat`. No
dedicated `research/` module — this file is simple enough that the
editing tool's own core module handles it directly.
