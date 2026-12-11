# Parcel Header (`pcl_offs`)

**Status: ✅ fully decoded** · MAP_COMPRESSED (`eeuz.mp0`, `eeuz.mg1`–`mg4`)

Every decompressed map tile (a *parcel*) starts with a fixed **326-byte
header**. Its layout is not a guess: `eeu.mod`'s
[schema dictionary](eeu-mod-Database-Schema) names it `pcl_offs`
(width 326) and lists every field in order. The firmware reads it in
`DBAL.OUT`'s `db_upack_parcel` (one `db_upack_*` call per section). This
page gives the full layout and the checks it passes against the reference
disc.

Reader: `research/parcel_reader.py` — `read_pcl_offs()`,
`section_offsets()`, `PCL_OFFS_FIELDS`.

> **Correction.** [Tile Geometry and Topology](Tile-Geometry-and-Topology)
> used to describe word 0 as a magic number `0x0146`, bytes
> `0x0002`–`0x0017` as "small undecoded header fields", and the rest as a
> "spatial sub-index" of `declen`/`0` words. All three are this header:
> `0x0146` = 326 is `pos_list` (the first section starts right after the
> header), bytes 2–23 are the counts and offsets of the first sections,
> and the `declen`/`0` words are the offsets of **empty** sections.

---

## Layout

All fields are uint16 little-endian. A `*_list` field is the byte offset
of a section from the start of the decompressed blob; the field after it
is that section's record count (or byte size, where named `*_size`).

### Bytes 0–177: 89 section fields

| byte | field | byte | field |
|---:|---|---:|---|
| 0 | `pos_list` (= 326) | 2 | `pos_cnt` |
| 4 | `alt_list` | 6 | `alt_cnt` |
| 8 | `exc_pos_list` | 10 | `exc_pos_cnt` |
| 12 | `exc_alt_list` | 14 | `exc_alt_cnt` |
| 16 | `node_list` | 18 | `node_cnt` |
| 20 | `seg_list` | 22 | `seg_cnt` |
| 24 | `attr_list` | 26 | `attr_cnt` |
| 28 | `abs_addr_list` | 30 | `abs_addr_cnt` |
| 32 | `short_addr_list` | 34 | `short_addr_cnt` |
| 36 | `long_addr_list` | 38 | `long_addr_cnt` |
| 40 | `adas_list` | 42 | `adas_cnt` |
| 44 | `adas_speed_list` | 46 | `adas_speed_cnt` |
| 48 | `adas_oot_list` | 50 | `adas_oot_cnt` |
| 52 | `truck_list` | 54 | `truck_cnt` |
| 56 | `truck_speed_list` | 58 | `truck_speed_cnt` |
| 60 | `truck_oot_list` | 62 | `truck_oot_cnt` |
| 64 | `shape_list` | 66 | `shape_cnt` |
| 68 | `shape_size` (bytes) | 70 | `turn_res_list` |
| 72 | `turn_res_cnt` | 74 | `abs_addr_list_2` |
| 76 | `abs_addr_cnt_2` | 78 | `short_addr_list_2` |
| 80 | `short_addr_cnt_2` | 82 | `long_addr_list_2` |
| 84 | `long_addr_cnt_2` | 86 | `turn_info_list` |
| 88 | `turn_info_cnt` | 90 | `turn_info_time_dep_cnt` |
| 92 | `turn_info_vehicle_dep_cnt` | 94 | `drivable_time_dependent_list` |
| 96 | `drivable_time_dependent_cnt` | 98 | `drivable_info_list` |
| 100 | `drivable_info_cnt` | 102 | `drivable_info_time_and_vehicle_dep_cnt` |
| 104 | `drivable_oot_list` | 106 | `drivable_oot_cnt` |
| 108 | `lane_offs_list` | 110 | `lane_offs_cnt` |
| 112 | `lane_list` | 114 | `lane_cnt` |
| 116 | `lane_conn_list` | 118 | `lane_conn_cnt` |
| 120 | `lane_pair_list` | 122 | `lane_pair_cnt` |
| 124 | `lane_arm_list` | 126 | `lane_arm_cnt` |
| 128 | `slope_offs_list` | 130 | `slope_offs_cnt` |
| 132 | `slope_list` | 134 | `slope_cnt` |
| 136 | `citylistid_list` | 138 | `citylistid_cnt` |
| 140 | `intersection_view_list` | 142 | `intersection_view_count` |
| 144 | `intersection_view_arm_list` | 146 | `intersection_view_arm_cnt` |
| 148 | `intersection_view_image_name_list` | 150 | `intersection_view_image_name_size` |
| 152 | `junction_view_list` | 154 | `junction_view_count` |
| 156 | `junction_view_image_name_list` | 158 | `junction_view_image_name_size` |
| 160 | `traffic_sign_list` | 162 | `traffic_sign_cnt` |
| 164 | `traffic_sign_exc_list` | 166 | `traffic_sign_exc_cnt` |
| 168 | `overtaking_list` | 170 | `overtaking_cnt` |
| 172 | `traffic_sign_total_text_length` | 174 | `adas2_list` |
| 176 | `adas2_cnt` | | |

