# Parcel Core Sections: Positions, Segments, Nodes, Shapes, Addresses

**Status: ✅ decoded and validated** · `eeuz.mp0`, `eeuz.mg1`–`mg4`

What is inside a *decompressed* map tile (a *parcel*) — the sections the
road geometry and connectivity are built from. For the container (file
header, k-d geo-index, per-tile directory) see
[MAP_COMPRESSED Container Format](MAP_COMPRESSED-Container-Format); for
the 326-byte header that locates every section see
[Parcel Header (`pcl_offs`)](Parcel-Header-pcl_offs).

Reader: `research/parcel_reader.py` (standalone, no dependencies), with a
Numba fast path in `research/parcel_fast.py`. Tests:
`test_parcel_reader.py`.

The layouts are a port of real `DBAL.OUT` functions, not a statistical
guess: decompiled with IDA/Hex-Rays, ported 1:1 to Python, and checked
against a Unicorn emulator executing the real PowerPC code on real
parcels (in the source project). Function addresses are from
`dbal/V010_015/DBAL.OUT` (image base `0x08000000`):

| function | address |
|---|---|
| `db_upack_positions` | `0x08060598` |
| `db_upack_exc_positions` | `0x08060994` |
| `db_upack_segs` | `0x08061cc4` |
| `db_upack_segment_data` | `0x08061774` |
| `db_upack_nodes` | `0x08061148` |
| `db_upack_shape` | `0x08062608` (uncompressed `shape_size[]` + i16) |
| `db_upack_shape_compressed_fast` | `0x08062804` (bit-packed variant; not used on this disc) |
| `db_upack_parcel` | `0x0806652c` |

> This page replaces the repository note `research/mp0-parcel-internals.md`
> and corrects it where later work showed it wrong: the header beyond
> entry 16 *is* fully decodable, section ends must use the whole header,
> the `mg` "segment tail" is the next section, and the "trailing bytes"
> after the short address list are the second address lists.

---

## 0. The model in one paragraph

After `zlib.decompress()` a tile starts with the 326-byte
[parcel header](Parcel-Header-pcl_offs) of section offsets and counts.
Section 0 is the **positions array**: a delta-coded list of all node
coordinates in the parcel, *not* a polyline. A road polyline is built per
segment from `left position + shape deltas + right position`, and the
segment ↔ node connectivity comes from the `nodes` section. The old
"feature blocks" were simply the positions array; the "oscillating
overrun" and the "10-byte topology table" were segment/node data read
with the wrong model.

**Section end:** the nearest larger offset among *all* non-empty
sections in the header (not only the first 17 entries), else the end of
the blob. The on-disk section order is not the header order; see the
header page.

---

## 1. Positions and exc_positions

Header fields `pos_list` / `pos_cnt` and `exc_pos_list` / `exc_pos_cnt`.
A sequence of self-delimiting blocks:

```
uint16 n_deltas
int32  anchor_lon      # 1/100000 degree
int32  anchor_lat
n_deltas × (int16 dlon, int16 dlat)   # cumulative from the anchor
```

`Σ (1 + n_deltas)` over all blocks equals the count. Usually one block,
not always (e.g. tile 180809 has 45 blocks).

**A point array, not a polyline:** consecutive positions can be tens or
hundreds of metres apart in arbitrary order (fixture 170360: median
220 m, max 913 m between consecutive positions); drawing them as one
chain produces the old zig-zag.

`exc_positions` has the same format. A segment endpoint uses
`exc_positions` when its marker bit is set (an end that belongs to a node
stored in another parcel), otherwise `positions`. Node ids are position
indices.

### Cross-parcel links (`eeuz.mp0`)

A segment that crosses a parcel border is stored in **both** parcels. In
each, its far end is an `exc_positions` entry that is not in the node
table, and that coordinate is **exactly** the position of a real node in
the neighbouring parcel. That node lists its own copy of the segment,
whose other end is in turn the exact coordinate of the first parcel's
node. So the link is resolved by exact coordinate, with no tolerance:

1. Take the border end's `exc_positions` coordinate.
2. Find the neighbouring parcel (via the [k-d tree tile boxes](MAP_COMPRESSED-Container-Format))
   whose `positions` contain it. Node id = position index.
3. At that node, the arriving slot is the segment whose other end equals
   the near end's coordinate.

Audit, 400 random `mp0` tiles: every segment end is either in its
parcel's node table (293,376) or such a border end (15,890), with no third
kind, and **99.87%** of the border ends (15,870) resolve this way. All of
them lie outside their own tile's box. `research/tmc_reader.py`'s
`RoadGraph` uses this rule to walk TMC chains across tiles
([`eeu.tmc`](eeu-tmc-TMC-Traffic-Data)).

**Generalized layers (`mg1`–`mg4`): node-less `exc` ends also link down to
`eeuz.mp0`.** Most of them (about 85–90%) lie *inside* their own tile.
Each is the **exact coordinate of an `mp0` node**: the point where the
simplified road meets roads that exist only in finer layers. Of the ones
outside the tile, 78–85% resolve to a same-layer neighbour as above. The
rest are again exact `mp0` nodes.

| Sample | Node-less `exc` ends | Exact `mp0` node | No exact node anywhere |
|---|---|---|---|
| `mg1`, inside own tile | 600 | 600 | 0 |
| `mg2`, inside own tile | 600 | 600 (60 also an `mg1` node) | 0 |
| `mg4`, inside own tile | 598 | 598 (often also `mg1`–`mg3` nodes) | 0 |
| `mg2`, outside own tile, no same-layer match | 600 | 600 | 0 |

So every segment end without a node in its own parcel is either a node of
the neighbouring parcel on the same layer, or a node of the full-detail
`mp0` network at exactly that coordinate.

## 2. Segments

Header fields `seg_list` / `seg_cnt`. Variable-length records, decoded
exactly as `db_upack_segment_data`; field names from `eeu.mod`:

```
b0 (seginfo0): bit0 seg_marker_left (left end in exc_positions)
               bit1 seg_marker_right
               bit2 seg_turn_restr
               bits3-4 seginfoID_ext_count
               bits5-7 low 3 bits of seginfoID
ext bytes:     high bits of seginfoID: idx = (b0 >> 5) | (byte[k] << (3 + 8*k))
if bit2:       restr_left (u8), restr_right (u8)   -> turn-ban bitmasks
if bit0:       left_node  (u16 LE)
if bit1:       right_node (u16 LE)
length:        4-byte field in the schema; read as u24 LE + a tail byte
               that is always 0 on this disc
```

`seginfoID` indexes [eeu.si](eeu-si-Segment-Classification-Table).
`restr_left` / `restr_right` are documented on
[Parcel Turn Restrictions](Parcel-Turn-Restrictions). `hasShape` is the
segment's **ordinal** (`seg_index < shape_cnt`), not a field; the
`adas_shape_counts` table in the header explains why (segments are stored
grouped by shape flags). The record's `left_node` / `right_node` are only
an initial hint: the node lists overwrite them (next section).

**`length` is in feet.** It equals the segment's polyline length × 3.28
on every layer: median ratio 3.275 against an equirectangular metre
estimate that runs ~0.2% long (1 m = 3.2808 ft), with an interquartile range of
3.271–3.280 and correlation 1.000 over 53,503 `mp0` segments. `mg2` and
`mg4` give 3.280 and 3.279. Spot checks in the viewer: stored 44 / 20 /
88 m against 44 / 19 / 88 m of drawn geometry.

## 3. Nodes (topology)

Header fields `node_list` / `node_cnt`. Each entry starts with
`nodeinfo0`:

