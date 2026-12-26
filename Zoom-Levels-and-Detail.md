# Zoom Levels and Detail

**Status: ✅ Found** — the head unit's zoom steps, which road layer and
which background features it draws at each step, and its map colours.

## The zoom steps: `map_scale_table_eurometric`

`dbal/V010_015/DBAL.OUT` on the map disc (an unlinked PowerPC ELF with a
full symbol table, see [DBAL Decompilation](DBAL-Decompilation-and-dbal.py))
holds `map_scale_table_eurometric`: 364 bytes of constant data in `.text`
at 0x964e4. It is **13 records of 7 big-endian u32**, one per zoom step:

```
u32 scale          map scale denominator 1:n
u32 ?              always 1
u32 layer_a        road layer drawn: 0 = mp0, 1-4 = mg1-mg4
u32 layer_b        always equal to layer_a here
u32 ?              100,000 / 215,000 / 400,000 / 1,000,000 (meaning open)
ptr short_label    "0,05", "0,1", ... " 1", " 10", "100", ...  (km)
ptr label          "50m", "100m", ... "500km"  (resolved via .rela.text)
```

| Step | Scale | Label | Road layer |
|---|---|---|---|
| 1 | 1:5,000 | 50m | 0 (`mp0`) |
| 2 | 1:10,000 | 100m | 0 (`mp0`) |
| 3 | 1:20,000 | 200m | 0 (`mp0`) |
| 4 | 1:50,000 | 500m | 1 (`mg1`) |
| 5 | 1:100,000 | 1km | 1 (`mg1`) |
| 6 | 1:200,000 | 2km | 2 (`mg2`) |
| 7 | 1:500,000 | 5km | 3 (`mg3`) |
| 8 | 1:1,000,000 | 10km | 3 (`mg3`) |
| 9–13 | 1:2M, 1:5M, 1:10M, 1:20M, 1:50M | 20km … 500km | 4 (`mg4`) |

The label is the distance 1 cm of screen covers at that scale (1:5,000 →
50 m). The HMI's Java class `vdo/rns/app/nav/std/ctrls/map/MapZoomScaleItem`
receives these as `MapScaleDescription`s from the navigation engine and
splits the label into number and unit (`getScaleLabelNumber`,
`getScaleUnitIndex`). A plain `map_scale_table` pointer (`.bss`) selects
the active table, so other unit systems likely have their own tables.

## Background features per step: `eeuz.fea`

Each [`eeuz.fea`](eeuz-fea-Map-Features) layer lists its display scales.
**× 100 they are the same 1:n denominators**:

| fea layer | `scales` | = map scales |
|---|---|---|
| 0 | 50, 100, 200, 500 | 1:5,000 – 1:50,000 |
| 1 | 1000, 2000, 5000 | 1:100,000 – 1:500,000 |
| 2 | 10000, 20000 | 1:1M – 1:2M |
| 3 | 50000, 100000 | 1:5M – 1:10M |
| 4 | 200000, 500000 | 1:20M – 1:50M |

`DBAL.OUT`'s `db_fea_get_scale_from_subindex_V005` confirms the link in
code: it takes a layer's first scale (record offset 0x30), multiplies it
by 100 (`mulli r3, r0, 0x64`) and searches `map_scale_table_eurometric`'s
13 records (28 bytes each) for an equal scale, returning the step index.

At a given scale the layer holding it is used, and a feature is drawn
only if its `scaleFlag` has bit *i* set for that layer's *i*-th scale.
The values on the disc fit exactly: layer 0 uses 15 (all four scales) and
7 (the first three); layer 1 uses 7 / 3 / 1; layers 2–4 use 3 / 1, never a
bit beyond the layer's scale count. A feature flagged 1 is shown only at
its layer's most detailed scale.

`DBAL.OUT` also holds `pucScaleMaskArray` (36 bytes: 255 | 15, 240 | 7, 56,
192 | 3, 12, 48, 192 | …, an 8-bit split for 1 to 8 scales) with
`pucArrayPos` = [0, 1, 3, 6, 10, 15, 21, 28] (where each group starts),
and `s_pulAccuracyTableOrg` (49 ascending u32, the thinout accuracies).
`db_fea_init_V005` stores, per layer, the scale count (offset 0x58) and a
pointer to `pucScaleMaskArray + pucArrayPos[count − 1]` (offset 0x5c),
right before setting up the accuracy table. The masks do not fit the
features' `scaleFlag` values: with layer 0's masks (3, 12, 48, 192), its
dominant flag 15 would hide almost everything at 1:20,000 and 1:50,000.
The plain "bit *i* = scale *i*" reading fits every layer. The masks most
likely serve per-scale point thinning (an inference, not traced).

## Map colours: `mapconfig_day.xml` / `mapconfig_night.xml`

Firmware 1500's `A_HDD.frg` (`APPS/SILVER_1/RNSMIDEC/PROG`) contains a
small file system: a name directory near the start, file contents stored
plainly in the same order. Its `mapconfig_day.xml` and
`mapconfig_night.xml` are Java-preferences XML under
`Map/MapConfig`, 173 colour settings each (87 identical in both):