The first 17 four-byte pairs (bytes 0–67) are the "entries 0–16" used by
the older parcel decoder: entry 0 positions, 2 exc_positions, 4 nodes,
5 segments, 6 attributes, 7–9 address lists, 16 shapes.

### Bytes 178–321: `adas_shape_counts`, 24 rows × 6 bytes

| offset in row | field |
|---:|---|
| 0 | `flags` (bitfield, below) |
| 2 | `no_of_segments` |
| 4 | `no_of_shape_points` |

`flags` bits, from the schema:

| bits | field |
|---|---|
| 0 | `shape_height_present` |
| 1 | `shape_slope_present` |
| 2 | `shape_radius_present` |
| 3 | `shape_present` |
| 4–5 | `node_radius_present` |

On `mp0` the 24 rows always carry the same flag values, in this order:

```
31 15 29 13 30 14 28 12  27 11 25 9 26 10 24 8  19 3 17 1 18 2 16 0
```

The rows **partition the parcel's segments**: segments are stored grouped
in row order, `Σ no_of_segments = seg_cnt`, and the rows with
`shape_present` come first, so `Σ no_of_segments (shape_present) =
shape_cnt`. That is the reason behind the decoder's rule "segment *i* has
a shape iff *i* < `shape_cnt`". `Σ no_of_shape_points` equals the number
of decoded shape points.

On `mg1`–`mg4` all 24 rows are zero (no shapes on these layers).

### Bytes 322–325

| byte | field |
|---:|---|
| 322 | `node_radius_total_cnt` |
| 324 | `no_of_segs_with_node_radius` |

Both are zero in every tile on the reference disc.

---

## Section rules

* **Section end** = the nearest larger offset among *all* non-empty
  sections in this header (not only entries 0–16), else the end of the
  blob.
* **Blob order is not header order.** For example `abs_addr_list_2` /
  `short_addr_list_2` are stored right after `short_addr_list`, before
  `adas_list`. Sort by offset; never assume the next header field is the
  next section.
* **On-disk order** (one order, consistent with every tile on the disc;
  only non-empty sections appear):
  `pos`, `alt`, `exc_pos`, `exc_alt`, `node`, `seg`, `attr`, `abs_addr`,
  `short_addr`, `long_addr`, `abs_addr_2`, `short_addr_2`, `long_addr_2`,
  `adas`, `adas_speed`, `adas_oot`, `shape`, `turn_res`,
  `drivable_time_dependent`, `drivable_oot`, `lane_offs`, `lane`,
  `lane_conn`, `lane_pair`, `lane_arm`, `traffic_sign`,
  `traffic_sign_exc`, `overtaking`.
* **Empty sections** (count 0) point at the start of the next non-empty
  section, or at the end of the last section's data (normally `declen`).
  Exception: on `mg1`–`mg4`, `junction_view_list` and
  `junction_view_image_name_list` are `0`.
