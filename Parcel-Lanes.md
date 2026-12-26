# Parcel Lanes

**Status: ✅ decoded and validated** (arrow bits 3, 5, 8, 9, divider
and lane-use codes not identified) · `eeuz.mp0` only

Five sections (located through the [parcel header](Parcel-Header-pcl_offs))
describe the lanes of a road segment and how they connect at junctions:

| section | record | content |
|---|---|---|
| `lane_offs` | 4 bytes | `segIDX` u16, `offset` u16 — a **byte** offset into `lane` |
| `lane` | 3 bytes | one lane |
| `lane_conn` | 7 bytes | one lane connection at a junction |
| `lane_pair` | 1 byte | `lane_from` (low nibble) → `lane_to` (high nibble), 1-based |
| `lane_arm` | 1 byte | `arm1` (low nibble), `arm2` (high), 15 = none |

Reader: `research/parcel_reader.py` — `decode_lanes()`,
`decode_lanes_from()`, `lane_sections()`, `node_slots()`. Map viewer:
click-identify ([Map Viewer Tool](Map-Viewer-Tool)). `DBAL.OUT`'s
`db_upack_lane_offs` / `_lanes` / `_lane_conns` / `_lane_pairs` /
`_lane_arms` copy these fields unchanged.

---

## Layouts

**`lane_offs`**: a segment's lanes run from its `offset` to the next
record's `offset` (or the end of `lane`), 3 bytes per lane. The
offsets are bytes, not lane numbers (they step 0, 3, 6, …).

**`lane`** (3-byte little-endian bitfield, names from `eeu.mod`):

```
bits 0-2    direction_of_traffic_flow   2 = left node -> right node,
                                        3 = right -> left
bits 3-5    lane_divider_type
bits 6-7    exit_entrance_lane
bits 8-17   arrow_direction             bitmask, below; 0xFF = no arrow
bits 18-21  lane_use_2
```

**Arrow bits**, clockwise from straight on:

| bit | arrow | evidence (real turn of the connections the lane is used for) |
|---:|---|---|
| 0 | straight | 89% straight, 2% left, 9% right |
| 1 | slight right | 28% right, 1.5% left |
| 2 | right | 31% right, 0.6% left |
| 3 | sharp right | not seen in the sample |
| 4 | U-turn | 55% left, 0% right (38 cases) |
| 5 | sharp left | 3 cases |
| 6 | left | 29% left, 1.4% right |
| 7 | slight left | 33% left, 2% right |
| 8, 9 | ? | |

`0xFF` (all eight directions) is by far the most common mask (no arrow
painted). Common combinations: straight + right, straight + left.

**Lane order:** a segment's lanes are stored left to right for traffic
left node → right node (`flow` 2) and right to left for `flow` 3. In 60
Sofia `mp0` tiles, lanes with only right-turn arrows sit at mean position
0.96 of the list (0 = first, 1 = last) for flow 2 and 0.06 for flow 3;
left-turn-only lanes at 0.04 and 0.95.

**`lane_conn`** (7 bytes):

```
3-byte LE bitfield  bits 0-11 seg_idx, bit 12 hand (junction end:
                    0 left node, 1 right node), bits 13-17 turn_direction
                    (31 in every record seen)
u16 pair_offset     start of this connection's lane_pair run
u16 arm_offset      start of its lane_arm run (both run to the next
                    connection's offsets)
```

`arm1` is the **1-based slot** of the exit road at that junction (the
junction's slot list, as in [turn restrictions](Parcel-Turn-Restrictions));
`arm2` is mostly 15 (none).

---

## Validation

* **Every `mp0` tile:** 56,943 tiles, 1,702,792 segments with lanes,
  **4,080,601** lanes, **2,896,355** connections, 0 errors. Lane spans are
  always positive multiples of 3 and add up to `lane_cnt` in every tile;
  every `segIDX` is a real segment.
* **Arms** (1-in-10 subset of tiles, local junctions): `arm1` is a valid
  1-based slot in 282,893 of 282,970 cases (77 not). Read 0-based instead,
  39% would be out of range. The slot is the from-segment itself in only
  106 of 38,178 sampled cases, so it is the exit road.
* **Lane numbers:** `lane_from` is always within the segment's lane count
  (418,479 / 418,479).
* **Traffic flow:** on one-way segments (eeu.si, `drivable_upper` =
  left → right) flow 2 occurs on left → right one-ways (10,197 / 10,203)
  and flow 3 on right → left ones (10,438 / 10,441).
* The per-segment lane count only partly agrees with the ADAS record's
  `no_of_lanes` byte (equal to the sum of its two nibbles in 37% of
  segments, to one nibble in 37%, to neither in 26%), so that byte's
  encoding is still open.

## Open

* Whether lane numbers count from the left or the right, and how they
  relate to the two flow directions on a two-way segment.
* Arrow bits 3, 5, 8, 9; `lane_divider_type`, `exit_entrance_lane`,
  `lane_use_2`; `turn_direction` (always 31); `arm2`.
