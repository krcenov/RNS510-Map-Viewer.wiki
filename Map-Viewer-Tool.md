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
  (ground-truth connectivity data, false-edge reports). A point pick also
  now shows **"nearby streets"** — the real street names from the
  nearest [`eeu.iof`](eeu-iof-Parallel-Road-Array) "anchor" record's own
  `eeu.il`-based list, if one exists within ~3.3km of the click. A real
  **POI icon** is checked first of all — a click on one shows its real
  name and category in the status bar.
- A simulated Address Entry screen (Country → City → Street, live
  per-letter narrowing) built on
  [`eeu.ctr`](eeu-ctr-Country-Table)/[`eeu.cty`](eeu-cty-and-Place-Search)/
  the [road name-search catalog](Name-Search-Catalog-rt-rl-prl), modeled
  on the real unit's own on-screen keyboard.
- Discrete, real-hardware-style zoom levels (500km down to 25m) and
  bezel/hardware-button chrome matching the physical unit's layout.
- **Real POIs** from [`EDB/POI/POI.DB3`](Disc-Root-Build-Script) — 4.73M
  real points of interest, gas stations to airports, unlocked by
  cracking the database's own `Coordinate` field. Zoom-gated by each
  category's own real, disc-designed `MapZoomLevel` (airports visible
  from far away, "downtown area" markers only up close), toggleable with
  a "Show POIs" checkbox, and drawn with the disc's own real category
  icons (gas pump, airplane, pharmacy cross, ...) — not plain dots. The
  same unified search box that already finds roads/cities also searches
  real POI names (tagged `[POI]`, showing the real category).

## Architecture

`MapData` (all data/decode logic, no GUI — directly exercised by
`test_map_viewer.py`) + `App` (the Tkinter GUI shell). Rendering is a
single Pillow-rasterized bitmap per redraw (`PIL.Image`/`ImageDraw`,
shown via one `canvas.create_image()`), not one Tkinter canvas item per
point/edge — the earlier per-item approach didn't scale past a few
thousand points.

## Full changelog

This tool has gone through many iterations (v1 → v23+), each one
documented with real before/after numbers, root-caused bugs, and
validation evidence. See the main README's **§10 "Map viewer
(visualization/validation tool)"** section for the complete history.

**Latest ("v22 → v23")**: POI search — completes the POI feature arc
(crack → display → icons → click-to-identify → search). The same
unified search box that already merges road + city results now also
searches real POI names, via a new `poi_db_reader.search_pois()` (a
plain case-insensitive linear scan over a precomputed uppercase name
list, ~0.20s per search — fine for an explicit "press Enter" search
that already runs in a background task). `SearchHit` gained a `"poi"`
kind and a proper breadcrumb branch (previously any non-city hit fell
through to a hardcoded `"ROAD"` label, which would have mislabeled a
POI). Verified end to end with a real running-app test: searching
`"MCDONALD"` returns real POI hits alongside road/city results;
selecting one and jumping lands exactly on its real coordinates, with
the breadcrumb correctly reading `RESTAURANTS | POI | MCDONALD'S`.

