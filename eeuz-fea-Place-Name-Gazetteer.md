# `eeuz.fea` — Place-Name Gazetteer

**Status: 🟡 Partially cracked** · 553 MB · FEATURE_COMPRESSED
(compressionType `3` — a different directory encoding from MAP_COMPRESSED,
despite sharing the same 80-byte header and zlib-stream-packing shell) ·
4 of the file's directory tables now located and validated (T1–T4);
per-record coordinates remain the main open problem.

This is the file that answers "why has no cracked road tile ever shown a
lake, river, park, or coastline" — it's **not** road/water-polygon
geometry at all.

## What it contains (confirmed)

A general **multi-language named-place gazetteer**: cities/towns/villages
at every scale, named water bodies (Mediterranean, Black, Baltic, North,
Caspian Seas; Gulf of Bothnia), islands (the whole Greek archipelago), and
— not part of the original hypothesis — **road/route shield labels**
(European route numbers E50/E58/..., national route codes R22/A375/M4/...,
Asian Highway numbers AH30/AH61/...). None of the already-cracked
road-geometry files carry this content.

## Container

Same 80-byte `(*$SIEMENS&^)`/`Copyright 1998` header as MAP_COMPRESSED,
then an ~11.7MB directory region (byte 80 → file offset 11,727,784), then
standard RFC1950 zlib streams packed back-to-back to EOF — chaining
verified byte-exact across thousands of consecutive entries, with
occasional small non-zlib "gaps" between entries (not understood; skipped
via local brute-force re-scan, which works reliably).

## Entry content

Unrelated to MAP_COMPRESSED's tile schema (no `0x0146` magic, no
anchor+delta blocks). Entries are much smaller than tiles (42–63,348
bytes decompressed, mean ~380 bytes) and pack multiple small sub-records.
Most are compact, near-identical "stub" placeholder records; a minority
carry a **multi-language name table**:
`[1-byte language id][1-byte UTF-8 length][UTF-8 name bytes]`, repeated
once per language (20–26 languages for a major place).

**Validated**: an entry decodes a 26-language name table unambiguously
"Mediterranean Sea" in every language on the disc's market. A wide scan
(11 sample windows across the whole file, 33,628 entries, 922 with a
decodable name) found hundreds more real matches, including a Iași,
Romania entry decoding `IASI, JASY, IASIO, JÁSZVÁSÁR, JASSY, YASSY, YAS` —
every one a genuine historical/foreign exonym for that same real city
already validated via [`eeu.rd`](eeu-rd-Road-Routing-Graph) and
[`eeu.cty`](eeu-cty-and-Place-Search).

## The directory format — cracked (12-byte big-endian offset/length index)

The ~11.7MB directory region divides exactly into 977,308 fixed 12-byte
records plus an 8-byte trailer. **The crack**: each record is 3
**big-endian** uint32 fields — `(offset, declen, complen)` — a keyed
index into the file's own zlib entries, NOT little-endian and NOT a
simple sequential/spatial array. Validated at scale: a dense 1,191-record
run scores 1,008/1,191 (84.7%) exact byte-for-byte decompression-and-
length matches; a random 5,000-record sample scores 1,478/5,000 (29.6%);
searching for the LITERAL (offset, declen, complen) of 4 independently-
verified real places (Mediterranean Sea, Iași, Bratislava, Nisyros) finds
an exact, correctly-ordered 12-byte match every time. Two field-order
variants exist (`[declen,complen,offset]` and `[offset,declen,complen]`)
— a rotation, not a different encoding.

**This is a hash/keyed index, not a spatial or sequential table**: 42.7%
of consecutive records are byte-identical (collision/padding runs), only
57% of values are distinct, and a directory table can index an entry far
outside its own physical byte range (one table at 306–311MB indexes an
entry at 363MB).

**Also found**: this same 12-byte-record directory shape recurs *inside
the payload* too — a full-file enumeration hit a 5,001,156-byte gap
(exactly `416,763 × 12 + 0`) with the identical structural signature,
most likely marking a section/region boundary. So this file is not
`[header][one directory][one payload run]` — it embeds several more
directory-shaped regions mid-payload (see the next section — 2 more were
found and confirmed).

## A later session: tables T3 and T4 found — resolves Turku/Trondheim/Oslo completely

The open item above (3 test cities — Turku, Trondheim, Oslo, all
~550MB — had no record in either known table, evidence of at least one
more unlocated directory region) is now resolved. A **whole-file
stride-12 self-similarity scan** (`arr[:-12] == arr[12:]`, blocked and
averaged with numpy — a few seconds over the whole 553MB file, far
faster than sequential entry-by-entry walking) located every
directory-shaped region in one pass:

| Table | Byte range | Density | Records |
|---|---|---|---|
| T1 (known) | 80 – 11,800,000 | ~0.865 | 977,308 |
| T2 (known) | 306,200,000 – 311,200,000 | ~0.838 | 416,763 |
| **T4 (new)** | 529,687,345 – 529,889,749 | ~0.75 | 16,867 |
| **T3 (new)** | 546,882,678 – 547,158,126 | ~0.63–0.79 | 22,954 |

Both new tables share T1/T2's exact structure — real zlib-entry chain
walking confirms a genuine non-payload gap at each, with a real zlib
header resuming immediately after — plus a small twist: each starts with
an undecoded 6-byte prefix before its 12-byte-aligned records begin
(`gap_len - 6` divides evenly by 12 for both). Both verify at HIGH rates
with the existing `decode_directory_table()`/`verify_index_triple()`
machinery, no new code needed: **T3: 17,107/22,954 (74.5%)**, **T4:
9,968/16,867 (59.1%)** — both well above T1's own average (2.7%–73.5%
per block).

