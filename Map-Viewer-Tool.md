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
  name and category in the status bar (with a firmware image the status
  bar is replaced by the firmware map bar; a left click on a POI then
  opens the firmware's POI options screen instead, see below).
- **On-screen menus from the firmware**: NAV, MAP, TRAFFIC and SETUP open
  the head unit's own screens with its own English texts — see
  [On-screen menus](#on-screen-menus-nav-map-traffic-setup) below.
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
- **Real Sirius TravelLink POIs** (gas stations, from a separate NAR
  firmware disc's own `SIRIUS.DB3`), with real per-channel icons
  decoded from the `.DDB` channel-art cache — see
  [Sirius TravelLink and North America Discs](Sirius-TravelLink-and-North-America-Discs)
  for the full format crack this feature is built on.

- **Live firmware screen-shape reading**: `File > Open Firmware ISO
  (real screen shape)...` reads a real firmware ISO's own `FHDD6.FLI`
  and reshapes the canvas to the unit's own real aspect ratio
  (letterboxed/pillarboxed) — nothing hardcoded. See "v40 → v41" below.

## Architecture

`MapData` (all data/decode logic, no GUI — directly exercised by
`test_map_viewer.py`) + `App` (the Tkinter GUI shell). Rendering is a
single Pillow-rasterized bitmap per redraw (`PIL.Image`/`ImageDraw`,
shown via one `canvas.create_image()`), not one Tkinter canvas item per
point/edge — the earlier per-item approach didn't scale past a few
thousand points.

## Full changelog

This tool has gone through many iterations (v1 → v42, as of this
page), each one documented with real before/after numbers, root-caused
bugs, and validation evidence. `README.md`'s own **§10 "Map viewer
(visualization/validation tool)"** section is the original, even more
detailed source this page condenses.

**("v22 → v23")**: POI search — completes the POI feature arc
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

## "Show tile boundaries" checkbox ("v25 → v26"), user-requested — REMOVED a later session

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

**REMOVED, a later session** (user's explicit request, alongside 3
other debug checkboxes — see "Highlight unresolved topology"/"Draw
cross-tile connections" below, both also removed the same request):
the checkbox, its handler, and `active_tile_bboxes()`'s own rendering
use are gone from the UI. Same "API survives, UI surface doesn't"
pattern as "Hide decode garbage" above.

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

## A 2nd false-edge bug ("v28 → v29"): the loosened `mg3` cap above let a sentinel-value bug finally surface

Widening `mg3`'s edge cap to 5,000m (previous entry) let a different,
pre-existing bug through: `_shared_value_edges()` (`research/
map_compressed_reader.py`) never excluded the literal topology value
`0` as a "not a real link id" sentinel — 5 earlier false edges (all
`mg1`/`mg2`, 200m cap) happened to be masked by the tight distance cap
alone, never by this exclusion actually existing. User right-clicked a
real `mg3` edge (tile 9237, points 61↔227, 4,555.3m apart, sharing only
value `0`) that the loose cap no longer caught. **Fixed at the
source**: `0` is now excluded outright as a candidate link id, not
relied on the distance cap to catch its symptoms. Re-validated: both
human ground-truth tiles unchanged (`mg2` 20597 16/16, `mp0` 91124
16/18), all 5 original false edges still excluded, this case now
excluded too — by never being proposed as a candidate at all.

## The viewer stops extracting files to disk — reads directly from the ISO instead ("v29 → v32", 3 sessions)

A 3-step arc, each step widening what's read directly out of the
6.48GB `.ISO` instead of being copied to a temp workdir first:

- **"v29 → v30"**: the `MAP_COMPRESSED` tile layers (`mp0`/`mg1`-`mg4`).
  `pycdlib.get_file_byte_extents()` exposes a file's absolute byte
  range(s) inside the ISO; every file checked on this disc family
  (including `mp0` at 2.14GB) is a single contiguous extent, so a tile
  decompresses by seeking straight into the ISO — byte-identical to
  reading an extracted copy (verified both at the raw-reader level and
  end-to-end: identical geo-index tile counts for every layer, the
  `mg2` 20597 ground-truth tile still resolves `shift=1`/`"high"`).
  `load_heavy_layer()`'s ~2.14GB `mp0` copy step is gone entirely; only
  its (unchanged) geo-index build remains. The road *editor*
  (`rns510_gui.py`) is unaffected — editing needs a real mutable local
  copy, so its extract-then-edit flow is unchanged.
- **"v30 → v31"**: `eeu.cty`, `eeu.rd`/`.il`/`.iof`, and
  `eeu.ctr`/`eeuz.rt` (the address-entry panel's own files) — each
  reader module gained its own small, dependency-free `_open()` (same
  duck-typing pattern, deliberately not centralized). `rns510_core.
  MapProject` gained a `read_only=True` flag that resolves files as
  ISO refs and refuses every edit/save call with a clear error.
  Verified: after a full load, `workdir` contains **zero files** —
  search, topology, and country-list loading all still work.
- **"v31 → v32"**: `POI.DB3` too — the last extracted file. `sqlite3`
  can't seek a byte-window inside a bigger file, but Python 3.11+'s
  `sqlite3.Connection.deserialize()` loads a database straight from an
  in-memory buffer. Verified end-to-end: read 5.0s, `deserialize()`
  1.65s, decoded the same 4,733,183 real POIs and 61 icons as always,
  `workdir` confirmed empty afterward. Real, accepted trade-off
  (confirmed with the user before implementing): `POI.DB3`'s ~1.1GB
  stays resident in memory for the life of the connection instead of
  on disk. With this, the entire map viewer reads every file directly
  from the ISO; only the road editor still extracts anything.

## `tile_ids_in_bbox()` gains 2 more real tests, then one of them is reverted ("v32 → v37", 5 sessions)

- **"v32 → v33"**: `tile_ids_in_bbox()` (decides which tiles to pool
  for the current viewport, called on every pan/zoom) used to test
  only a tile's single geo-index ANCHOR point against the query
  rectangle — a tile whose anchor sat just outside the viewport but
  whose real content still extended into it could be silently skipped.
  Now unions that with a 2nd test: does the tile's own real content
  bbox OVERLAP the query rectangle (a strict superset of the anchor
  test wherever both exist, so this can only ADD tiles, never drop
  any) — confirmed: the same small query that returned 1 tile via
  anchor-only returned 4 via the union. Built as 2 new background
  tasks (`FAST_LAYERS` right after `load()`; `mp0`'s as a tail step of
  the existing heavy-layer load, deliberately AFTER `mp0_ready`, since
  `build_bbox_index()` takes minutes vs. `build_geo_index()`'s tens of
  seconds) — a missing/incomplete bbox index for any layer just falls
  back to anchor-only, never an error.
- **"v33 → v34"**: a 3RD test — a tile's native, no-decompression geo-
  hint (a single coordinate bound, axis-ambiguous by construction,
  read straight out of the pre-table region with no tile decompression
  at all) — for fast partial coverage while the real bbox index is
  still building. Same "only ever adds tiles" philosophy. Built
  synchronously for `FAST_LAYERS` inside `load()` itself (2.7s
  combined, cheap enough not to need a background task).
- **"v34 → v35"**: `mp0_ready` reordered to wait on the (much faster)
  native hint scan instead of the original `build_geo_index()` — street
  -level detail usable in ~8s instead of 35-55s+. Timed stage by stage
  on the real 194,705-tile file: native hints finish at 7.8s (53.7%
  coverage, `mp0_ready` now flips here); `build_geo_index()` completes
  at 158.9s, `build_bbox_index()` at 613.2s, both now pure background
  enhancements.
- **"v36 → v37": REVERTED, a real user-reported performance
  regression, honestly measured and walked back.** User report: tile
  search hung a long time on a first search at a new location. Root
  cause, measured directly: the native-hint test (either-axis, by
  construction) inflated pooled tile counts **4.5-10x** over
  anchor-only at a realistic viewport (`mg1` 41→203, `mg2` 23→109,
  `mg3` 13→54, `mg4` 6→24) — confirmed structural across box sizes
  from ~170m to ~21km, not a large-viewport edge case. Every extra
  tile costs a real `decode_tile()` call — this was the reported
  slowdown, directly. **Reverted, not patched**: back to the 2-test
  union (anchor + bbox); `mp0_ready` back to waiting on
  `build_geo_index()` (flipping it after only the hint scan would
  leave `mp0` "ready" but functionally near-empty for the ~150s gap
  until the real geo-index finishes — worse than honestly still
  loading). `scan_native_geo_hints()` itself is unchanged and still
  built (cheap, ~4.35s) for possible future use — it was specifically
  its use as a blind either-axis viewport filter that didn't hold up
  at real scale.

## A 3rd and 4th false edge found and fixed ("v35 → v36", "v37 → v38")

- **"v35 → v36"**: a contaminated 3-point clique, not a sentinel value
  this time. Same tile as the prior 2 false-edge fixes (`mg3` 9237):
  user-reported points 60↔211, 4,215.8m apart, sharing non-zero
  link-id value 11 with a 3rd point, 213 — but only the (211, 213)
  pair is real (23.4m apart); both (60, 211) and (60, 213) are false,
  all under `mg3`'s loose 5000m cap so the distance filter didn't
  catch it either. `_shared_value_edges()` used to treat any clique of
  size ≤`max_group` as fully connected (every pair an edge) — wrong
  when an unrelated point just happens to also carry that value.
  **Fixed**: for cliques of size >2, keep only pairs within `max(200m,
  5× the clique's own shortest pairwise distance)`, instead of
  accepting every pair uncritically. Re-validated: both ground-truth
  tiles unchanged, all 6 previously-confirmed false edges still
  excluded, this case excluded too, AND the real sibling edge (211,
  213) confirmed to survive.
- **"v37 → v38"**: a plain 2-point value collision (shared link-id
  value 100, no 3rd point, well under `mg4`'s 5000m cap) — user-
  reported points 98 ("OKOLOVRASTEN PAT", Bulgarian for "Ring Road")
  ↔126, 772.8m apart. Gap alone isn't a safe signal (real validated
  edges reach a gap of 21), but cross-referencing gap AGAINST distance
  reveals a clean split that never overlaps in real data: large-gap
  real edges always have small distance, large-distance real edges
  always have tiny gap. This false edge is the one combination that
  never occurs for real (gap ratio 0.168, distance 772.8m, both
  large). **Fixed**: a new conjunctive filter — drop an edge only when
  BOTH its gap ratio exceeds 0.10 AND its distance exceeds 200m — so a
  short high-gap edge or a long low-gap edge each survive untouched.
  Re-validated: both ground-truth tiles unchanged, all 7 previously-
  confirmed false edges still excluded, this case excluded too, and
  the real 1,518m interleaved-parallel-chains edge confirmed to
  survive.

## A 2nd, independent POI layer: real Sirius TravelLink data ("v38 → v40")

- **"v38 → v39"**: a byproduct of the firmware-side investigation (see
  [Sirius TravelLink and North America Discs](Sirius-TravelLink-and-North-America-Discs))
  — a real, 158,088-POI Sirius TravelLink database from a factory SWL
  disc, sharing enough of `POI.DB3`'s own schema that
  `poi_db_reader.load_poi_cache()`/`load_poi_partitions()` work against
  it completely UNCHANGED. New: `File > Load Sirius POIs...` (a plain
  file picker — `SIRIUS.DB3` is a standalone SQLite file, no
  extraction involved), a `Show Sirius POIs` checkbox, its own
  declutter grid (independent of the regular-POI one). Appended into
  the same `rendered_pois` list regular POIs use, so click-to-identify
  picks them up with zero extra code. Verified: the real Northern-
  California gas-station POIs (`"BLOXHAMS SHELL"`, `"CHEVRON"`,
  `"UNION 76"`) decode and render correctly.
- **"v39 → v40"**, immediate follow-up: real per-category icons for
  Sirius POIs too, not plain dots — `load_poi_icons()` works UNCHANGED
  against `SIRIUS.DB3` since the same `Image_BaseAttributes`/
  `ImageBlob_BaseAttributes` tables exist in its schema. Visually
  confirmed: partition 1 ("Fuel Station") decodes to a real, clean gas
  -pump icon. `App._get_sirius_poi_icon()` (identical shape to the
  regular-POI version), falls back to the plain teal dot only if a
  partition has no resolvable icon.

## The canvas matches the real firmware's own screen shape — read live, nothing hardcoded ("v40 → v41")

Investigated what's recoverable from `FHDD6.FLI`'s own Java UI code —
123 real embedded ZIP/JAR headers and several PNG/GIF-tagged byte
regions exist, but none panned out as directly usable "menu look"
assets. **A real overclaim caught and corrected, user-pushed ("why
not")**: an early pass claimed "156 entries, confirmed via a real,
parseable Central Directory" — wrong, trusted too quickly. A real
sequential walk (not just the EOCD's own summary fields) found only 1
entry genuinely self-consistent; only 4 real `PK\x01\x02` markers
exist in a 30,000-byte window near the EOCD, nowhere near 156 — this
archive is fragmentary, not a complete JAR (and even an intact one
would only yield more compiled bytecode, never image/layout data).
The 3 PNG hits are false positives (no valid `IEND`); the GIF-tagged
regions have a real header and palette but an invalid block marker
right after — some proprietary format borrowing GIF's header
convention, not real GIF data; PIL correctly refuses it.

**What WAS solidly recoverable and is now implemented: the real
screen resolution, 800×480**, confirmed 2 independent ways here (a
real `java.awt.Rectangle`-shaped widget-bounds string, and 11 of the
GIF-tagged regions' own palette dimensions agreeing) — a 3rd and 4th
independent confirmation came later, see
[Theft Protection](Theft-Protection-and-the-CAN-Gateway) and
[SWL Disc: Boot Chain and Build System](SWL-Disc-Boot-Chain-and-Build-System).
New, fully dynamic, nothing hardcoded: `rns510_iso.find_file()` walks
a real disc's own directory tree for a filename pattern (necessary
since EU vs. North-America discs genuinely differ in folder layout —
see [Sirius TravelLink and North America Discs](Sirius-TravelLink-and-North-America-Discs));
`swl_5238_reader.find_screen_resolution()` scans raw `FHDD6.FLI` bytes
for every widget-bounds string and returns the most common
`(width, height)` pair (a real `Counter`, correctly ignoring a
non-full-screen 100×50 logo widget found the same way); `File > Open
Firmware ISO (real screen shape)...` runs both in a background task
and reshapes the canvas (letterboxed/pillarboxed, live on resize).
Tested against all 3 real firmware ISOs on hand: 2 resolve to exactly
`(800, 480)`; the 3rd (the newest, largest NAR build) returns `None` —
a real, honest per-build limitation (that build's compiled UI code
just doesn't contain the resolution-revealing string), not a bug.

**A real, still-open splash-screen lead followed further, same
session**: `H_PQEE.FRG`'s per-variant "remainder" region (past the
shared BSP stream, see [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding))
is 772,577 bytes; `800×480×2` (RGB555) = 768,000 — a promisingly
close match to the real leftover 4,577 bytes (already known to hold a
real VW part number/`"RNS-MID"` text). Rendered as raw 800×480 BGR555
(the same convention validated for the Sirius `.DDB` format): a clean,
regularly-repeating textured/banded image, NOT random noise, but not
recognizable either. FFT autocorrelation found a broad periodicity
plateau near 700-742px, not one sharp value. Checked for zlib
compression directly — zero real zlib headers anywhere in the
remainder. **3 more real attempts, made DEFINITIVE**: no plausible
width/height header field in the first 64 bytes; `RGB565` at 4
candidate widths produced the same banding, just a different hue
(ruling out "right structure, wrong color format"); **the decisive
test** — swept EVERY candidate width from 100 to 1600px and measured
real row-to-row similarity (a standard, width-agnostic raw-image-
forensics technique) — a true fixed-stride image shows one sharp
minimum at its real width; **this data shows none** (the best 20
candidates differ by under 2% from each other). **This rules out
"raw, fixed-stride, 2-bytes-per-pixel bitmap, at ANY width" as a
category**, not just the specific widths/formats already tried — a
materially stronger negative result. Whatever this data is, it needs
either a fundamentally different structural hypothesis or independent
ground truth (a real photo of an actual unit's boot screen), not
further blind guessing.

## 2 separate search boxes — "Address" and "POI" ("v41 → v42")

The single search box (road+city+POI all at once,
`MapData.search_combined()`) is replaced in the UI by 2 separate
boxes, each with its own Entry + Search button, stacked (`Address:`
above `POI:`), sharing ONE results list below. New `MapData` methods,
`search_address()` (roads+cities) and `search_all_pois()` (regular
POIs + Sirius POIs together) — factored out of `search_combined()`'s
own logic, left completely UNCHANGED (`test_map_viewer.py`'s existing
tests still call it directly). `SearchHit` gains a 4th real `kind`,
`"sirius"` (renders `[Sirius]` instead of `[POI]`). Verified directly:
`search_address("SOFIA")` returns 20 real hits; `search_all_
pois("MCDONALD")` returns real `POI.DB3` matches; a loaded Sirius
database searched for `"CHEVRON"` returns 5,682 real `[Sirius]`-tagged
hits. A window screenshot confirms the 2-row layout renders as
intended.

## Road search results now zoom to the real segment size, not a flat default

`SearchHit.jump_span_deg()` previously had a real branch for `"city"`
hits (scaled to roughly fit the city's own bounding box, clamped to
`[0.01, 2.0]` degrees) but `"road"` hits just fell through to the
caller's flat `DEFAULT_JUMP_SPAN_DEG` (0.3°, ~33km) regardless of
whether the matched road was a short residential street or a long
highway stretch — double-clicking ANY road result zoomed out to
roughly the same county-sized area.

A later session's crack of [`eeu.rd`](eeu-rd-Road-Routing-Graph)'s
`delta_long`/`delta_lat` (each matched segment's own real bounding-box
width/height, now exposed directly on `core.RoadRecord`) made a real
fix possible: `"road"` hits now get their own branch, mirroring the
city one — `span = max(delta_lon, delta_lat) * 2.0`, clamped to
`[0.01, default_span]`. Since the real median segment diagonal is only
~350m, almost every road search result now zooms in tight enough to
actually see the matched street (floor-clamped to 0.01°, ~1.1km); a
genuinely long route segment still gets a proportionally wider span,
up to the old flat default as a ceiling. Verified against real search
results from the reference disc (`core.MapProject.search("VIA")` and
others) — real named streets now produce ~0.01-0.012° spans instead of
the old flat 0.3° for every single one.

## Opening the same disc twice no longer re-pays the slow "Building geo-index..." cost

A still later session cracked the real on-disk structure behind the
slow `build_geo_index()`/`build_bbox_index()` progress messages — a
genuine k-d tree, found via `DBAL.OUT` disassembly (see
[MAP_COMPRESSED Container Format](MAP_COMPRESSED-Container-Format)'s
own "Geo-index prefix" section for the full crack) — but 2 real gaps
(the split coordinate's own numeric scale, and `kd_pdecend`/
`kd_rdecend` turning out to be a full rectangle-intersection range
query rather than a simple point descent) meant swapping it in as the
viewer's primary tile lookup right now would risk silently WRONG tile
resolution. Not worth the risk for a speed win.

Shipped instead: a real, safe fix for the actual user-visible
complaint. `build_geo_index()`/`build_bbox_index()` are unchanged;
`MapData` now has a persistent `geo_index_cache_dir` (next to the
script, NOT `self.workdir`, which is a fresh tempdir every run) and
both call sites go through new `build_geo_index_cached()`/
`build_bbox_index_cached()` wrappers — a pickle cache keyed by the
ISO's own identity (path + size + mtime) and the exact byte span being
indexed, written atomically (tmp file + rename) so a killed process
never leaves a corrupt cache entry. Re-opening the SAME disc a second
time skips the decode-every-tile cost entirely.

**Verified, not just implemented**: cached and freshly-built results
are bit-for-bit identical for both indexes. Real measured numbers
against the reference ISO: a full `MapData.load()` dropped from
**37.76s to 6.89s** on a second run; a single layer's `geo_index` alone
dropped from 1.30s to **0.010s (130x)** once cached.

## The "2 real gaps" above turned out to be a 4-byte reader bug — the k-d tree is now the primary bbox source

A still later session resolved both gaps the previous section declined
to risk: cross-referencing `eeu.mod`'s own schema (the disc's real data
dictionary, see [eeu.mod](eeu-mod-Database-Schema)) found a 4-byte
`maxPclId` field sitting between `mapHeader` and the k-d tree's own
node array that the existing reader had never skipped — a plain
off-by-4-bytes bug, not an external-schema wall, even though it
produced symptoms (disconnected nodes, implausible `edge` values) that
looked exactly like one. Fixing it makes a full tree traversal reach
100% of nodes and leaves on every layer tested, and `edge` turns out to
use the SAME `/100000`-degree convention as every other coordinate on
this disc — see [MAP_COMPRESSED Container Format](MAP_COMPRESSED-Container-Format)'s
"Geo-index prefix" section for the full validation numbers (median
~0.003-0.013° agreement against independently-decompressed content
boxes, a real point-lookup matching 200/200 self-consistency checks).

`MapData._build_layer_bbox_index()` now tries `mcr.
build_kdtree_bbox_index()` FIRST — a single structural tree traversal
with NO tile decompression at all — falling back to the previous
section's `build_bbox_index_cached()` only if the k-d tree can't be
parsed for that layer (e.g. `eeuz.fea`, a different table format
entirely) or comes back empty. **Verified end-to-end** against the
reference ISO: `load_bbox_indexes()` (all 4 `FAST_LAYERS`) now takes
**~2.1s total** with **100% tile coverage on every layer** (`mg4`
6,110/6,110, `mg3` 16,503/16,503, `mg2` 34,209/34,209, `mg1`
63,996/63,996 — previously 5,935-63,970, content-decode-dependent), and
the full test suite (`test_map_viewer.py`) run end-to-end against both
the old and new code produces identical results up through the point
where an unrelated, pre-existing test failure (a canvas-pixel ground-
truth check, confirmed present on the unmodified baseline too — not a
regression from this change) halts the script in both cases. `mp0` (the
heaviest layer, 194,705 tiles) also goes through the new path as part
of `load_heavy_layer()`'s own bbox-index step, reaching 194,705/194,705
(was 194,650/194,705) in under a second (previously up to several
minutes).

## Confirmed highways now render in their own color, using eeu.rd's newly-cracked `highway` bit

The connected-roads overlay previously colored every named road edge the
same way (`ROAD_COLOR_MAJOR`, gold) regardless of real importance — the
only signal available was `n_vertices` (a named run's point count), a
crude proxy the module's own docstring already flagged as such ("no
reliable road-class field exists"). Now that [`eeu.rd`](eeu-rd-Road-Routing-Graph)'s `roadInfo` byte
is fully cracked, a confirmed highway (bit 0 of that byte) gets its own
color (`HIGHWAY_COLOR`, a strong green) and a thicker line — a REAL
per-road signal, not a heuristic.

`research/road_naming.py`'s `RdCache` now also vectorizes the
`roadInfo` byte and exposes `highway_names()` — the set of real road
names with at least one highway-flagged record, built with the exact
same garbage-byte-clearing + `numpy.unique()` dedup technique
`distinct_names()` already used. `MapData.highway_names` builds and
caches this lazily (same policy as `street_name_index_global`), and the
edge-coloring code in `_redraw()` checks it before falling back to the
old name-length-based coloring.

**Deliberately NOT touched**: the per-vertex dot rendering. An earlier
session fixed every dot to a single, unambiguous `DOT_COLOR` (red) at
the user's own explicit request ("make the points red dots not gray
ones") — this is a separate rendering path (the connected-roads line
overlay, which already used multiple status colors) and doesn't revisit
that decision.

Verified end-to-end against the real ISO: 578,946/8,809,081 records
(6.57%) flagged, matching this project's own earlier-measured 5.9%
route-like-name baseline closely; real route-numbered names (`SS24`,
`K4309`, `L606.3`) correctly appear in `highway_names()`, an ordinary
street name (`MONGINEVRO`) does not.

## `eeu.iof` "nearby streets" lookup now fires on search-result jumps too, not just map clicks

`MapData.nearby_streets_for_point()` (the real [`eeu.iof`/`eeu.il`
"nearby street names"](eeu-iof-Parallel-Road-Array) anchor lookup) already
existed and was wired into the click-to-identify path
(`on_canvas_click()` -> `_append_nearby_streets_row()`) — but searching
for a road BY NAME and double-clicking the result to jump there
(`on_go_to_result()`) never triggered it, even though the exact same data
(`rd_cache`/`search_project`, already resident) is equally available at
that point. Wired it in for `"road"`-kind hits, right after `_jump_to()`
kicks off — the lookup only needs already-loaded in-memory arrays, so it
runs synchronously rather than racing `_jump_to()`'s own async `done()`
status-bar update.

(This investigation started from a still later session's firmware
disassembly of `eeu.iof`'s `type` byte — see that file's own wiki page —
which turned out NOT to need any UI change: the newly-cracked `type==1`
"provisional count, recomputed at runtime" case covers only 7 of 31,318
real anchors (0.02%), confirmed directly against the reference disc, far
too rare to justify special-casing. The actual gap found instead was this
missing search-path wiring, unrelated to the `type` byte itself.)

Verified end-to-end against the real ISO: searching `"MONGINEVRO"` and
jumping to one of its results resolves the real `eeu.iof` anchor
`"VITTORIO EMANUELE II"` 1.7km away, with its full real cross-street list
(`VIA ROMA`, `SP233`, `SS24`, `VIA GIUSEPPE GARIBALDI`, ...).

## Real bugs found and fixed along the way, beyond the version-by-version entries above

- **`_initial_scale()` outlier sensitivity.** A single decoded feature
  can legitimately be a long chain whose far end is a meaningful
  fraction of a degree away from the searched point. Letting one such
  outlier set the initial auto-fit zoom collapsed a real Tirana-area
  load to a near-country-wide scale, at which point far-away-but-
  genuinely-large cities (Bari, Ancona, Split — real Adriatic port
  cities, just hundreds of km away) out-ranked Tirana's own label.
  Fixed by clipping the auto-fit's bounding-box calculation to a
  generous multiple (2.5×) of the requested jump span — only affects
  the one-time initial zoom choice, not what gets drawn once framed.
- **A minority of `eeu.cty` records have an implausibly huge bounding
  box.** Found while tuning zoom-dependent city importance: a small
  number of records — so far only observed among postal-code-tagged
  sub-entries, e.g. `"185 45, PEIRAIAS"` (real Piraeus is a compact
  Athens-area port city) — have a bbox spanning tens of degrees (one
  observed case ~34 deg², most of the southern Aegean/Balkans for what
  should be one postal code's neighborhood), sitting right next to
  sibling entries for the SAME place with normal, tight boxes. Not a
  decode-offset bug (surrounding fields on the same record decode
  sanely, neighboring records at adjacent offsets are fine) — a
  genuine data-quality quirk in a minority of source records. Since
  "rank by bbox area" is this project's own established zoom-
  importance proxy (see [`eeu.cty`](eeu-cty-and-Place-Search)), an
  unfiltered ranking lets these degenerate records win every low-zoom
  label slot by sheer spurious size. Mitigated with an optional
  `max_area` cap on `CtyCache.query()` (the map viewer passes
  `CITY_MAX_AREA_DEG2 = 2.0`, comfortably above any genuine city/admin
  area observed — Timișoara's is ~0.1) — the reader itself still
  returns the raw, unfiltered records, a filtering consumer opts in.
- A related, subtler case: even with the above fix, a WIDE viewport
  can still rank a real (not degenerate) but much bigger surrounding
  admin area's box above the actual place at the view's center —
  observed directly: a rural municipality ("ZALL BASTAR") northeast of
  Tirana has a bbox that also legitimately covers central Tirana's
  coordinates. `App._ensure_center_city_included()` looks up whichever
  real `.cty` record most TIGHTLY contains the exact center point
  (smallest bbox among all containing records) and makes sure that one
  specifically is represented.
- **A corrupt fallback-path anchor near Iași**: on a real `mg3` tile,
  `find_tile_anchor()`'s `"bruteforce"` fallback path produced an
  outright corrupt anchor/feature thousands of km from the tile's true
  location. Defensively guarded (`MAX_FEATURE_DRIFT_DEG=3°`, drops any
  feature straying that far from its own tile's anchor) rather than
  root-caused — the underlying fallback path in
  `research/map_compressed_reader.py` could use tighter verification.
- **Long straight "spike" lines near Sofia, Bulgaria, root-caused and
  fixed at the source**: 2 decoded features oscillating 24-33km
  between two near-fixed latitude bands, well within the 3° drift
  guard above (so that guard alone didn't catch it). Root cause:
  `decode_features()` running a block's declared `point_count` past
  where its real geometry ends, into misread non-coordinate bytes.
  Fixed by calling `decode_features(raw, declen, trim_oscillation=True)`
  in `MapData.decode_tile()`, which removes both Sofia spikes cleanly.
- **A follow-up near Turin, Italy found the same oscillating-overrun
  signature slipping through the original single-cutoff fix in 2
  ways**: a 2nd cluster hiding inside what the old code reported as a
  "clean, kept" prefix, and a cluster the old code missed entirely
  because it only ever looked for the FIRST one. `decode_features()`'s
  detector and reassembly were redesigned (multi-cluster scan + split
  into surviving sub-features instead of truncating). Re-running the
  same jump-detection check that originally found the Sofia bug, over
  the same Turin-area viewport: single-step jumps >1km across all
  pooled features dropped from 551 to 399 (max jump 10.4km→8.1km,
  total "wasted" jump distance roughly halved) — a real, measured
  improvement, though not total elimination: one specific tile's
  corruption remains uncaught and is still visible among the
  remaining jumps in this same viewport.

## Known limitations (explicit, not oversights)

- `tile_ids_in_bbox()`/`find_tile_for_coord()` are anchor-inside-box/
  nearest-anchor, not exact tile-boundary containment (no tile extent
  was ever recovered) — a coordinate near a tile edge might miss a
  technically-adjacent tile's content until the viewport nudges
  further.
- Road "importance" styling (thicker/darker for longer named runs) is
  a vertex/run-length proxy, not a real road-class field.
- `decode_features()` still can't split one rendered chain back into
  per-named-road segments at the geometry level (the topology table
  that would allow this is still uncracked) — `name_features()` only
  ATTACHES names to vertex ranges of the geometry as already decoded,
  it doesn't re-cut the polyline. Roads render as unconnected
  per-vertex dots by default, so this no longer produces a visible
  wrong-line artifact — the underlying data gap is unchanged, only its
  visual symptom is gone (see [Tile Geometry and Topology](Tile-Geometry-and-Topology)).
- The `eeu.cty` huge-bbox data quirk above is capped for display, not
  explained — a future session could investigate which record
  types/fields predict it.
- `mp0` (the densest layer, `build_geo_index()` measured 34-55s on the
  reference disc) is not opened eagerly — it loads in the background
  right after "Open Map ISO" and folds into the same pooled view
  automatically once ready. Before that finishes, the view shows only
  whatever the 4 fast layers have — not an error, not a block — which
  can still look near-empty in an area that's sparse in every fast
  layer but has real content in `mp0` (measured: a tight Sofia-area
  box has 0 tiles in `mg1`-`mg4` but 1 tile/2 features/426 points in
  `mp0`). A real, un-eliminated rough edge: there was no way found to
  make `mp0`'s own geo-index build meaningfully faster
  (`build_geo_index()` already reads every tile's exact byte range
  once, no wasted I/O), so a background window of some length is
  inherent to the current approach.

Non-GUI functional test: `test_map_viewer.py` (`py test_map_viewer.py`)
— covers viewport-bbox math, in-memory caches, unified/split search,
dynamic area loading, real names/cities actually appearing in decoded
data, actual canvas rendering (item counts + label text) driven with
real ISO data, a GUI-construction smoke test, and multi-layer pooling
behavior end to end (including a real-ISO scale sweep proving
monotonic/additive point-count growth and cache reuse on re-zooming).
`test_core.py` covers the separate editing tool (`rns510_gui.py`).

## "Highlight junctions" checkbox

Recolors a point whose node degree is ≥3 — medium blue for a 3-4-way
junction, deep purple for a genuine 5+-way one — so a real intersection
is visible at a glance instead of only inferrable from where lines
happen to converge. Purely additive: only ever recolors a dot that
would already be drawn by "Draw connected roads".

**UPDATE, a later session**: the viewer's active model switched from
the old heuristic adjacency (`resolve_topology_adjacency()`) to the
real on-disc segment/node graph (`research/parcel_reader.py`, see
[Tile Geometry and Topology](Tile-Geometry-and-Topology)). Node degree
now comes straight from each tile's real `nodes` section
(`topo_caches[layer][tile_id]["node_degree"]`), not an inferred
shared-link-id count — same checkbox, same visual behavior, exact
real degree instead of a resolved estimate.

**UPDATE, a still later session**: default changed to OFF (user's
explicit request, alongside the boot-logo swap and the removal of the
3 debug checkboxes below) — was ON by default before this.

## "Speed limits" checkbox

(This and the "Turn restrictions", "Signposts" and "Traffic signs"
checkboxes sit on their own second row, "Map data:", below "Show
layers": on one row they no longer fit the default 1150 px window.)

Colors connected roads by their real speed limit from the parcel's
[ADAS section](Parcel-ADAS-Speed-Limits) instead of by road tier:
≤30 purple, 40–50 red, 60–70 orange, 80–90 yellow, 100–110 green,
120+ blue; roads with no limit in the data are muted grey (thinner).
Line width still follows the road tier, and divided motorways keep their
double line. A legend appears next to the checkbox while it is on.
Off by default; toggling is a plain redraw (the limits are decoded with
every tile).

The limit uses the both-directions value, else the higher of the two
per-direction values. Clicking a road adds a
`speed limit (ADAS): …` line to the picked-points panel with the exact
values, e.g. `140 km/h left->right`, plus one
`conditional limit: …` line per conditional limit with its decoded time
window, e.g. `60 km/h 23:00-24:00 or 00:00-05:00 (time-dependent)` or
`80 km/h Nov-Dec or Jan-Mar (seasonal)`. Every type is named after the
head unit's own firmware enum (advisory, school, rain, snow,
time-dependent, seasonal, lane-dependent, variable speed sign; see
[Parcel ADAS](Parcel-ADAS-Speed-Limits)); a variable speed sign shows
its likely position instead of a speed, e.g. `sign at right end,
overhead`. Conditional limits do not
change the map colors. They are decoded only when a road is clicked, so
they add nothing to load time.

ADAS data exists only on `mp0`, and only on ranked roads, so local
streets always show as "none", and zoomed-out views that only load
`mg1`–`mg4` show no colors.

## "Turn restrictions" checkbox

Puts a red dot on every junction that has a banned turn, from the
parcel's own restriction data ([Parcel Turn Restrictions](Parcel-Turn-Restrictions)).
Two kinds of ban are left out so the dots mark real turn bans: U-turn
bans, and bans that only repeat a one-way street's direction. Off by
default; toggling is a plain redraw (the bans are decoded with every
tile). Dense city centres have many: after the filter, 8–13% of
3- and 4-road `mp0` junctions are marked across the disc, more in
central Sofia or Warsaw.

Clicking a road lists every ban involving it in the picked-points panel,
including U-turns, e.g. `turn restriction: no turn from this road onto
NEZAVISIMOST` or `turn restriction: no manoeuvre A -> B -> C` for a
multi-segment ban (up to 10 lines).

## "Signposts" checkbox

Puts a green dot where a signed road meets the junction its sign points
towards, from the parcel's [signpost section](Parcel-Signposts)
(`mp0` only). Off by default; toggling is a plain redraw.

Clicking a road lists its signposts in the picked-points panel, one line
per sign, with the travel direction, the destinations and the kind:
e.g. `signpost: right->left: A1 / E80 / PLOVDIV / SVILENGRAD (destinations)`
or `signpost: left->right: 8 / 1 (route)`, plus `exit N` where the sign
carries an exit number. Each destination shows its first non-phonetic
language variant ([eeu.abc](eeu-abc-Alphabet-and-Languages)). This
replaces the earlier tile-level "area label(s)" row, which read the same
data without knowing which road each entry belonged to.

## "Traffic signs" checkbox

Puts a magenta dot in the middle of every road segment carrying a traffic
sign, from the parcel's [traffic-sign section](Parcel-Traffic-Signs)
(`mp0` only; the data does not store where along the segment the sign
stands). Off by default; toggling is a plain redraw.

Clicking a road lists its signs, e.g. `traffic sign: left->right: curve
to the right, in 100M(ITA)` or `traffic sign: right->left: warning type
14`. Only the types the data identifies are named (no overtaking, curve
left/right, winding road); the others show their category and number.

## TMC locations in click-identify

Clicking an `mp0` road adds the TMC locations
([`eeu.tmc`](eeu-tmc-TMC-Traffic-Data)) whose segment chains run along it,
e.g. `TMC location (point #1): 801 3209 (negative direction)` for a
segment in the middle of that chain in central Sofia. The lookup walks
every chain that starts in the clicked tile or a touching one (see the
walking rule on the `eeu.tmc` page). It runs on a worker thread
(0.2–0.9 s on a cold cache; the window stays responsive), so the line
appears shortly after the other panel lines and names its pick number. A
chain that starts further away and runs into the clicked tile is not
found. Until the `mp0` tile boxes are loaded the line falls back to
`TMC location starts here:`, i.e. chain starts only. The file is read and
indexed on the first click (about 0.4 s for its 1.7M chains).

**Highlighting and TMC-code search.** The roads of every TMC location
found for a click are drawn as a wide cyan line over the map (walked with
the same chain rule). Typing a TMC code into the Address search box,
e.g. `801 3209` (table code, then location number), walks that location
in both directions, highlights it and jumps there zoomed to fit (no
closer than 600 m across). "Clear points" removes the highlight. Both
need the `mp0` tile boxes to be loaded.

## On-screen menus (NAV, MAP, TRAFFIC, SETUP)

The bezel keys open the head unit's own screens. When a firmware image is
present (`BASE/Firmware/6276_MOD_C14/.../A_HDD.FRG`, else `1500/.../A_HDD.frg`)
they are **drawn from the firmware** (`rns510_fwmenus.py`, reading with
`research/hmi_firmware.py`, see [HMI Menus and Texts](HMI-Menus-and-Texts)):
exact 800×480 layouts, the skin's images, colours and VW Thesis fonts, and
the firmware's texts, scaled into the unit's screen. Clicks are matched to
the firmware's own button rectangles. Nothing from the firmware is stored
in the repository; it is read at startup on a worker thread (about 2 s).

- **Menu day / night dropdowns** (next to Palette): the firmware skin for
  the Day and Night palettes — `HighLine/Day`, `Skoda/Day`, `Sport/Day`,
  `Touareg/Day`, `Touareg/Night`. Defaults: Touareg/Day and Touareg/Night
  (identical in the firmware). Saved in `viewer_config.json`.
- **Everything on the map is OpenGL.** With the firmware, every screen,
  button and menu on or over the map is a layer drawn by the map's OpenGL
  view, not a Tk widget. Full screens are opaque. Screens over the live map
  (the map control bar, compass and car-centre buttons, push-up menus,
  Map/GPS with the firmware's graticule) are drawn with their transparency, cut
  into regions so the map stays visible and draggable around them. Clicks
  go to the top-most layer first; a full screen takes every click.
- The map canvas fills the bezel photo's screen opening (about 1.8:1);
  the 800×480 firmware screens are scaled to it in width and height
  separately, stretched the same way the photo's own screen is.
- **Map control bar**: shown whenever the map is, as on the unit, in place
  of the viewer's own status strip (which only appears without a firmware
  image). The clock is in the source button, the scale button shows the
  current step as value and unit ("500" "m") with the plain scale bar (the
  auto-zoom bar when auto zoom is on), and View shows the 2D icon. The
  compass (`MapOrientation_Button_1`) sits top right, and below it the
  car-centre button appears while the map is dragged away from the centre
  point; clicking it moves back. MAP hides and shows the bar.
- **Compass: north up / heading up.** The compass button (also in the map
  options) switches orientation, with the firmware's images: the bold
  north-up N, or heading up the needle pointing where north is on screen.
  Heading up, the map is drawn turned around the car so the way it faces
  points up. The turn is applied in the projection, so labels, icons and
  badges stay upright; clicks and the view centre turn back through the
  inverse, and tile loading covers the square around the turned view.
- **Driving (arrow keys).** Up accelerates, Down brakes then reverses,
  Left / Right steer (not while typing in a text field). The car is the
  current position; the red ring's arrow shows its heading. While it
  drives, the marker and the pan move every frame and, heading up, the
  built buffers are turned by OpenGL; every 0.4 s and when it stops the map
  is rebuilt at the new position. The map follows the car until it is
  dragged away (car centre resumes). With guidance on, coming within 40 m
  of the next stopover takes it off the tour, and of the destination ends
  guidance. The car drives freely; it is not matched to roads.
- **Centre point by orientation and split screen**, as the firmware's map
  rules set it: the car at (400, 240) north up, (400, 330) heading up, and
  x 600 with the split screen on the left. Switching orientation moves a
  map that follows the car to the new point.
- **Route calculation** (`rns510_route.py`, with guidance on): an A* search
  over the road segments of the map tiles, from the car via the stopovers
  to the destination, on a worker thread. Segment ends are junction
  coordinates in 1/100000 degree, and a junction of `mg1`–`mg4` lies exactly
  on the `mp0` junction at that coordinate, so one graph keyed by
  coordinate spans all five layers: `mp0` is searched within 2.5 km of the
  start or destination, `mg1` 10 km, `mg2` 30 km, `mg3` 90 km, `mg4`
  everywhere (×4 if no route is found). Start and destination snap to the
  nearest road within 400 m. Costs use the stored speed limits, else a
  speed per `eeu.si` road class (the viewer's own figures: the disc has no
  speed table); one-way directions and simple turn bans are respected;
  walkways are skipped; Route options pick fastest, shortest or economic
  and avoid motorways (classes 0–1), ferries (9, 11) or toll roads.
  Examples: 5 km in Sofia in 2.5 s, Sofia → Plovdiv 150 km (1:26 h) in
  2.6 s, the same avoiding motorways 186 km in 9 s. The route is drawn as
  a blue line. It is calculated again when the destination, stopovers or
  options change, and when the car has been more than 45 m off it for 3 s.
  Once found, the route is refined in the background: every step on
  `mg1`–`mg4` is replaced by the `mp0` path between the same two junctions
  (A* inside an ellipse around the step), so the line follows the real
  roads and manoeuvres and lanes come from the detailed network
  (Sofia → Plovdiv: 620 generalized steps in 0.5 s).
- **Manoeuvres**: at each junction of the route the turn angle between the
  arriving and leaving segments picks a firmware pictogram name
  (`Turn-045`/`090`/`135` left or right, `U-Turn`, `Exit` from a motorway
  onto a ramp), skipping bends where only two roads meet; turns closer than
  40 m are merged; each leg ends in `Arrived`. Roundabouts are recognized
  from the road shape (`eeu.si` has no roundabout flag): a run of short
  (≤ 120 m) one-way non-ramp steps turning left by ≥ 150° in all, or
  ≥ 100° over three or more steps (straight across, the ring part turns
  about 120–150°; loop ramps are excluded), becomes one
  `Roundabout-RHD-<exit>` manoeuvre at the entry. The other roads at a
  junction are kept with the manoeuvre (directions relative to arriving)
  and switch on the pictogram's side-road groups.
- **Guidance display**: the firmware's guidance pictograms
  ([HMI Menus and Texts](HMI-Menus-and-Texts#guidance-pictograms)) in the
  layout of its guidance canvas: the next manoeuvre within 1.5 km (else
  `Follow`) with the distance, the bar counting down the last 300 m, the
  road and the destination. Off the route it shows `Destination-NNN`
  towards the next stop; without guidance the round compass dial of the
  2.5D set (`VWHU_25D` `Compass-000`…`-337`, 16 steps of 22.5°) for the
  car's heading, centred on the display. Shown in:
  - the **instrument cluster**, centred in the main window above the
    checkbox rows ("Instrument cluster" checkbox, on by default; 500 px
    wide, `CLUSTER_WIDTH_PX`): the Touareg cluster photo
    `assets/cluster_photo.png`, turned level (it is taken 1.14° clockwise),
    cropped to the cluster with its white surround in the panel colour, and
    the display in its middle screen, masked to the screen outline drawn in
    red on a copy (`assets/cluster_photo_outline.png`) so the dial rims
    overlap it as in the car. The screen stays dark until the unit is
    switched on (map loaded). The speedometer and rev counter needles
    follow the simulated car (the speedometer reads mph; engine speed from
    the viewer's own five-gear model, 800 /min idle): the photo's own
    resting needles are painted out (their axis fitted through the red
    pixels, the band blended from the dial face, the covered "0"s redrawn)
    and the new needles drawn at the angles of the dial labels, measured on
    the photo (the speedometer scale is not linear). Clicking the cluster
    switches its screen to a trip page (driving time, distance and average
    speed of the simulated drive, in the skin's font; the viewer's own,
    the head unit has no cluster pages); a double click resets the trip.
    Without guidance the compass shows the current street under it;
  - the **split screen** (Setup Map "Split-screen"): `Splitscreen_Container`
    on the left of the map, its close button turning it off.
- **Demo mode** (Setup Navigation "Demo mode", with guidance and a
  route): the car drives the route by itself at the speeds the route was
  costed with, slowing to 25 km/h within 120 m of a turn. Reaching the end
  of a leg counts as arriving (the route ends where the stop meets the
  road): the stopover is taken off and the next leg's route calculated;
  at the destination guidance ends. Held arrow keys still drive.
- **Speed limit**: every 0.7 s the car's road is looked up (nearest `mp0`
  segment within 30 m): its name and its stored speed limit for the way
  the car faces. With Setup's "Show speed limitation" on, the firmware's
  `SpeedLimit_Icon_1` shows that limit in the compass column at
  (700, 165).
- **Spoken guidance** (Setup "Nav. announcements" not Off): the next
  manoeuvre is announced at 800 m (roads costed at 70 km/h or more), at
  300 m and at 60 m ("In 300 metres, turn right onto Vitosha.", "Now turn
  right …", roundabout exits, "You have reached your destination /
  stopover."), spoken by Windows' speech synthesis (PowerShell
  `System.Speech`) in a background process and shown as status text. The
  sentences are the viewer's own: the firmware's `speech_de_DE_*`
  properties hold only voice-control prompts, and the unit's engine
  composes guidance itself.
- **3D view** (map options 2D / 3D): the map plane is tilted back 52°
  about the horizontal line through the car and seen by a perspective
  camera (`glFrustum`, 40° field of view) whose distance makes the plane
  through the car match the flat view, so the car stays put. The car sits
  at y 330 (the firmware's rule for 3D). Screen overlays keep the flat
  projection; touches and clicks map back through the inverse projection;
  tiles are loaded over a larger square ahead. Labels, road-number badges
  and icons are placed through the tilt and drawn upright on the screen
  (icons scaled with their distance, 0.5–1.25; anything appearing smaller
  than 0.42 of the car's plane, near the horizon, left out); one-way
  arrows are not drawn in 3D. After a drag the map is redrawn within
  0.15 s so the labels follow.
- **Congestion ahead** (the map bar push-up's *Congestion ahead*):
  `Menu_MAP_ROUTE_CONGESTION_AHEAD` over the map, the stretch ahead on the
  route in the blocked-road colour (`Highlight/BlockedRoad/color`); tapping
  the length field steps 0.5, 1, 2, 3, 5, 10, 20 km; OK blocks it, a new
  route is calculated and `Overlay_PO_MAP_ROUTE_CHANGED_HINT` shows. A
  block is the set of junctions along the stretch: a segment with both
  ends in it (or, on `mg1`–`mg4`, with two or more points within 25 m of
  it) costs 25 times as much, so it is avoided whenever there is a detour
  but still driven where it is the only way (a one-way street whose only
  exit is the blocked road). Blocks last for the session; Route options'
  *Excluded rds.* opens `Menu_NAV_ROUTE_DEL_TEMP_CONGESTION_LIST` ("Remove
  exclusion") to delete them (with
  `Overlay_PO_NAV_ROUTE_DEL_TEMP_CONGESTION_CONFIRM`).
- **Alternative routes** (Setup "Suggest 3 alternative routes"): starting
  guidance calculates the fastest, shortest and most economic routes, draws
  them together in three colours and offers them in a push-up with length
  and time (the firmware has no screen for this); closing it keeps the
  fastest. Reroutes don't ask again.
- **Waypoint navigation** (NAV Extras → "Waypoint navigation"): the NAV key
  shows `Menu_NAV_MAIN_<NOGUIDANCE|RECORDING|GUIDANCE>_WPMODE`. *Waypoint
  tour* → "Start recording waypoint tour" records a waypoint every 250 m
  driven (and *Save current position as waypoint* by hand); *Stop
  recording* names the tour (`Menu_NAV_WP_TOUR_NAME`). "Load waypoint
  tour" → details (`Menu_NAV_WP_LOAD_TOUR_DETAIL`) → *Select* →
  `Menu_NAV_WP_START_TOUR_MAIN` (from the first, from the closest, turned
  around, or a chosen waypoint, `Menu_NAV_WP_SEL_NEXT_WP`). Guidance shows
  the arrow towards the next waypoint (`Destination-NNN`) with its
  distance; a waypoint within 30 m is reached. Next / Previous / Turn
  around on the screen and in the map bar push-up (`GuidanceWP_1`, its
  text distance and waypoint number); the tour drawn dashed with its
  waypoints. Tours are kept in `viewer_config.json`.
- **Map bar during guidance**: the Navigation button shows
  `GuidanceSingle_1` / `GuidanceTour_1` (flag icon, distance to the
  destination and arrival time or time left); tapping it opens the
  firmware's push-up for the route state (Start route guidance / Enter new
  destination / Route options; with guidance Stop route guidance, Enter
  stopover destination, Congestion ahead (greyed out), Route options, and
  in a tour Tour plan and Save).
- **Lane guidance**: within 500 m of a manoeuvre whose approach has lane
  arrows (`mp0` lanes, looked for up to 200 m back along the approach),
  the firmware's lane plate shows at `Control_LaneGuidance_1` on the map
  and on the top line of the guidance display. Recommended lanes (filled)
  are the ones whose lane connection leads onto the route's next road,
  else those with an arrow on the manoeuvre's side.
- **Route lists**: during guidance the NAV Route button offers Route
  options, the Manoeuvre list (rows "distance, turn, road"; a row opens the
  details with its pictogram) and the Route list (roads with lengths,
  then the destination). Tour-plan details show the remaining time or
  arrival time (Setup's time display) and distance per stop.
- **Tours**: in tour mode Memory offers Load tour, Save tour and the tour
  memory (the firmware's screens). Save tour asks for a name on the free
  speller (`Free_Upper_Latin` keyboard) and shows "Tour saved."; the NAV
  screen then reads "Tour: <name>". Loading a tour makes its stops the
  stopovers and destination and starts guidance. Tours are kept in
  `viewer_config.json` (up to 50). The normal Memory push-up also offers
  Load tour, which the firmware does not.
- The speller is `Menu_NAV_DEST_INPUT_<field>_SPELLER` with the
  `Upper_Match` keyboard from `Alphabet/English.alf`; keys grey out from the
  live name index, *Hits* opens the matches in the firmware list screen,
  the special-character key switches to `SpecialChar_Match`. When only one
  name is left it is filled in. Picking a list row closes the list and
  takes the name.
- House number uses the firmware number speller and keyboard; Latitude
  and Longitude in Map/GPS use the firmware GPS spellers (hemisphere,
  degrees, minutes, seconds; the cursor keys move between fields and a
  full field moves on to the next).
- Lists show the firmware scrollbar with its thumb; the arrows scroll.
- Push-up menus are made of copies of a firmware button.
- *Switch off display* turns the canvas black until it is clicked; with
  no map loaded the canvas is black too.
- **Current position**: a red ring with a pointer at the point the map was
  last centred on, like the unit's (drawn by its map engine, not a
  firmware image). It sits at the map screen's own centre point, read
  from the firmware: (400, 330) on the map, below the middle; in Map/GPS
  the map moves so the same place is under that screen's centre point
  (400, 265), where the crosshair is, and back when it closes. Car
  centre, jumps, *Map* from a list, the zoom steps and the knob all use
  the centre point. Without a firmware image it is the canvas centre.
- **Firmware map icons** (`map/*.png`, with the firmware), drawn at their
  pixel size on the 800×480 screen: the destination
  flag (or `DestMarker_UL` at 1:1,000,000 and wider), stopover flags, VIP symbols
  for saved destinations and home (Setup Map "Show VIP destination
  symbols"), pins A–J for the first ten POI search results and the blue dot
  for a POI shown from its detail screen, the grey TMC sign on a highlighted
  TMC location, and POI shadows / downtown / motorway exit and intersection
  icons from `mappoiicons.prop`. Shadows go only under POI icons that fill
  their canvas (the firmware's are drawn for 34×39 tiles). Not used: the 3D
  variants and fog (no 3D view), the TMC event signs other than the default
  one (no traffic messages), US and Canadian shields (European map), `traffic_light`
  (no traffic-light data decoded), `AvoidAreaMarker_UL` (no avoid areas)
  and `ZWISCHENZIEL_PASSED`/`_SOFT` (no route guidance).
- **Touching the map** (a left click without dragging, with the firmware)
  follows the unit: the objects drawn under the click — the destination
  flag and stopovers, VIP symbols of saved destinations and home, a
  highlighted TMC location, and the POI icons on screen — open their
  options screen (one), *Select object:* (several) or *No objects found in
  selected area.* (none). POI options show the name, category, place and
  coordinates with Save and Start (the phone button is greyed out); saved
  destinations the same without Save. With a route set they are the
  `_TOUR` screens with *Stopover* and *As dest.*; the destination its own screen
  with Start; a TMC location the *TMC message* screen with its code and
  place (Bypass greyed out, no route). The small blue-ring POIs are link
  and entry points: they show the name of the POI they belong to and
  "Entry Point: lpg station" and the like. The hit area is each icon's
  middle, from its hotspot. Right-click identify is unchanged.
- **Touch or drag**: as on the unit, the map only starts to move once the
  press has moved more than the map's `DragDetectionThreshold` (10 pixels
  of the 800×480 screen on the map, 4 on the list maps); less is a tap.
  A tap first shows *Collecting information ...* for a moment (Cancel →
  *cancelled*, no result), as the unit does while it searches.
- **Map/GPS joystick** (checkbox, off by default): off, Map/GPS drags like
  the main map. On, it behaves like the unit's joystick
  ([HMI Menus and Texts](HMI-Menus-and-Texts#the-mapgps-joystick)): press
  the graticule and it follows the finger up to 178×65 pixels from the
  centre point; outside the 172×59 neutral box the map scrolls that way
  (speed factors 300/400 taken as screen pixels per second); released, it
  springs back. A press off the graticule is a tap.
- **Destination lists** (Last destinations, Destination memory, Favourite
  destinations): a row opens its details screen with Prev / Next,
  *Show on map* (the list's map screen, the entry at (387, 225)) and
  *Select*, which makes it the destination.
- With a destination set, choosing another asks *New destination* or
  *Stopover destination* (up to 10 stopovers, kept in `viewer_config.json`).
- Without a firmware image, the same menus appear in a simple Tk layout
  (`rns510_hmi.py`) with the same actions; each label there is
  `HMI_TEXT[index]` from firmware 1500's English table, checked by
  `test_parcel_reader.py`.

Menus and actions:

- **NAV** → *Navigation*: the screen for the route state,
  `NAV_MAIN_<NOGUIDANCE|GUIDANCE>_<SINGLEDESTMODE|TOURMODE>` (guidance runs
  once a destination is chosen; tour mode with stopovers). The destination
  (tour mode: "Tour: — / Destination / Next stopover destination"), and
  *New dest.*, *Memory* (push-up: Load destination / Save destination /
  Edit memory), *Route* (route options), *Curr. pos.* and *Start* / *Stop*.
  - Tapping the tour text opens the *Tour plan*: starting point (current
    position), stopovers, destination. A row opens its details with Prev /
    Next, Map (the tour-plan map), Delete (with the firmware's
    confirmation), Move (to another position), New (destination input) and
    Start; the direct / nearby type is greyed out (no routing). The tour
    has no name ("—"), as the viewer doesn't save tours.
  - *New destination* (`NAV_DEST_INPUT_MAIN_EU`): Address, POI, Map/GPS,
    Home, Last destinations, Dest. memory, Fav. destinations. SD
    destinations is greyed out.
  - *Address entry*: *Save* stores the address in the destination memory,
    *POI* searches POIs around it, *Map* shows it under the Map/GPS
    crosshair, and *Start* makes it the destination.
  - *Map/GPS* (`NAV_DEST_INPUT_MAP_GPS_MAIN`): the firmware's graticule
    (red cross in a shaded ring, lighter while dragging) on the live
    map and a side bar with Latitude, Longitude (GPS speller entry),
    zoom +/−, Save and OK. Drag the map to place the crosshair.
  - *POI search*: search area (Position, Near dest., Home, Select point on
    map, near a last or memory destination, Along the route with a
    route: POIs within 1 km of the next 200 km, by distance along the
    route), then the categories found nearby with counts, then the POIs
    by distance, then details with Map / Save / Start. *Map* opens
    `Menu_NAV_SELECT_POIDEST_MAP` over the live map: the POI (blue dot) at
    that screen's centre point (387, 225), its category icon and name in
    the title, overview, centre on the POI, zoom +/−, and Details back to
    the details screen. The radius widens from
    5 to 20, 60 and 200 km until at least 20 POIs are found. Categories
    come from `POI.DB3`; partitions without a category name are skipped.
  - *Home*: set from the map centre, from an address or from Map/GPS.
  - *Route options*: Fastest / Shortest / Most economic, Dynamic route,
    and avoid Motorways, Ferries, Toll roads, Tunnels. They steer the route
    calculation; Dynamic route and Tunnels are only stored (no traffic
    data, no tunnel field).
- **Destination**: a chosen destination is added to Last destinations and
  drawn on the map as a flag (the firmware's `Zielflagge`, or a pole and
  red pennant without the firmware), and the map moves
  there. Guidance (Start / Stop) calculates and shows the route (see
  *Route calculation* above).
- **MAP** → the map. On the map it hides or shows the firmware control bar
  (`ControlBar_Map`: minimise, View → map options, Navigation → NAV menu,
  clock, Extras → overview / car centre / zoom, Scale → zoom) and the
  compass. The simple layout has zoom +/−, *Overview* (the
  1:1,000,000 step), ◎ (back to the last centre point) and *Options*. *Options* (`MAP_POSITIONMAP_OPT`) has 2D / 3D (the tilted view),
  Topographic (the land & water layer), Traffic (the TMC highlight), POIs
  in map, and Day / Night.
- **TRAFFIC** → *Traffic messages*: "No message available." (no TMC
  broadcast), with the traffic settings under *Options*.
- **SETUP** → the Setup list. Display, Map, Navigation, System and Traffic
  information open; Media, Telephone, Radio, Video and Voice control are
  greyed out. *Day / Night* (Automatic = day from 07 to 19 h) switches the
  map palette, *Select map details* toggles POIs, *Show speed limitation*
  the speed-limit layer, *Switch off display* blanks the screen until it
  is clicked, and *System* shows the viewer's about text.

Destination, home, the three lists and the Setup values are saved in
`viewer_config.json` under `"hmi"`. Saving the last ISO path now keeps the
rest of that file.

## "Intersect." in Address entry (NAV)

The "Intersect." button next to Number used to be decorative. With a City
and Street chosen, it now lists the streets crossing that street and lets
you pick one. Number then shows `x <cross street>`, and Start jumps to the
junction. Example: SOFIA / TSAR BORIS III gives 81 crossings. Picking
BULEVARD GENERAL E.I.TOTLEBEN jumps to 23.29973 E 42.68678 N.

The crossings come from the disc's own intersection data
(`MapData.intersections_for()`):

- If the street is an [`eeu.iof`](eeu-iof-Parallel-Road-Array) anchor
  road in the city, its anchor lists are used directly. Each list is a run
  of [`eeu.il`](eeu-il-Name-Intersection-Index) entries: a cross street
  and the `mp0` junction where they meet.
- For any street, every `eeu.il` entry carrying its name adds the anchor
  road whose list holds that entry, plus the other names at the same
  junction.

Street names match with or without the type prefix `eeu.il` stores
("TSAR BORIS III" = "BULEVARD TSAR BORIS III"). Duplicate names merge into
the prefixed form, and bare route numbers sort last. A junction is placed
at its `mp0` node when the road graph is loaded, else at the crossing
road's `eeu.rd` point. Coverage is what the disc has: main roads have long
lists, minor streets only a few crossings or none.

The lookup runs on a worker thread. The first use takes about 6 s while
it indexes which anchor lists hold each entry; later lookups take about
1.5 s. Changing Country, City or Street clears a chosen intersection.

## Junction names in click-identify

Clicking an `mp0` road adds the names of the roads met at each end, from
[`eeu.il`](eeu-il-Name-Intersection-Index) entries at the end junctions,
e.g. `junctions (point #2): left end: ULITSA DAMYAN GRUEV / ULITSA
POZITANO`. A border end is followed into the neighbouring tile, and the
clicked road's own name is left out. The same lookup adds the segment's
stored length, e.g. `length (point #1): 44 m` (the parcel stores feet).
`eeu.il` only covers named crossings,
so many ends have no line. On the generalized layers (`mg1`–`mg4`),
each segment end is looked up as the `mp0` node at exactly the same
coordinate (600 of 600 `mg2` ends in a Sofia check), so junction names work
there too. Length and TMC stay `mp0`-only. It is looked up on a worker thread like the TMC
line (`eeu.il` loads once, about 2 s).

## Lanes in click-identify

Clicking a road with lane data (`mp0`; [Parcel Lanes](Parcel-Lanes))
adds its lanes per travel direction with their painted arrows, and its
lane connections at each junction, e.g. (fixture tile 170360, Moscow)

```
lanes right->left: [straight] [straight] [straight]
at the right end: lanes 1,2,3 -> arm 1
```

`[-]` is a lane with no arrow; `arm N` is an exit at a junction stored in
a neighbouring tile, which cannot be resolved from this tile alone. Lane
numbers are shown as stored (which side they count from is not
established). There is no map overlay for lanes.

## Levels and time restrictions in click-identify

From the parcel's [z-level and time-restriction sections](Parcel-Z-Levels-and-Time-Restrictions):
a road whose end nodes are raised or lowered gets
`level (grade separation): left end +1 (over), right end 0`, and a road
with time-dependent access gets e.g.
`time restriction: closed both ways (Mon-Sat 08:00-08:45) or (Mon-Sat 12:45-13:00) except Jul-Aug (traffic type 3)`.

## Road class and ferry routes

`eeu.si`'s `class` field is named by the head unit's own RoadClass enum
([eeu.si](eeu-si-Segment-Classification-Table)). Clicking a road adds
`road class: freeway (eeu.si class 0)` (or expressway, artery, street,
frontage, ramp, connector, misc, access, ferry, walkway, rail ferry;
"unnamed" for value 12). Ferry routes (class 9 / 11) are drawn as dashed
blue lines instead of a road line straight across the water.

## Palette and real zoom layers

**Zoom steps.** The right hardware knob zooms, one step per click: its
left half zooms out, its right half zooms in, around the screen centre. The
mouse wheel is not used. It steps through the head unit's own 13
scales, 1:5,000 to 1:50,000,000 ([Zoom Levels and Detail](Zoom-Levels-and-Detail)).
They replace the earlier 30 invented levels. A step spans
`n × 0.0849 m` (the 6.5" 5:3 screen's height) across the canvas's smaller
side: 1:5,000 is 423 m, 1:50,000 is 4.2 km (where jumps open). The scale
bar shows the step's own label ("50 m" … "500 km") when the view sits on a
step, otherwise a rounded distance.

**"Real zoom layers"** (checkbox, on by default): only the road layer the
head unit's table picks for the current step is loaded and drawn (`mp0`
up to 1:20,000, `mg1` to 1:100,000, `mg2` at 1:200,000, `mg3` to 1:1M,
`mg4` beyond). If that layer is unchecked in "Show layers" or not loaded
yet, the nearest usable one stands in. Unchecking it gives the earlier
behaviour: every checked layer at every zoom.

**Background map detail.** "Land & water" uses the head unit's rule: the
`eeuz.fea` layer serving the current scale, and only features whose
`scaleFlag` bit is set for it.

**Road-number badges** use the head unit's own per-country styles from
`maplabel.cfg` (`research/maplabel_styles.py`). Each `eeuz.fea` label's
country (`eeu.ctr` ISO code) and class pick the shape, colours and shown
text. The motorway badges from `eeu.rd` use the default motorway style,
and local roads get no badge, as on the unit.

**One-way arrows** (checkbox, on by default): every 70 px along roads
that `eeu.si` lets be driven in one direction only, the head unit's
one-way symbol, a square in the palette's one-way colour (Day #2048a8),
turned along the road, with a white arrow pointing the legal way. It's
drawn in the label texture, above the roads. They're drawn only
at the `mp0` steps (up to 1:20,000), since the firmware's own
`OneWaySymbols/MaxScale` value isn't on disc.

**Name styles** follow `maplabel.cfg`: city names use the "shadow" style,
with text colour 10 over a 1 px shadow in colour 9 (white by day, black at
night). Street names use colour 12 and water/area names colour 13, without
a shadow. Custom keeps its plain labels.

**Loading:** a jump loads the road layer for the zoom it will end at, not
the one it starts from. Jumping from 1:2,000,000 into Sofia used to load
`mg4` over the jump area first (28 tiles, 2.2 s) and then reload `mg1`; it
now loads `mg1` once.

**Palette** (dropdown, "Map data" row): Day (default) and Night are the
head unit's own colours from `mapconfig_day.xml` / `mapconfig_night.xml`,
read from the firmware image at runtime (the built-in copy of firmware
1500's values is the fallback without one). Road tiers use road classes 0–4 (highway, arterial, secondary, named,
unnamed) with their outline colours drawn underneath. Custom is the
viewer's original look. Switching rebuilds the render plans, which are
keyed by palette.

## "Land & water" background map

The "Land & water" checkbox ("Map data" row, **on by default**) draws the
[`eeuz.fea`](eeuz-fea-Map-Features) background map under the roads:

- seas, harbours, lakes and rivers in water blue
- islands in the background colour, on top of the sea
- forests, parks, national parks and golf courses in greens
- built-up areas in a darker tan, airports in lavender
- beaches in sand, cemeteries in grey-green, and their own light tints for
  hospitals, parking, shopping centres, commercial / industrial areas,
  universities and sports complexes
- national borders (purple), railways (grey) and runway outlines

The names of the widest water bodies, islands, parks and airports on
screen are drawn too, one label per name. Town names still come from
[`eeu.cty`](eeu-cty-and-Place-Search).

**Route shields from `eeuz.fea`.** The file's road-number labels add
shields everywhere in Europe and at every zoom, on top of the
[`eeu.rd`](eeu-rd-Road-Routing-Graph) motorway shields, which only show
close in. These are always shown, whatever the checkbox. E-roads get a
green badge, motorways a blue one, and other roads the plain white badge.
The best route class wins first (E-road, motorway, national, …), at most
30 per view. A shield is never placed within 48 px of another, nor within
220 px of one with the same number.

Right-clicking names the areas under the click, topmost first. A road
pick adds a panel line such as `in area: park BORISOVA GRADINA; built-up
area SOFIA`. A click that hits no road or POI reports the areas in the
status bar instead, e.g. `Area at (27.800000, 43.190000): lake VARNENSKO
EZERO; sea.` The sea polygon lies under coastal lakes, so it is listed
after them.

It picks the finest of the file's five layers that covers the view in at
most 48 parcels, and keeps the last 3,000 decoded parcels in memory. The
areas are drawn into one texture 25% larger than the view on each side,
so a short drag does not show empty edges before the redraw. Building it
takes about 10–50 ms on a warm cache and about 110 ms for a cold
country-wide view.

## "Load last ISO" button and persistence

The last successfully-opened ISO path is now saved to a small per-machine
`viewer_config.json` (gitignored) and offered back via a one-click "Load
last ISO" button next to the ISO status label, plus a matching File menu
entry — skips the file-picker dialog on every subsequent launch. Verified
with a full round trip through the real background-load flow: a fresh
`App` instance reads the saved path at startup, the button is enabled,
and clicking it successfully reopens the real ISO.

## "Highlight unresolved topology" checkbox — REMOVED a later session

Prompted by a user right-clicking a real point that rendered as an
ordinary dot with no way to tell it apart from one with real resolved
connectivity. Recolors every point of a feature whose topology
genuinely couldn't be resolved in neutral gray. OFF by default
(diagnostic aid, not a normal viewing mode) — verified against the
real point that prompted it.

**UPDATE, a later session**: now that connectivity comes from the
real parcel node graph (see [Tile Geometry and
Topology](Tile-Geometry-and-Topology)), "unresolved" means the real
parcel for that whole tile failed to decode and the tile fell back to
the old feature-only model (`decode_tile()` tags every feature in that
tile `"topology_unresolved": True`) — not a per-feature low-confidence
heuristic result as before. This should now be rare: the real decoder
handles the overwhelming majority of tiles, so seeing gray here is a
genuine decode failure worth investigating, not routine noise.

**REMOVED, a still later session** (user's explicit request, same
request that removed "Draw cross-tile connections" and "Show tile
boundaries" and defaulted "Highlight junctions" off): the checkbox and
its own `BooleanVar`/handler are gone entirely. `decode_tile()`'s own
"topology_unresolved" tagging on each feature is unaffected — still
real, still used internally (e.g. `App._redraw_process_chunk()`'s own
connected-roads-line-drawing gate) — only the dedicated gray-recolor
UI surface for it is gone.

## "Draw cross-tile connections" checkbox — REMOVED a later session

Surfaces [`resolve_cross_tile_adjacency()`'s](Tile-Geometry-and-Topology#known-remaining-gaps)
real, validated mutual-nearest-neighbor matches as orange connecting
lines across tile boundaries, computed fresh each redraw from whatever
tiles are currently pooled. OFF by default. Verified end-to-end against
the real ISO: reconstructed the exact data the redraw code path builds
for the module's own human-verified cross-tile example (`mg4` tile
2384↔2385) and confirmed it recovers the known match plus two further
ones in the same tile pair.

**UPDATE, a later session**: the degree-1 "dead end" points this
feature matches on now come from the real parcel node graph, not the
old heuristic — and the original `mg4` 2384↔2385 example above turned
out to be an artifact of the old model (the real node there has degree
2, not 1; see [Tile Geometry and Topology](Tile-Geometry-and-Topology)
for the full investigation). Real degree-1 nodes are common on `mp0`
(present in essentially every tile) but genuinely rare on `mg1`-`mg4`
(generalized layers are mostly through-roads by design), so this
checkbox will now draw lines mostly when viewing `mp0` and rarely fire
on the coarser layers — that is accurate, not a sign it stopped
working.

**REMOVED, a still later session** (user's explicit request — see
"Highlight unresolved topology" above for the full list of what this
same request removed): the checkbox, its handler, and the redraw-time
`resolve_cross_tile_adjacency()` call it gated are gone from the UI.
The function itself still exists in `research/map_compressed_reader.py`
— only the live rendering call site was removed, not the function.