- `Feature/<type>/Areacolor` or `Linecolor`: Background, Ocean / Lake /
  River / Bay / Canal, Wood, Nationalpark, Citypark, City, Airport,
  Cemetery, Beach, Golfcourse, Hospital, Industry, Parkinglot, Shopping,
  Sport, University, Island, Countryborder, Railway, Ferry, elevation bands
  and more.
- `RoadNetwork/Design/Class0`…`Class4`: `Linecolor` and `Outlinecolor`
  (plus `_tollroad` and `_tunnel` variants) per road class. Day: class 0
  white with a blue outline (#f0f0f0 / #204098), class 1 yellow (#e0e010),
  class 2 pale yellow (#f8f8b0), class 3 white (#f8f8f8), class 4 grey
  (#c8c8c8), the last four with grey outlines.
- The `_tollroad` colours equal the normal ones in both palettes, so
  `eeu.si`'s `toll_road` bit changes nothing on screen. The `_tunnel`
  colours differ, but no tunnel field exists anywhere in the `eeu.mod`
  data model.
- `Labeling/Colors/Label_custom_00`…`19`: text colours. `maplabel.cfg`
  (stored right after the XMLs, "V2.0 03-july-2007") maps them to label
  types: 10–13 are city, street, ferry and area text.

`maplabel.cfg` also defines the per-country road-number label styles
(`rect_hexagon` for the German Autobahn, `shield`, `bitmap` for US routes
and so on).

## Named settings: registered with ranges, values not on disc

The native map engine in `A_HDD.frg` registers about 596
`/Map/MapConfig/...` settings at start-up. The code that does this is at
image address ≈ 0x1f3000 (file offset = image address + 0x4d9008f; the
image's ELF relocation records, at file offset ≈ 0x57d0000, resolve the
key and description string addresses). Each call passes the key (r3) and
description (r4), then a group number (r5), minimum (r6), maximum (r7), a
variable pointer (r8) and a type code (r9: 0xdd integer, 0xde other,
0xdc table). Examples:

| Setting | Range | Note |
|---|---|---|
| `scale_table` | 1,000 – 100,000,000 | type 0xdc (a table): "scale table (1:n)" |
| `Labeling/scale_city_symbol`, `scale_citycenter_poi`, `scale_city_label_*` | 0 – 29 | "starting at this scale ..." |
| `OneWaySymbols/MaxScale` | 0 – 29 | "Maximum scale in which OneWay symbols are drawn" |
| `OneWaySymbols/Distance`, `LineWidth`, `Symbol_width`/`length` | 5–50, 1–10, 0–15 | |
| `Feature/DefaultVisibilityMask` | 0 – 65,535 | "default mask of visible items" |
| `IntersectionZoom/ScaleFactorRC0`…`RC4` | 1,000 – 500,000 | auto-zoom scale per road class |
| `Fading/label_mask` / `symbol_mask` | 0 – 31 / 0 – 127 | |

The scale-type settings are indices 0–29, so the engine's internal scale
list has 30 entries (`scale_table`), of which the 13 user zoom steps are
a subset. Colour settings carry their default as a string (e.g.
`Waypoint/Calibration` "0xff627c95").

The values themselves are not in the code. The engine reads them from
`smapconfig.xml` under `data/map/`, and that file is not stored readably
in any of the 49 firmware images in `BASE/Firmware`: they all contain only
the setting names and two `smapconfig` references.

## Road-number badges: `maplabel.cfg`

`maplabel.cfg` (stored right after the colour XMLs) has 122 road-number
entries keyed by ISO country code and label type. The label type is the
`eeuz.fea` road-number class (1 E-road, 2 motorway, 3 national,
4 regional, 5 local). Each entry gives:

- a style: `rect`, `rect_frame`, `rect_roundframe`, `rect_hexagon(_ext,
  _circ)`, `shield`, `style_round_half`, `pentagon`, `rhombus`, or `bitmap`
  for US shields
- an optional regex `PATTERN` that picks the part of the number shown
  (Germany's motorway entry shows "6" for "A6", as on real signs)
- text, border and background colours, as indices into `Label_custom_NN`

Countries without an entry use `"???"`: framed white on green for E-roads,
white on blue for motorways, black on yellow for national roads, plain
black on white for regional ones, and **no badge for type 5 (local)**.
Examples: Germany's Autobahn is a white number in a blue hexagon and its
Bundesstraße black on yellow; Italy's autostrada is green
(`rect_hexagon_circ`). `research/maplabel_styles.py` holds the parsed
table.

## In the viewer

[Map Viewer Tool](Map-Viewer-Tool#palette-and-real-zoom-layers): the
mouse wheel steps through these 13 scales, the scale bar shows their
labels, "Real zoom layers" draws the table's road layer per step, the
background map uses the `eeuz.fea` rule above, and the Palette dropdown
offers Day, Night (these colours) or Custom. Day and Night are read from
the loaded firmware's two XMLs at runtime (`HmiFirmware.map_config()`,
132 settings each in firmware 6276); the copy of firmware 1500's values
is only the fallback without a firmware image.
