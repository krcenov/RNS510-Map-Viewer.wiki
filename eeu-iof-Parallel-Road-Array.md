# `eeu.iof` — Parallel Road Array

**Status: 🟡 Partially cracked** · 52.8 MB · NOT_COMPRESSED · A real
"nearby street names" pointer mechanism is now cracked and validated for a
0.36% subset of records; the common case remains open.

A fixed per-record array parallel to `eeu.rd` — same 94-byte header, then
one 6-byte record per road record, in the same order.

## Layout

- Same 94-byte header.
- Fixed **6-byte records**, exactly the same count as `eeu.rd`
  (`(filesize - 94) / 6` matches `eeu.rd`'s own record count).
- `[uint32 LE "zero4"][uint8 "vb"][uint8 "c80"]`.

The earlier `[00 00 00 00][varying byte][0x80 constant]` sketch (from only
15 hand-checked records) turns out to describe just the common case — at
full-file scale (8,809,081 records) neither `zero4` nor `c80` is a true
constant.

## Cracked: the `.il` "nearby street names" pointer

For **31,318 records (0.3555%)**, `zero4` is nonzero — and it is an
**absolute byte offset into `eeu.il`**. `vb`, for these same records, is a
**count of consecutive `.il` entries** to read starting at that offset.
Together: one road's own list of *other* nearby street names.

**Validated directly against the real ISO:**

- 858/1000 randomly sampled `zero4` values land byte-exact on a real,
  parseable `eeu.il` entry (the `[11-byte prefix][name][0x00]` format
  already cracked for [`eeu.il`](eeu-il-Name-Intersection-Index)) — of
  those, **100%** resolve, via the entry's own embedded `eeu.rd` index, to
  a real road whose name matches the entry's own string.
- Chaining exactly `vb` such entries from `zero4` and validating every one
  the same way succeeds end-to-end for the large majority of a 500-record
  sample.
- **Geographic clustering — every one of 30 random anchors**: every entry
  in an anchor's list resolves to a real `eeu.rd` record within a few km
  of the anchor's own coordinates. `eeu.rd` is not spatially sorted, so
  this clustering cannot be chance.
- The anchor's own name is essentially never inside its own list
  (1/300 sampled) — a list of *other* nearby roads, not self-inclusive.
- Anchor names are frequently bare route/highway codes rather than full
  street names — real examples: `R102`, `T0803`, `B32`, `L73`, `SS1`,
  `D-400`, `180`.

**Practical reading (unverified on hardware)**: this looks like a real
"pick an area, browse its street names" catalog — independent evidence,
from a completely different file, for the same kind of destination-entry
UI need the [road name-search catalog](Name-Search-Catalog-rt-rl-prl)
(`.rt`/`.rl`/`.prl`) hypothesis addresses. Which mechanism (if either) the
real unit's own address-entry screen actually reads is unconfirmed.

## Still open

1. **The common-case `vb` byte** (~99.6% of records, `zero4==0`) is
   completely unresolved. Its real range is 0–255 (not 0–18, the old
   15-sample finding) — heavily skewed toward small values (2/1/3/0/4 are
   the 5 most common, >70% of records combined). A weak old cross-check
   against topology tag complexity (see
   [Tile Geometry and Topology](Tile-Geometry-and-Topology)) was never
   re-run at this file's real scale.
2. **Which ~31,318 of 8.8M records become anchors** isn't recovered — not
   a clean 1:1 with [`eeu.cty`](eeu-cty-and-Place-Search)'s 79,738
   top-level settlements either.
3. **`c80`'s exact bit-level meaning** isn't pinned down (`0x80` common
   case; `0` or `1` on confirmed anchors; rare 129–255 outliers,
   uninvestigated).
4. **Whether an anchor's list is ordered by anything** — checked
   alphabetical (no, only 16/100 sampled); distance/on-disk-order not
   tested.

## Reader code

`research/iof_reader.py` — `read_iof_records()`, `analyze_iof()`,
`anchor_indices()`, `parse_il_entry()`, `nearby_street_entries()`. Full
methodology and every validation number are in its module docstring.
