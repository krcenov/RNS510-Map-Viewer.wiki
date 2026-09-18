# Map Viewer Tool

`rns510_map_viewer.py` is a read-only Tkinter GUI that renders the real
map disc directly, built specifically to validate and debug the file
format findings documented elsewhere in this wiki — not a production
navigation UI.

Run with `py rns510_map_viewer.py`.

## What it does

- Pools all 5 rendering layers ([`eeuz.mp0`, `.mg1`–`.mg4`](MAP_COMPRESSED-Tiles-mp0-mg1-mg4))
  together, with per-layer visibility checkboxes.
- Renders every decoded point as a dot, with an optional "Draw connected
  roads" mode built on
  [the topology/adjacency resolver](Tile-Geometry-and-Topology#node-id--coordinate-mapping--cracked-the-shared-link-id-mechanism).
- **Click-to-identify**: right-click any rendered point or connected-road
  edge to see exactly which layer/tile/feature/point it is — the tool
  used to find and report several real bugs in the topology resolver
  (ground-truth connectivity data, false-edge reports).
- A simulated Address Entry screen (Country → City → Street, live
  per-letter narrowing) built on
  [`eeu.ctr`](eeu-ctr-Country-Table)/[`eeu.cty`](eeu-cty-and-Place-Search)/
  the [road name-search catalog](Name-Search-Catalog-rt-rl-prl), modeled
  on the real unit's own on-screen keyboard.
- Discrete, real-hardware-style zoom levels (500km down to 25m) and
  bezel/hardware-button chrome matching the physical unit's layout.

## Architecture

`MapData` (all data/decode logic, no GUI — directly exercised by
`test_map_viewer.py`) + `App` (the Tkinter GUI shell). Rendering is a
single Pillow-rasterized bitmap per redraw (`PIL.Image`/`ImageDraw`,
shown via one `canvas.create_image()`), not one Tkinter canvas item per
point/edge — the earlier per-item approach didn't scale past a few
thousand points.

## Full changelog

This tool has gone through many iterations (v1 → v18+), each one
documented with real before/after numbers, root-caused bugs, and
validation evidence. See the main README's **§10 "Map viewer
(visualization/validation tool)"** section for the complete history.
