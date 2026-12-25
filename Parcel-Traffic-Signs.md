# Parcel Traffic Signs and Overtaking Zones

**Status: ✅ structure decoded and validated; 5 of the sign types named
from evidence, the rest open** · `eeuz.mp0` only

An `mp0` parcel can carry three related sections (located through the
[parcel header](Parcel-Header-pcl_offs)):

| section | header fields | content |
|---|---|---|
| `traffic_sign` | `traffic_sign_list` / `_cnt` | signs placed on a segment |
| `traffic_sign_exc` | `traffic_sign_exc_list` / `_cnt` | the same records without a segment |
| `overtaking` | `overtaking_list` / `_cnt` | no-overtaking zones, per segment |

plus `traffic_sign_total_text_length` (total bytes of the sign texts).

Reader: `research/parcel_reader.py` — `decode_traffic_signs()`,
`decode_traffic_signs_exc()`, `decode_overtaking()`. Map viewer:
"Traffic signs" checkbox and click-identify ([Map Viewer Tool](Map-Viewer-Tool)).
`DBAL.OUT`'s `db_upack_traffic_sign` reads the same fields ("PSD Version 2
traffic signs").

---

## Record layouts

`traffic_sign` (field names from `eeu.mod`):

```
u16 segIDXAndDirection   bits 0-11 segIDX
                         bits 12-13 direction: 1 = left node -> right node,
                                               2 = right -> left
u8  vehiclesAndCategory  bits 0-5 applicableVehicles (bitmask, mostly 0)
                         bits 6-7 category
u8  signTypeAndTexts     bits 0-4 signType
                         bit 5 durationText present
                         bit 6 preWarningText present
[durationText]           NUL-terminated, e.g. "2KM(GER)": the sign's extent
[preWarningText]         NUL-terminated, e.g. "200M(GER)": distance ahead
```

The texts carry their language in parentheses (`GER`, `ITA`, `ENG`,
`TUR`, `SWE`, …) and are free-form ("0-1,2KM(SWE)", "100-400M(DAN)",
"6-19H(GER)").

`traffic_sign_exc`: the same record without `segIDXAndDirection`.

`overtaking`: one 3-byte little-endian bitfield per record
(`DBOvertakingBitfield`):

```
bits 0-11   segIDX
bit  12     sideUpper
bit  13     isFirstSegment
bits 14-23  trafficSignIdx   index into traffic_sign followed by
                             traffic_sign_exc
```

A zone is a run of records over consecutive segments that all point at
the sign that starts it.

---

## Sign types

`category` goes with the type: 1 for types 0, 1, 3, 4; 2 for 6, 7, 8;
3 for 9–21 (types 2, 5 and 22–31 do not occur). Counts over every `mp0`
tile; meanings only where the data supports them:

| type | count | category | evidence | meaning |
|---:|---:|---:|---|---|
| 0 | 375,156 | 1 | every overtaking-zone record points at type 0 or 3 | **no overtaking** |
| 1 | 113,856 | 1 | never pointed at; same category as 0 | ❓ (end of no overtaking?) |
| 3 | 15,504 | 1 | pointed at by overtaking zones; `applicableVehicles` 2 in 13% | **no overtaking (variant)** |
| 4 | 1,746 | 1 | | ❓ |
| 6, 7, 8 | 4,449 / 2,732 / 2,843 | 2 | | ❓ |
| 9–14 | 8,490 … 103,657 | 3 | short pre-warning texts ("in 100 m") | ❓ warnings |
| 15 | 203,082 | 3 | the road ahead bends left in 74% of cases | **curve to the left** |
| 16 | 208,521 | 3 | bends right in 75% | **curve to the right** |
| 17 | 187,040 | 3 | bends left in 61%; lengths "1KM", "2KM" | winding road, starting left (likely) |
| 18 | 202,046 | 3 | bends right in 64%; lengths | winding road, starting right (likely) |
| 19–21 | 17,015 / 26,598 / 4,099 | 3 | lengths ("1KM(GER)") | ❓ warnings |

Curve test: signed total heading change along the sign's own segment, in
the sign's direction, counting segments that turn ≥ 20° (3,000-tile
sample). Type 14 shows no preference (49% left).

---

## Validation