**Also this session ("v21 → v22")**: POI click-to-identify — the natural next gap
once real icons landed ("v20 → v21"): clicking one did nothing. A real
POI icon is now checked FIRST in the click-to-identify flow (wider pick
radius than a road dot, matching a real 34×39 icon's on-screen size),
searching the EXACT set the last redraw actually drew after decluttering
— so a click can only ever hit something visible — and shows the real
name/category in the status bar. Verified with real running-app tests:
a click on a real rendered POI reports its name/category correctly
(including `"(unnamed)"` for the many real POIs with no `Name`), and a
click in genuinely empty space correctly falls through with no false
positive.

**Also this session ("v20 → v21")**: real POI category icons, not plain dots.
`POI.DB3`'s own icon schema — `PoiPartition.Icon_ID` →
`Image_BaseAttributes` → `Image_ImageBlob_Relation` →
`ImageBlob.ImageData` — turned out to be real, standard 34×39 PNG files
the whole way through (confirmed via PNG magic bytes), with every
category name matching its own linked image's real name (`"gas
station"` → an image named `"gas station"`). Visually confirmed real,
recognizable icons (gas pump, airplane, pharmacy cross) by decoding and
inspecting them directly. Pasted into the same rasterized bitmap as
road dots (~0.0056ms/paste — a whole-EEU 500km-span redraw with POIs on
still takes only 0.150s). **A real clutter bug found and fixed on the
actual ISO**: a dense real area (central Sofia) first rendered as an
unreadable wall of overlapping icons — confirmed by inspecting a real
screenshot, not assumed — fixed with a grid-occupancy declutter (52px
cells) that caps rendered density regardless of true POI count;
re-rendered and visually confirmed the fix produces genuinely readable
icons.

**Also this session ("v19 → v20")**: real POI display, unlocked by cracking
`POI.DB3`'s own `Coordinate` field the same session (a 64-bit Morton/
Z-order code). All 4,733,183 real POIs are extracted + decoded in the
background (~8.6s total, never blocks opening the disc) and filtered
per-viewport with the disc's own real `MapZoomLevel` visibility design
— confirmed directly: a Sofia-area query returns a sensible real
category mix (826 restaurants, 811 ATMs, 95 gas stations, ...) at a
close zoom, correctly dropping to only long-range categories (airports,
etc.) at a continent-wide zoom. Markers rasterize into the same bitmap
as road dots (a wide-but-in-range viewport can cover 100k+ POIs,
confirmed at 185,520 — individual canvas items at that count would risk
the exact freeze "v17 → v18" already fixed for roads); only labels are
real canvas items, capped like city labels already are. Verified with a
real running-app test: rendered pixels match the POI marker color
exactly, and drop to zero after unchecking "Show POIs".

**Also this session ("v18 → v19")**: 2 real, measured performance
fixes. Road-name matching was being fully re-run over the entire pooled
feature set on every single pan/zoom, even for tiles already matched by
an earlier, overlapping load — now cached per `(tile_id, tol_m)`
(`MapData.name_caches`), 293x faster on a real repeat-view test.
`App._to_canvas()` was re-querying Tk for the canvas size on every
single point/vertex it projects — now cached once per redraw. Both
verified against the real ISO with before/after correctness checks
(byte-identical results vs. ground truth), not just "didn't crash".

## A real, severe bug found and fixed ("v24 → v25"): every app close leaked its entire temp workdir

`MapData` extracts a working copy of the ISO's own files (all 5 layers,
`eeu.cty`, `POI.DB3`, a search index) into a real `tempfile.mkdtemp()`
directory per open — often 500MB-3GB+. `MapData.close()` deletes it
correctly, but was previously only ever called when replacing an
already-open ISO with a different one — never on normal app shutdown
(no `WM_DELETE_WINDOW` handler existed). Closing the app via its window
X button silently leaked the entire workdir, every session. Confirmed
directly against a real system: **56 leaked directories, 146GB total**,
deleted after confirming no viewer instance was running. Fixed with a
real close handler (`App.on_close()`, wired via `root.protocol
("WM_DELETE_WINDOW", ...)`) that closes `self.data` before the window
exits.

## "Show tile boundaries" checkbox ("v25 → v26"), user-requested

