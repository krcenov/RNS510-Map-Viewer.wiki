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

At a given scale the layer holding it is used, and a feature is drawn
only if its `scaleFlag` has bit *i* set for that layer's *i*-th scale.
The values on the disc fit exactly: layer 0 uses 15 (all four scales) and
7 (the first three); layer 1 uses 7 / 3 / 1; layers 2–4 use 3 / 1, never a
bit beyond the layer's scale count. A feature flagged 1 is shown only at
its layer's most detailed scale.

`DBAL.OUT` also holds `pucScaleMaskArray` (36 bytes: 255 | 15, 240 | 7, 56,
192 | 3, 12, 48, 192 | …, an 8-bit split for 1 to 8 scales) and
`s_pulAccuracyTableOrg` (49 ascending u32, used with the
`FeaCoordReceiverInternal` thinout accuracy). The scaleFlag values above
do not use the 8-bit split, so `pucScaleMaskArray`'s role is open.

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
- `Labeling/Colors/Label_custom_00`…`19`: text colours. `maplabel.cfg`
  (stored right after the XMLs, "V2.0 03-july-2007") maps them to label
  types: 10–13 are city, street, ferry and area text.

`maplabel.cfg` also defines the per-country road-number label styles
(`rect_hexagon` for the German Autobahn, `shield`, `bitmap` for US routes
and so on).

## Named settings without values

The native map engine in `A_HDD.frg` declares about 590
`/Map/MapConfig/...` settings with descriptions, for example:

- `scale_table`: "scale table (1:n)"
- `Feature/DefaultVisibilityMask`: "default mask of visible items"
- `Labeling/scale_city_symbol`: "Starting at this scale, cities will be
  displayed as symbols"
- `Labeling/scale_citycenter_poi`, `scale_city_label_atcenter`,
  `scale_city_label_centered`
- `OneWaySymbols/MaxScale`: "Maximum scale in which OneWay symbols are drawn"
- `IntersectionZoom/ScaleFactorRC0`…`RC4`: auto-zoom scale per road class
- `Rendering/Pixel/Width` / `Height`: "Width [m] of a pixel"

Their values come from a settings file (`smapconfig.xml`, loaded from
`data/map/` per a format string in the engine) that has not been
extracted. They are open.

## In the viewer

[Map Viewer Tool](Map-Viewer-Tool#palette-and-real-zoom-layers): the
mouse wheel steps through these 13 scales, the scale bar shows their
labels, "Real zoom layers" draws the table's road layer per step, the
background map uses the `eeuz.fea` rule above, and the Palette dropdown
offers Day, Night (these colours) or Custom.
