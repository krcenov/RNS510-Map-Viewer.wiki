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

## `eeu.mod`'s real field names

[`eeu.mod`](eeu-mod-Database-Schema) names this table
`intersectionOffsetFile`, with 4 real leaf fields: `offset`,
`countAndType` (a wrapper), `type`, `count`. Confirms/renames what was
already found: `offset`=`zero4`, `count`=`vb`. `c80` is really `type`,
and its value shape now makes clean sense as a discriminator:
`type=0x80` (bit 7 set) is the "no real anchor" default; confirmed
anchors show `type` in `{0, 1}` (bit 7 clear) — plausibly bit 7 = "is
this a real offset/count pair", with 0/1 a genuine 2-valued sub-type for
real anchors. Not independently confirmed beyond this value-shape
observation.

## A later session's cross-reference attempts for the common-case `count`

**Tested and correlates (real, moderate, not a clean formula)**: `count`
for `zero4==0` (non-anchor) records correlates positively with how many
[`eeu.il`](eeu-il-Name-Intersection-Index) entries reference that same
`eeu.rd` record elsewhere in the file — Pearson `r ≈ 0.21` over the
739,211 `eeu.rd` records `eeu.il` references at least once. Records
`eeu.il` references at all have roughly DOUBLE the mean/median `count`
of records it never references (mean 7.23 vs. 3.82; median 5 vs. 2). A
real, statistically significant signal — not noise — but not an exact
per-record formula either.

**Tested and refuted**: [`eeu.rd`](eeu-rd-Road-Routing-Graph)'s own
unresolved `bytes[1:5]` does NOT correlate with `count` at full scale
(`r ≈ -0.02`, essentially zero) — this also corrected that field's own
"~5 distinct patterns" claim to **6,174 distinct values** at full scale
(no single value covers more than 0.41% of records). Also tested and
refuted: local road density (a coordinate-grid bucket count, ~100m
cells, over all 8,809,081 `eeu.rd` records, as a proxy for a literal
"intersection count" — this file's own real name is
`intersectionOffsetFile`) shows only a weak correlation with `count`
(`r ≈ 0.04-0.15`).

## Still open

1. **The common-case `count`'s exact meaning** beyond the `eeu.il`-
   reference-count correlation above. Its real range is 0–255, heavily
   skewed toward small values (2/1/3/0/4 are the 5 most common, >70% of
   records combined).
2. **Which ~31,318 of 8.8M records become anchors** isn't recovered — not
   a clean 1:1 with [`eeu.cty`](eeu-cty-and-Place-Search)'s 79,738
   top-level settlements either.
3. **`type`'s exact bit-level meaning** beyond the 0x80-vs-{0,1}
   discriminator (rare 129–255 outliers on the common-case side, and 2-7
   on a few confirmed anchors, aren't individually explained).
4. **Whether an anchor's list is ordered by anything** — checked
   alphabetical (no, only 16/100 sampled); distance/on-disk-order not
   tested.

## Reader code

`research/iof_reader.py` — `read_iof_records()`, `analyze_iof()`,
`anchor_indices()`, `parse_il_entry()`, `nearby_street_entries()`,
`il_reference_counts()`. Full methodology and every validation number
are in its module docstring.