Prompted directly by [the real cross-tile adjacency
gap](Tile-Geometry-and-Topology#known-remaining-gaps) found this
session — a user-reported road connection crossed from one `mg4` tile
into a completely different one, a class of gap the adjacency resolver
has no mechanism for at all. `MapData.active_tile_bboxes()` computes
each currently-pooled tile's own bounding box from its already-decoded
points (no extra disk I/O, no real per-tile grid bbox stored on-disc
for these layers). Sanity-checked directly against the real cross-tile
report: the 2 reported tiles' computed boxes meet almost exactly at
the reported point's own coordinate. Draws each box as a thin outline
rectangle, rasterized into the same single image as every other
overlay (never individual canvas items — a wide viewport can pool
1,000+ tiles). Makes it easy to visually spot a dead-end point sitting
right on a tile edge — a strong hint it's a candidate cross-tile
connection worth reporting. OFF by default.

## "Hide decode garbage" checkbox REMOVED ("v26 → v27"), user-requested

User request (verbatim): *"remove the hide decode garbage mechanism, i
keep it always off because it doesnt help"* — consistent with the
checkbox's own history: real-ISO testing had already found the
underlying oscillation filter net NEGATIVE for real dense-urban
rendering (a real Sofia sample lost 6 whole named roads and badly
truncated 13 more while removing only 5.74% of raw points), which is
why it defaulted to unchecked before this removal. The checkbox and
its handler are gone entirely — nothing in the running app can
re-enable the filter anymore. `MapData.trim_oscillation`/`set_trim_
oscillation()` remain as a programmatic-only API (still exercised by
`test_map_viewer.py` against the real ISO); `decode_features()`'s own
detector also still exists in `research/map_compressed_reader.py` for
research use. Only the UI surface is gone.

## Real bug fixed ("v27 → v28"): `max_edge_m=200` was wrongly dropping real `mg4`/`mg3` edges

User-reported ("missing points", then correctly "these 2 must be
connected"): a real `mg4` edge 1,518m long (a genuine divided-road
carriageway transition) was being silently dropped by [the adjacency
resolver's](Tile-Geometry-and-Topology#per-edge-false-positive-filter)
own `max_edge_m=200` default — calibrated only against dense `mg2`/
`mp0` ground truth, never validated against the coarser `mg4`/`mg3`
layers where long real edges are normal. Auditing one feature found 28
real edges dropped this way. Fixed with a new `MAX_EDGE_M_BY_LAYER`
dict (`mg4`/`mg3`: 5,000m; others unchanged at 200m), passed at both
of `MapData`'s own call sites. Verified with a live redraw test:
rendered connected-roads line pixels increased at 2 zoom levels
(667→1,183, 1,055→1,460) — more real edges now drawn.

## "Highlight junctions" checkbox ("v28 → v29")

Recolors a point whose resolved adjacency degree (from the same graph
"Draw connected roads" already resolves) is ≥3 — medium blue for a
3-4-way junction, deep purple for a genuine 5+-way one — so a real
intersection is visible at a glance instead of only inferrable from
where lines happen to converge. Purely additive: only ever recolors a
dot that would already be drawn, on the exact same found+high-confidence
features connected-roads mode already gates on.

## "Load last ISO" button and persistence ("v29 → v30")

The last successfully-opened ISO path is now saved to a small per-machine
`viewer_config.json` (gitignored) and offered back via a one-click "Load
last ISO" button next to the ISO status label, plus a matching File menu
entry — skips the file-picker dialog on every subsequent launch. Verified
with a full round trip through the real background-load flow: a fresh
`App` instance reads the saved path at startup, the button is enabled,
and clicking it successfully reopens the real ISO.

## "Highlight unresolved topology" checkbox ("v30 → v31")

Prompted by a user right-clicking a real point that rendered as an
ordinary dot with no way to tell it apart from one with real resolved
connectivity. Recolors every point of a feature whose adjacency
genuinely couldn't be resolved (`"found": False` or `"confidence":
"low"`, see [Tile Geometry and Topology](Tile-Geometry-and-Topology#finding-the-table--mostly-solved))
in neutral gray. OFF by default (diagnostic aid, not a normal viewing
mode) — verified against the real point that prompted it.

## "Draw cross-tile connections" checkbox ("v31 → v32")

Surfaces [`resolve_cross_tile_adjacency()`'s](Tile-Geometry-and-Topology#known-remaining-gaps)
real, validated mutual-nearest-neighbor matches as orange connecting
lines across tile boundaries, computed fresh each redraw from whatever
tiles are currently pooled. OFF by default. Verified end-to-end against
the real ISO: reconstructed the exact data the redraw code path builds
for the module's own human-verified cross-tile example (`mg4` tile
2384↔2385) and confirmed it recovers the known match plus two further
ones in the same tile pair.
