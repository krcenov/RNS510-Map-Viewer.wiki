# `db_vid_get_pcl_id_V000`

Part of [Firmware Reversing](Firmware-Reversing).

- **String location**: file offset `0x9f87bc` (plain debug-string scan,
  not the symbol table)
- **Status**: ⚪ Name only — no code address found
- **Also known as**: `fp_db_vid_get_pcl_id` (a related debug string)

"vid" = virtual id (this project's own `vnodeID` naming), "pcl" =
parcel. The other half of the "which tile do I even need to open" step
alongside [`db_vid_get_map_id_V000`](Firmware-Fn-db-vid-get-map-id) —
given a virtual node id, resolves which PARCEL (tile) contains it.

## Why there's no address

Same confirmed structural reason as
[`db_vid_get_map_id_V000`](Firmware-Fn-db-vid-get-map-id) — see that
page and [Firmware Reversing](Firmware-Reversing) for the full
writeup. Zero matches from either the `lis`/`addi` cross-reference scan
or a whole-file literal-pointer scan; most likely a DWARF-`.debug_str`-
style string never referenced by executing code.