**Direct resolution**: the payload immediately following T3 contains
Turku (offset 550,612,987), Trondheim (550,725,854), and Oslo
(550,550,064) — the exact 3 cities confirmed absent from T1/T2.
`find_index_record_for_offset()` against T3 alone finds all 3
immediately, and the found `(declen, complen)` fields match a REAL
decompression at each city's own offset EXACTLY, 3/3, both fields —
Turku (16,028/10,596), Trondheim (34,972/24,283), Oslo (40,665/28,358),
no tolerance needed. This was never a hole in the offset/declen/complen
model, just an unlocated table.

A **5th, weaker candidate** at the very end of the file (~551.16M–EOF,
where real zlib chaining genuinely stops for good) was also found by the
same scan but does NOT verify cleanly at any byte phase tried (best:
3.4%, vs. 59–75% for T3/T4) — left as an honest, low-confidence lead,
not claimed as a validated 5th table.

## What's NOT cracked

- **Per-record coordinates.** Exhaustive scans for a plausible embedded
  lon/lat pair, and for an embedded pointer to the same place's
  [`eeu.cty`](eeu-cty-and-Place-Search) self-index (14 encodings × 6
  independent real cities, all zero hits, plus a directory-wide check) —
  both directly refuted, not just unconfirmed. A `.fea` entry can
  currently only be geolocated via its embedded name (cross-referenced
  against real-world geography or `eeu.cty`), not a stored position.
- **How many directory/section-boundary regions exist in total** — 4 are
  now confirmed (T1/T2/T3/T4) plus a 5th weaker, unconfirmed candidate at
  EOF — and what the small non-directory-shaped non-zlib gaps between
  ordinary entries actually are.

## A later session's new lead: `eeu.mod`'s own schema, in tension with the hash-table finding

[`eeu.mod`](eeu-mod-Database-Schema)'s `feature` block (never checked
against `eeuz.fea` specifically before) is the single largest in the
whole schema — ~77 real fields, describing:

```
MapHeader{db_cover bbox, parcel_width/height/cnt_x/cnt_y/norm_x/norm_y grid,
          feaType, scaleCnt, scales[]}
  -> ParcelHeader{offset, byteCnt, byteCntZip}          -- 12 bytes!
  -> FeatureDataHeader{category, type, flags, feaPointCnt, ...}
     [geometry variant: line | poly | point | road, each with delta_long/delta_lat]
```

**`ParcelHeader{offset, byteCnt, byteCntZip}` independently confirms and
names the already-cracked 12-byte directory triple above** — found two
different ways in the same session (`offset`=`offset`, `byteCnt`=`declen`,
`byteCntZip`=`complen`).

**Tested and refuted**: the schema's `parcel_cnt_x`×`parcel_cnt_y`
product, on the guess it should equal the directory's own 977,308-record
count — `977,308 = 929 × 1,052` — neither value appears anywhere as a
uint32 (either endianness) in the first 12MB of the file.

**The single most actionable new lead, not yet tested**: the schema
names `delta_long`/`delta_lat` as real per-geometry-point fields —
coordinates in this format are RELATIVE deltas, not absolute values,
directly explaining why the exhaustive absolute-coordinate search above
found nothing. A future session should search for a small delta pair
near an anchor (a parcel's own coordinate, or `eeu.cty`'s already-known
real position for that place) rather than a standalone absolute value.

**This is a genuine, unresolved tension, not a resolved contradiction**:
the schema's parcel-grid/delta-coordinate design sits uneasily next to
the independently well-evidenced "hash table, no locatable coordinate"
finding above. Possible reconciliations, none tested: this disc's build
may use only a subset of the schema's full generality (matching the
pattern seen elsewhere, e.g. [`eeuz.pca`](eeuz-pca-Country-Phoneme-Catalog)'s
always-zero `clusterOffset`/`clusterCount`) — note that T3/T4 (found and
confirmed above, including the Turku/Trondheim/Oslo table) show the same
offset/declen/complen index-triple shape as T1/T2, not a grid/delta-
coordinate one, so this reconciliation option remains open rather than
resolved; or the entries tested so far (Mediterranean Sea, Iași, ...) may
be a `type`/`category` that doesn't carry the `point`/`road` geometry
sub-structure at all.

**A still later session's first concrete attempt, inconclusive — mild
new evidence toward the last reconciliation above**: located Iași's own
name table precisely inside its 15,687-byte entry (byte 1336) and
inspected the 20 bytes immediately before it — the natural place for a
`FeatureDataHeader`/geometry block. Naively read as `category/type/
flags/feaPointCnt`, the 4th byte is 7 — implausible for a single city
label (should be a 1-point feature) — and no small int16 value in that
window resembles a plausible coordinate delta. Doesn't refute the
delta-coordinate theory (the anchor position was a guess, not derived
from the schema), but is a real data point against "Iași's geometry
sits directly adjacent to its name table," and toward "this entry may
not carry point geometry for Iași at all." A proper test needs an
actual sub-record walker (respecting `feaPointCnt`-driven variable
lengths), not yet built.

## Practical fallback (validated, useful on its own)

`enumerate_entries()` — brute-force but efficient back-to-back zlib
walking with automatic (now escalating-window) gap recovery — reliably
enumerates real entries across the whole file; `scan_names()` extracts the
multi-language name table from any given entry. Together these are, right
now, the only working way to enumerate and approximately geolocate
`.fea` content (via names), without a full coordinate decode.

## Reader code

`research/feature_reader.py` (full validation numbers, every refuted
hypothesis, and remaining candidate leads in its module docstring) —
`decode_directory_table()`, `verify_index_triple()`,
`find_index_record_for_offset()`, `enumerate_entries()`, `scan_names()`.
