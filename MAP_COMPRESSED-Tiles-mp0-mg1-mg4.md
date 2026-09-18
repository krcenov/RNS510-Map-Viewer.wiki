# Map Rendering Tiles — `eeuz.mp0`, `.mg1`–`.mg4`

**Status: ✅ Mostly cracked** · MAP_COMPRESSED

The actual map-rendering tile layers. `mp0` = most detailed/primary,
`mg1`→`mg4` = progressively generalized for lower zoom levels (plausible
by size/naming, not formally proven). Sizes on the reference disc:

| File | Size | Tiles (geo-indexed) |
|---|---|---|
| `eeuz.mp0` | 2.14 GB | 194,650 / 194,705 (99.97%) |
| `eeuz.mg1` | 240 MB | 63,970 / 63,996 (99.96%) |
| `eeuz.mg2` | 113 MB | 34,200 / 34,209 (99.97%) |
| `eeuz.mg3` | 46 MB | 16,495 / 16,503 (99.95%) |
| `eeuz.mg4` | 16.5 MB | 6,106 / 6,110 (99.93%) |

For the shared container/directory format (how to find and decompress a
tile), see [MAP_COMPRESSED Container Format](MAP_COMPRESSED-Container-Format).
For what's *inside* a decompressed tile — the coordinate geometry and the
point-connectivity topology table — see
[Tile Geometry and Topology](Tile-Geometry-and-Topology), which applies
identically across `mp0`/`mg1`–`mg4`.

## The map viewer

`rns510_map_viewer.py` pools these 5 layers together for live rendering,
with per-layer visibility checkboxes and a "Draw connected roads" mode
built on the topology resolver — see
[Map Viewer Tool](Map-Viewer-Tool) and the README's §10 changelog for the
full feature history.
