# `eeu.si` — Segment Classification Table

**Status: 🟡 Partially cracked** · 195 KB · NOT_COMPRESSED · Record
framing cracked and validated at full file scale; 2 of 5 real data bytes
decoded in exact schema order; 3 bytes not yet assigned to specific
fields.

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

## Not cracked: bytes 1-3 (24 bits), 15 more named fields

`driveable_lower`, `drivable_upper`, `toll_vignette`, `toll_road`,
`tollbooth_direction`, `hwy_complex_bit`, `restclass`, `landmark`,
`dbldig`, `detailedcity`, `urban`, `bifurcation_left`,
`bifurcation_right`, `rnc`, `truck_digitized` — 15 real fields, 24 real
bits, no per-field bit assignment determined.

One clean structural fact, not yet tied to a name: byte 2's low 3 bits
are always zero on every record (every observed byte-2 value is a
multiple of 8), leaving a clean 5-bit sub-field (values 0-30, 30/32
possible values used) — high cardinality, more consistent with a
multi-value code than a boolean flag, but not assigned to a specific
field name. Bytes 1 and 3 show no comparably clean internal boundary.

## Corrects a previous session's lead: `eeu.rd`'s `bytes[1:5]` is NOT a direct index into this file

[`eeu.mod`'s write-up](eeu-mod-Database-Schema) flagged `eeu.si` as "a
strong, not-yet-pursued lead" for
[`eeu.rd`](eeu-rd-Road-Routing-Graph)'s own unresolved `bytes[1:5]`
("candidate road-class flags"). Checked directly this session:
`eeu.rd`'s `bytes[1:5]` has only **~5 distinct patterns** across the
whole file — far too few to serve as a direct foreign-key index into
`eeu.si`'s 20,381 distinct records (a real FK into a table that size
needs on the order of 15 bits of entropy, not ~5 discrete states).

**This specific cross-reference does not hold up structurally.** More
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
