# Parcel Turn Restrictions

**Status: ✅ decoded and validated** (`direction` bit of multi-segment
records not explained) · all layers (`eeuz.mp0`, `eeuz.mg1`–`mg4`)

A parcel stores banned turns in two places:

1. **Simple bans** in each segment record (`restr_left` / `restr_right`,
   two bytes present when the record's `seg_turn_restr` bit is set, read
   by `parcel_reader.decode_segments()`): one bitmask per segment end,
   over the slots of the junction at that end.
2. **Multi-segment bans** in the `turn_res` section (located through the
   [parcel header](Parcel-Header-pcl_offs): `turn_res_list` /
   `turn_res_cnt`). `DBAL.OUT` calls these "multiseg restrictions".

Reader: `research/parcel_reader.py` — `decode_turn_res()`,
`banned_turns()`. Map viewer: "Turn restrictions" checkbox and
click-identify ([Map Viewer Tool](Map-Viewer-Tool)).

---

## Simple bans: `restr_left` / `restr_right`

A junction node lists the segments that meet there in **slots** (the
`nodes` section). For a segment end with mask *m*:

```
bit j of m set  =  entering this segment at this end, coming from the
                   junction's slot j, is banned
```

The segment's own slot bit is therefore "no U-turn". Source: `DBAL.OUT`'s
`db_succ_restricted_V002`: for each successor segment *i* of a node it
tests bit (index of the parent segment) of the successor's restriction
byte at that end, and marks the successor restricted if the bit is set
(or if the successor is not drivable in that direction).

## Multi-segment bans: `turn_res`

One little-endian `u32` per record; bit positions per `eeu.mod`:

```
bits  0-11  seg_idx    from-segment
bit   12    direction  (not explained; kept raw)
bits 13-15  count      number of arms - 1
bits 16-30  arm_no_0 .. arm_no_4, 3 bits each
bit   31    hand       end of the from-segment at the first junction:
                       0 = left node, 1 = right node
```

`arm_no_0` is a slot of the junction at the from-segment's `hand` end;
each following arm is a slot of the junction at the far end of the
segment the previous arm leads to. That is the walk `DBAL.OUT`'s
`check_one_restriction` / `check_pos` performs (`db_upack_turn_restrictions`
unpacks the same fields and stores `count + 1`). The firmware uses a
matching record to mark the manoeuvre as banned.

Example, fixture tile `mp0` 170360 (Moscow): two records, mirror images
of each other through the short connector segment 128:

| from | hand | arms | banned path |
|---:|---:|---|---|
| 134 | 1 | 1, 3 | 134 → 128 → 306 |
| 306 | 1 | 0, 3 | 306 → 128 → 134 |

i.e. "no crossing through the gap" between the two roads, in either
direction.

---

## Validation

* **Every tile, every layer:** `turn_res` fills its section exactly
  (4 bytes × count): 33,257 tiles, 213,916 records, 0 errors.
* **Bit layout:** with the layout above, `seg_idx` is always a real
  segment and the unused arm fields are always 0 (3,293 sampled
  records). Big-endian or MSB-first readings fail both checks.
* **`hand` picks the junction:** `arm_no_0` is a valid slot of the
  `hand`-end node in 98.9% of records; every remaining case is an end in
  a neighbouring parcel (an external node, segment marker bit set), where
  the slot list is not available locally. Local ends: 2,902 / 2,903
  valid. `direction` instead gives only 82–88%.
* **Arms are exits:** `arm_no_0` is the from-segment itself in only 7 of
  2,901 records; following the arms resolves to a path in 2,901 / 2,902.
  `arm_no_1` takes values 0–4 when present, so the second arm is used.
* **Simple masks are slot bitmasks:** in 129,900 local segment ends no
  mask ever sets a bit at or beyond the junction's slot count.
* **Turn angles:** banned turns skew sharp. `mp0`, junctions with ≥ 3
  roads: 7.4% of banned turns are 150–180° (near U-turn) vs 1.6% of
  allowed ones; 120–150°: 13.4% vs 8.1%. `mg2`/`mg4` show the same
  direction.
* **One-way streets:** 45% of `mp0` non-U-turn simple bans enter a
  one-way segment against its direction, against 1.2% of allowed turns,
  so a large share of bans restates the one-way rule. This also fixes the
  direction of `eeu.si`'s drivable bits (see
  [eeu.si](eeu-si-Segment-Classification-Table)).
* **Volume:** `mp0` 7% of junctions carry a ban other than a U-turn;
  generalized layers 20–64% (simplified divided-road junctions).
  After dropping U-turns and one-way repeats, 8.3% of 3-road and 12.5% of
  4-road `mp0` junctions remain.
* The Numba fast path (`parcel_fast`) produces the same bans in the same
  order as `banned_turns()` (3,000 tiles, 774,700 bans).

## Open

* What `turn_res`'s `direction` bit means.
* The time- and vehicle-dependent variant (`turn_info`) is not decoded;
  its count was 0 in every tile of a 2,000-tile sample across all layers.