```
count = nodeinfo0 & 0x0F

count <= 4  ("short", 10 bytes):
    +0 u8   nodeinfo0     count (4 bits), sHands (4 bits)
    +1 u8   nodeinfo1     sRank (3 bits), sDepth (5 bits)
    +2 u16[count] segment slots (LE)
    hands = nodeinfo0 >> 4
    next node id += 1

count > 4   ("long", 20 bytes = two 10-byte slots in memory):
    +0 u8   nodeinfo0
    +1 u8   lHands
    +2 u8   nodeinfo2     lRank (3 bits), lDepth (5 bits)
    +3 u8   nodeinfo3
    +4 u16[8] segment slots (LE)
    hands = lHands
    next node id += 2
```

For slot `i`: `seg_idx = u16 & 0x0FFF`; `hands` bit `i` set = the slot is
that segment's **right** end, clear = its left end; the segment's
left/right node becomes the current node id. **This is the real
adjacency of the parcel**: a node lists the segments that meet there and
which end of each. Slot indices are what turn restrictions and lane
connections refer to ("arms").

**`sRank` / `lRank` (low 3 bits of `nodeinfo1` / `nodeinfo2`) is the
coarsest road layer the junction exists in**: 0 = `mp0` only, 1–4 =
also on `mg1`…`mg4`, where a node sits at exactly the same coordinate.
This held for 1,600 of 1,600 sampled `mp0` nodes (values 0–4, short and
long records). `sDepth` / `lDepth` (high 5 bits) is almost always 0,
occasionally 1 on junctions that reach layers 1–3; its meaning is open.
`parcel_reader` exposes both as `rank` / `depth`.

`node_cnt` counts **10-byte slots**, not nodes (a long node takes two).
In every sampled tile the final node id equals `pos_cnt`.

The long-node detail is where Ghidra's decompilation had a real bug (it
used `nodeinfo0` instead of `lHands`); IDA and the raw `r2` disassembly
agree, and the port follows them.

## 4. Shapes

