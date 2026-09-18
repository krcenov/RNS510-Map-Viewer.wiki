# `eeu.iof` — Parallel Road Array

**Status: 🟡 Partially cracked** · 52.8 MB · NOT_COMPRESSED

A fixed per-record array parallel to `eeu.rd` — same 94-byte header, then
one 6-byte record per road record, in the same order.

## Layout

- Same 94-byte header.
- Fixed **6-byte records**, exactly the same count as `eeu.rd`
  (`(filesize - 94) / 6` matches `eeu.rd`'s own record count).
- Structure: `[00 00 00 00][1 byte, varies 0–~18][0x80 constant]`.
  - The 4 leading zero bytes are contiguous at offset 0 (a later session
    corrected an earlier sketch that had them bookending a byte at offset
    2).
  - The varying byte sits at **offset 4**.
  - Byte 5 is a constant `0x80`.

## What's unresolved

The semantics of the varying byte (offset 4, range 0–~18) are unknown. A
cross-check against the topology-table tag's field-count complexity (see
[Tile Geometry and Topology](Tile-Geometry-and-Topology)) found no clean
correlation — but that check only covered 15 samples from one tile, so
it's weak evidence either way, not a real refutation.

## Reader code

No dedicated module yet — decode with the layout above directly
(`struct.unpack_from("<IB B", raw, offset)`-style, 6 bytes per record
after the 94-byte header).
