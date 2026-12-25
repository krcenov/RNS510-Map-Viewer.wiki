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

## Open

* Meanings of types 1, 4, 6–14, 19–21, and of `applicableVehicles` bits.
* What `sideUpper` / `isFirstSegment` mean exactly.
* The sign's position along its segment is not stored; the viewer marks
  the segment's middle.