Header fields `shape_list` / `shape_cnt` (and `shape_size` = the
section's size in bytes):

```
shape_cnt + 1 × uint16 LE bounds, relative to the section start
bounds[0] = 2 * (shape_cnt + 1)
shape i = int16 pairs from (bounds[i] & ~1) to (bounds[i+1] & ~1)
```

Each pair is a cumulative `(dlon, dlat)` from the segment's left node, in
1/100000 degree. A shape holds only **intermediate** points; the right
node is appended separately, and `left + Σ deltas` is not expected to
equal `right` (the shape is a simplification).

This disc uses the **uncompressed** layout above (`db_upack_shape`): the
first shape of tile 0 starts with `bounds[0] = 14` and five i16 pairs
`(4692, -182), (3061, -134), …`, which is not a bit stream. Do not apply
`db_upack_shape_compressed_fast`.

`mg1`–`mg4` usually have `shape_cnt == 0`.

## 5. Address lists

Header fields `abs_addr_list`, `short_addr_list`, `long_addr_list` and the
second set `abs_addr_list_2`, `short_addr_list_2`, `long_addr_list_2`
(the second set is stored right after the first, before `adas`):

| list | record | layout |
|---|---|---|
| `abs_addr` | 7 B | `u16 segIDX`, `u8 nameinfo`, `u32 roadID` |
| `short_addr` | 11 B | `u16 segIDX`, `u8 nameinfo`, `u32 roadID`, then `range`: `u8 addrinfo`, `u8 delta`, `u16 base` |
| `long_addr` | 13 B | `u16 segIDX`, `u8 nameinfo`, `u32 roadID`, then `range`: `u8 addrinfo`, `u8 msb_base`, `u16 lsw_base`, `u16 delta` |

`roadID` indexes `eeu.rd` (67-byte records at offset 94), which is where
street names live ([Road naming join](Road-Naming-Join)). With section
ends taken from the whole header, every fixed-size list fills its section
exactly (e.g. tile 170360: `short_addr` is 32 × 11 = 352 bytes, followed
by `abs_addr_list_2`; the earlier "2,524-byte section with undecoded
trailing bytes" was the second address lists).

`mg1`–`mg4` carry no address lists (0 found), so names there come from
coordinate matching.

## 6. Building a road polyline

```
left  = positions[left_node]        (or exc_positions if marker_left)
right = positions[right_node]       (or exc_positions if marker_right)
pts   = [left]
if segment.hasShape:
    lon, lat = left
    for dlon, dlat in shapes[segment_index]:
        lon += dlon; lat += dlat
        pts.append((lon, lat))
pts.append(right)
```

All points are in 1/100000 degree.

---

## 7. Validation

* **Fixture** `test_data/mp0_tile_170360.bin` (Moscow, Bersenevskaya
  embankment): 22,224 bytes, 255 positions, 47 exc positions, 335
  segments, 255 nodes, 148 shapes, 726 absolute and 32 short addresses.
  All 335 polylines decode; every node reference resolves; all points
  stay within 0.05° of the positions bbox.
* **Real road names:** on tile 170360, segments with a `roadID` land
  inside the corresponding `eeu.rd` bounding boxes, with names such as
  `BERSENEVSKIY` / `BERSENEVSKAYA`; on tile 1 (France) `VERS-VAUX` /
  `FARGOUT`.
* **Independent audit, 1,000 random tiles per layer (5,000):** 0 parse
  failures; `pos_list == 326` in all; positions / exc / segment / shape
  counts exact; final node id = `pos_cnt` in all; 0 bad node references,
  0 invalid segment endpoints, 0 bad shape bounds, 0 out-of-range address
  records. `mp0` address lists present in 1,000 / 1,000 tiles (`abs`),
  812 (`short`), 6 (`long`); `mg1`–`mg4` none.
* **Segment sections consumed exactly:** with whole-header section ends,
  no tile leaves bytes after the last segment record (7,500 sampled
  tiles); the old `mg` "tail" was the turn-restriction or time-dependent
  drivable section that follows.
* **Road-name / bbox audit, 500 `mp0` tiles:** 147,231 segment → road-id
  links; 98.0% of polylines fit the `eeu.rd` bbox exactly, 100% within
  0.05°.
* **Against the real firmware (source project):** the same logic
  reproduces the unit's own segment set for a map window (35,540 / 35,540
  segments, 443 parcels). Emulator runs: `verify_seg.py --check --n 50`
  178 checks, 0 diffs; `verify_node.py --check` 300 checks, 0 diffs.
  Cited as provenance; not reproducible from this repository alone.
* **Numba path:** `parcel_fast` produces the same polylines and nodes as
  `parcel_reader` (16,571 tiles across all layers) and the same turn bans
  (3,000 tiles).

## 8. Open questions

* `sDepth` / `lDepth` and `nodeinfo3` semantics (`sRank` / `lRank` is the top layer, see section 3).
* The low bits of shape bounds; the exact semantics of `nameinfo`.

## 9. Reproduce

```bash
# fixture only
py test_parcel_reader.py

# a real disc: sample all five layers
py test_parcel_reader.py --map "D:\\path\\EEUZ.MP0" --catalog-offset 0x26cf63
py test_parcel_reader.py --map "D:\\path\\EEUZ.MG4" --catalog-offset 0x156f6

# one tile, sections and polylines
py research/parcel_reader.py --file "D:\\path\\EEUZ.MP0" --index 170360 \
    --catalog-offset 0x26cf63 --sections --polylines
```

Catalog offsets on the reference disc: `eeuz.mp0` `0x26cf63`, `eeuz.mg1`
`0x0cd9f3`, `eeuz.mg2` `0x06edfa`, `eeuz.mg3` `0x036e0b`, `eeuz.mg4`
`0x0156f6`.