* **Every `mp0` tile:** 127,208 tiles, **1,555,290** signs; records fill
  the section exactly in every tile; every `segIDX` is a real segment.
  0 errors. `traffic_sign_exc`: 42,858 records, exact fill.
* **Texts:** the bytes of all texts (both sections, with their NULs)
  equal `traffic_sign_total_text_length` in every sampled tile (1,923).
* **direction:** on one-way segments (eeu.si, `drivable_upper` =
  left → right) direction 1 occurs only on left → right one-ways
  (619 / 619) and 2 only on right → left ones (602 / 602).
* **Overtaking:** **1,808,702** records; every `trafficSignIdx` points
  into traffic_sign + traffic_sign_exc (0 beyond), and every one at a
  type 0 (1,718,489) or type 3 (90,213) sign.
* Fixture `test_data/mp0_tile_99549.bin` (central Turkey): 18 signs,
  1 exception sign, 15 overtaking records, all checked by
  `py test_parcel_reader.py`.

## Where each type sits (evidence for the open types)

4,000 random `mp0` tiles; shares of signs per type. *junction*: the
segment end ahead (in the sign's direction) has ≥ 3 roads; *minor*: …and
another road there has a higher eeu.si rank; *zone*: the segment is in or
touches an overtaking zone; *zone end*: it is in a zone whose next
segment is not. Control: random segments of the same tiles.

| type | n | urban | rank 1 | rank 4 (motorway) | junction | minor | zone | zone end |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 7,664 | 55% | 29% | 12% | 42% | 2% | 93% | 4% |
| 1 | 2,391 | 27% | 24% | 19% | 27% | 0% | 95% | 13% |
| 3 | 342 | 90% | 9% | 61% | 20% | 0% | 96% | 2% |
| 4 | 28 | 86% | 0% | 79% | 4% | 0% | 100% | 0% |
| 6 | 79 | 75% | 3% | 47% | 22% | 0% | 37% | 6% |
| 7 | 49 | 20% | 4% | 73% | 20% | 0% | 47% | 10% |
| 8 | 60 | 50% | 3% | 45% | 27% | 2% | 35% | 10% |
| 9 | 177 | 69% | 15% | 34% | 41% | 2% | 23% | 1% |
| 10 | 276 | 83% | 6% | 32% | 24% | 1% | 24% | 2% |
| 12 | 723 | 79% | 49% | 4% | 53% | 3% | 8% | 1% |
| 13 | 698 | 57% | 59% | 1% | 54% | 4% | 6% | 1% |
| 14 | 2,064 | 70% | 62% | 3% | 47% | 2% | 14% | 2% |
| 19 | 320 | 33% | 42% | 19% | 36% | 1% | 32% | 3% |
| 20 | 504 | 50% | 45% | 16% | 39% | 0% | 30% | 5% |
| 21 | 78 | 81% | 6% | 56% | 19% | 0% | 24% | 0% |
| control | 52,520 | 64% | 13% | 2% | 60% | 5% | 4% | 0% |

What this does and does not show:

* No type behaves like a stop / give-way sign (*minor* is 0–4% for every
  type, below the 5% control).
* Type 1 ends a zone more often than type 0 (13% vs 4%), consistent with
  "end of no overtaking", but weakly.
* Types 3 and 4 are mostly on motorways and always in zones: consistent
  with "no overtaking for trucks" and its end, not proven.
* A lane-drop test for the category-2 types (6–8) had too few segments
  with lane data (16 / 2 / 14) to say anything.

## No names in the head unit

Unlike the conditional speed types (named by the firmware's
`VAdasSpeedLimitType` enum, see [Parcel ADAS](Parcel-ADAS-Speed-Limits)),
nothing in the main firmware image names these sign types: a string scan
of `Firmware/1500/.../A_HDD.frg` finds no traffic-sign class, enum or
icon name, only `DBAL.OUT`'s own unpacking code. The RNS-510 apparently
never uses this section (its map library reads it; its user interface
has nothing that shows it), so the type meanings have to come from the
data or another product's documentation.

## Open

* Meanings of types 1, 4, 6–14, 19–21, and of `applicableVehicles` bits.
* What `sideUpper` / `isFirstSegment` mean exactly.
* The sign's position along its segment is not stored; the viewer marks
  the segment's middle.