* **Two trailing bytes.** In 23 of 194,705 `mp0` tiles the blob is 2 bytes
  longer than the last section's data, which ends at an odd offset (e.g.
  tile 824: the ADAS data ends at 409, `declen` = 411). There, trailing
  empty sections point at 409, and a "section end = `declen`" rule makes
  the last section look 2 bytes too long.
* `shape_size` is the shape section's size in bytes.

### Two older open questions this closes

* **The `mg1`–`mg4` "segment tail"** (bytes after the last segment
  record, in 15–25% of generalized tiles) is not an unknown block and not
  signs. It is the **turn-restriction section** (`turn_res_list`) or the
  **time-dependent drivable section** (`drivable_time_dependent_list`),
  which the 0–16-only section-end rule did not know about. Checked on
  4,000 `mg` tiles: a tail is present exactly when one of these two
  sections follows the segments.
* **"Trailing bytes" after `short_addr`** (e.g. tile 170360: a 2,524-byte
  section for 32 × 11-byte records) are the second address lists
  (`abs_addr_list_2`, then `short_addr_list_2`). With the correct section
  end, every fixed-size address list fills its section exactly.

### Related names from the same schema

* Segment-attribute section (`attr_list`, entry 6): records of
  `rec_len`, `seg_idx`, `attrID`, then `attrData`, which includes
  `signData` (`signInfo` = `signLevel` 2 bits + `signType` 3 bits,
  `msgLen`, `exitNums`, `msg`).
* Node bytes: `nodeinfo0` = `count` (4 bits) + `sHands` (4 bits);
  `nodeinfo1` = `sRank` (3 bits) + `sDepth` (5 bits); long nodes have
  `lHands`, `nodeinfo2` = `lRank` + `lDepth`, `nodeinfo3`.
* Segment `length` is a 4-byte field in the schema (the decoder reads 3
  bytes plus a tail byte that is always 0).

---

## Validation

Every tile on the reference disc was decompressed and checked
(`mp0` 194,705 · `mg1` 63,996 · `mg2` 34,209 · `mg3` 16,503 · `mg4`
6,110 = 315,523 tiles):

| check | result |
|---|---|
| `pos_list` = 326 | all tiles |
| every non-empty section offset inside the blob, no two equal | all tiles |
| a single on-disk section order (above) with no conflicting pair | all tiles |
| `adas_shape_counts` flag order as above (`mp0`) / all zero (`mg`) | all tiles |
| `Σ no_of_segments` = `seg_cnt` (`mp0`) | 194,705 / 194,705 |
| `Σ no_of_segments` over `shape_present` rows = `shape_cnt` (`mp0`) | 194,705 / 194,705 |
| `shape_size` = shape section bytes | every tile with shapes |
| fixed-size address lists (7 / 11 / 13 bytes) fill their section exactly | all but 20 `mp0` tiles, each the two-trailing-bytes case |
| empty-section offsets explained by the rule above | all but 23 `mp0` tiles, each the two-trailing-bytes case |
| `node_radius_total_cnt`, `no_of_segs_with_node_radius` | 0 in all tiles |

On a random 1,500 tiles per layer (7,500), the full parcel decode with
the corrected section ends leaves **no segment tail** in any tile, and
`node_max` = `pos_cnt` in all of them. Decoded road geometry (positions,
segments, nodes, shapes) is byte-identical under the old and new
section-end rules on 2,500 sampled tiles; only the tail bytes change.

The `mg` segment tail was checked on 1,000 tiles per `mg` layer
(4,000): 832 tiles have a tail, in each case followed by
`turn_res_list` (717) or `drivable_time_dependent_list` (115); the 3,168
tiles without a tail have no later section.

---

## Reproduce

```python
import parcel_reader as pr
cat = pr.read_catalog(r"...\db\eeuz.mp0")
blob = pr.read_parcel_blob(r"...\db\eeuz.mp0", 170360, catalog=cat)
hdr = pr.read_pcl_offs(blob)
for name, off, cnt in pr.section_offsets(blob):
    print(name, off, cnt)
```

`py test_parcel_reader.py` checks the header on the bundled fixture tile
(170360).
