# `eeu.si` — Segment Classification Table

**Status: 🟡 Partially cracked** · 195 KB · NOT_COMPRESSED · Record
framing cracked and validated at full file scale; 2 of 5 bytes fully
decomposed (byte 0, byte 4's low nibble) plus 3 more sub-fields
positioned within the remaining bytes; 11 single-bit flags remain
unassigned to a specific name.

A real road-segment classification/attribute table — road rank, class,
whether it's divided, tolled, paved, and more. Not previously examined —
only its candidate 8-byte record size (from the shared header's
`record_count_lo16` field) and its schema field list (via `eeu.mod`)
were known going in.

## Record format — cracked, validated at full scale (24,353 records)

94-byte header (record count 24,353 read straight from the header), then
exactly **24,353 fixed 8-byte records**: `24,353 × 8 = 194,824` bytes, an
exact match to the real body size, zero leftover.

```
bytes[0:5]  real per-record data, see below
bytes[5:8]  always zero on every record checked (24,353/24,353)
```

Only **20,381 of 24,353 records have a distinct 5-byte payload** —
3,972 records duplicate another record's exact value. Not a clean dedup
table (that would require zero duplicates); more likely allocated per
some other axis (e.g. per-region/country) where the same attribute
combination legitimately recurs.

## eeu.mod's real field list

[`eeu.mod`](eeu-mod-Database-Schema) names this table `seginfo`, with 20
real leaf fields once the 11 shared header-struct boilerplate strings
are excluded (see [Database Schema](eeu-mod-Database-Schema)): `rank`,
`class`, `divided`, [`drivables`: `driveable_lower`, `drivable_upper`],
`toll_vignette`, `toll_road`, `tollbooth_direction`, `hwy_complex_bit`,
`restclass`, `landmark`, `dbldig`, `detailedcity`, `urban`,
`bifurcation_left`, `bifurcation_right`, `rnc`, `truck_digitized`,
`route_num_type`, `paved`.

`drivables` is (by analogy with `eeu.pmm`'s own `type_and_listIndex`
wrapper, see
[Postal-Code Merge Tables](eeu-pmc-Postal-Code-Merge-Tables)) almost
certainly a struct/group name wrapping its two children
(`driveable_lower`/`drivable_upper`), not itself a 21st real field —
consistent with the inconsistent spelling ("driveable" vs "drivable"),
a real quirk of the original compiler's packing (a single logical value
split low/high across non-adjacent bits), not a project typo.

## Cracked: byte 0 = `rank` / `class` / `divided`, in exact schema order

```
bits[0:3]  rank      -- values 0-4 ONLY (5,6,7 never observed)
bits[3:7]  class     -- values 0-12 (13,14,15 never observed)
bit[7]     divided   -- boolean, 16.30% of records (3,970/24,353)
```

## Cracked: byte 4's low nibble = `route_num_type` / `paved`, the exact last 2 fields, in the last real byte

```
bits[32:35]  route_num_type  -- values 0-6 ONLY (7 never observed)
bit[35]      paved           -- boolean, 94.56% of records (23,029/24,353)
```

Both crackings are validated by:
- exact bit-width match — the sub-fields sum to a whole byte with no
  slack bits
- exact schema-order match — `rank`/`class`/`divided` are the first 3
  real leaf fields; `route_num_type`/`paved` are the exact last 2
- small/clean bounded value ranges — none of the 5 sub-fields fills its
  full bit-width range, consistent with real bounded enums rather than
  noise
- real-world plausibility — `divided`'s ~16% and `paved`'s ~95% are both
  realistic rates for a European road network

**Not independently confirmed against ground truth** — no populated
cross-reference was available this session (see below).

## Bytes 1-3 (24 bits), 15 more named fields — 3 more sub-fields positioned

`driveable_lower`, `drivable_upper`, `toll_vignette`, `toll_road`,
`tollbooth_direction`, `hwy_complex_bit`, `restclass`, `landmark`,
`dbldig`, `detailedcity`, `urban`, `bifurcation_left`,
`bifurcation_right`, `rnc`, `truck_digitized` — 15 real fields, 24 real
bits, of which bits[8:11] (byte 2's low 3 bits) and bit[23] (byte 3's
top bit) are always zero — 20 real bits of storage for 15 fields.

