# `eeu.rd` — Road / Routing Graph

**Status: ✅ Cracked** · 590 MB · NOT_COMPRESSED · Reference disc: 8,809,081 records

The core road database — one record per named road segment, with its
coordinates and name.

## Layout

- **Header**: 94 bytes, ASCII `SIEMENS` / `(C) SIEMENS AG` / version strings — the same header template used by every NOT_COMPRESSED file on this disc.
- **Body**: fixed **67-byte records**, no gaps. `(filesize - 94) / 67` divides exactly (8,809,081 on the reference disc).
- Each record = **24-byte binary header + 43-byte NUL-padded ASCII name**.

### The 24-byte header

| Bytes | Field | Status |
|---|---|---|
| `[0]` | — | Unresolved (high entropy) |
| `[1:5]` | candidate road-class / one-way flags | Unresolved — cross-checked against `eeu.typ`, no match found. **Corrected**: a full-file-scale scan finds 6,174 distinct values (not "~5 distinct patterns" as this page previously reported from a much smaller sample) — no single value covers more than 0.41% of records. Also checked against [`eeu.si`](eeu-si-Segment-Classification-Table)'s `seginfo` table (a real road-classification table, since cracked): decoding `bytes[1]` with `eeu.si`'s own exact bit layout produces values filling the full available range rather than `eeu.si`'s own bounded ranges — not the same encoding. No correlation found with [`eeu.iof`](eeu-iof-Parallel-Road-Array)'s own `count` field either (`r ≈ -0.02`). |
| `[5:8]` | 3-byte LE, candidate shared-geometry pointer | Unresolved — often shared across same-name records |
| `[8:12]` | **longitude**, int32 LE, degrees = value / 100000 | ✅ Verified |
| `[12:16]` | **latitude**, int32 LE, degrees = value / 100000 | ✅ Verified |
| `[16:20]`, `[20:24]` | candidate cross-reference fields | Unresolved — small values, not matched to another file |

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
  fields are preserved byte-for-byte on edit.
- Appending a brand-new road record works too, but is explicitly
  experimental: `eeu.il` (the name index) is updated, but the name-search
  trie/catalog (`eeuz.rt`/`.rl`/`.prl`) and the rendering tiles
  (`eeuz.mp0`/`.mg1`-`.mg4`) are **not**, so a new road may not render on
  the map display or be found by the unit's own address-entry search.

## Reader code

`rns510_core.py` (`RoadRecord`, read/edit/append). No dedicated
`research/` module — this file is simple enough that the editing tool's
own core module handles it directly.