### Cracked: `driveable_lower`/`drivable_upper` = byte 1, bits[0:2]

Joint distribution across all 24,353 records: `(1,1)`=9,258, `(0,1)`=
7,548, `(1,0)`=7,547, `(0,0)`=**0** — these two bits are NEVER both
clear. Exactly matches real-world expectation for a "drivable in the
lower-numbered direction" / "drivable in the upper-numbered direction"
pair: a real road segment must be traversable in at least one direction
(a segment nobody can drive is not a real road), while bidirectional
`(1,1)` and the two single-direction cases are all real, distinct
possibilities. The near-identical `(0,1)`/`(1,0)` counts are consistent
with "lower"/"upper" being an arbitrary node-order label rather than a
real-world-meaningful compass direction.

### Cracked (identity): `tollbooth_direction` = byte 1, bits[4:6]

Joint distribution: `(0,0)`=23,729 (97.4%), `(1,0)`=314, `(0,1)`=310,
`(1,1)`=**0** — mutually exclusive, both rare (~1.3% each). Matches a
real "which direction requires toll payment" state: not a toll booth;
tolled one way; tolled the other way — never both.

### Cracked (position, plausible identity): `restclass` = byte 2, bits[3:7]

The 4 bits directly following byte 2's confirmed-always-zero bits[0:3].
All 16 of 16 possible 4-bit values are used across the file — a
fully-saturated range, the cleanest possible signal for a genuine,
tightly-packed enum field with no wasted bit (stronger than the 5-bit
interpretation tried first, which only used 30/32 values — bit 7
doesn't belong to this field).

### Not assigned to a specific name

The remaining 11 single-bit flags (`toll_vignette`, `toll_road`,
`hwy_complex_bit`, `landmark`, `dbldig`, `detailedcity`, `urban`,
`bifurcation_left`, `bifurcation_right`, `rnc`, `truck_digitized`)
occupy the remaining 11 real bits (byte 1's bits[2:4]+bit[6], byte 2's
bit[7], byte 3's bits[0:7]). The aggregate bit budget matches exactly
(11 fields, 11 bits, every field 1 bit wide), but no comparably clean
joint-exclusivity signature was found among them to anchor a confident
1:1 assignment to a specific field name.

## Corrects a previous session's lead: `eeu.rd`'s `bytes[1:5]` is NOT a direct index into this file

[`eeu.mod`'s write-up](eeu-mod-Database-Schema) flagged `eeu.si` as "a
strong, not-yet-pursued lead" for
[`eeu.rd`](eeu-rd-Road-Routing-Graph)'s own unresolved `bytes[1:5]`
("candidate road-class flags"). Originally checked against a since-
corrected "~5 distinct patterns" claim for that field — a full-file
scan actually finds **6,174 distinct values** — but even with the
correct cardinality, decoding `eeu.rd`'s `bytes[1]` directly using this
page's own exact `rank`/`class`/`divided` bit layout produces values
filling the FULL 0-7/0-15 range rather than `eeu.si`'s own bounded
0-4/0-12 ranges (and a 46.5% divided-equivalent rate vs. `eeu.si`'s own
16.3%) — `eeu.rd` does not directly embed `eeu.si`-style flags using
that encoding. Also tested (see
[Parallel Road Array](eeu-iof-Parallel-Road-Array)): `eeu.rd`'s
`bytes[1:5]` shows no correlation with `eeu.iof`'s own `count` field
either (`r ≈ -0.02`).

**This specific cross-reference does not hold up.** More
likely: the real `seginfoID` foreign key lives on the MAP_COMPRESSED
tile format's own segment records — [`eeu.mod`](eeu-mod-Database-Schema)'s
"Ordinary Map File" block independently names a `seginfoID` field there,
alongside `seg`/`restr_left`/`restr_right`/`left_node`/`right_node`/
`length` — not on `eeu.rd` at all. `eeu.rd` and the MAP_COMPRESSED tile
format are two separate representations of the road network. Not
pursued further this session (would require reopening the tile format's
own segment record parser).

## Reader code

`research/si_reader.py` — `read_si()`.
