# `eeuz.fea` — Background Map Features

**Status: ✅ Cracked** · 553 MB · FEATURE_COMPRESSED

`eeuz.fea` holds the background map: seas, lakes, rivers, forests, parks,
built-up areas, islands, airports, national borders and railways, each with
its multi-language names. It is also the reason no road tile ever showed a
lake or a coastline, because none of that is stored in the road files.

Everything below has been checked on every parcel of every layer. All
816,282 non-empty parcels (5.53 million features) decode to exactly their
stored length, and every coordinate falls inside its own parcel.

Reader: `research/feature_reader.py` (`FeaFile`). The viewer draws it as
"Land & water" ([Map Viewer Tool](Map-Viewer-Tool#land--water-background-map)).

## File layout

```
0x00   80-byte Siemens header (same template as MAP_COMPRESSED)
0x58   u32 BE  layer count (5)
0x5C   8 bytes, not decoded
0x64   5 x 84-byte MapHeader records, one per detail level
...    per-layer parcel directories and zlib/raw parcels
```

All numbers are **big-endian**. Coordinates are in units of 1/100,000
degree, the same unit as the road tiles.

### MapHeader (84 bytes per layer)

The field names come from the `feature` block of
[`eeu.mod`](eeu-mod-Database-Schema). Every field is a 4-byte signed
integer.

| Offset | Field | Meaning |
|---|---|---|
| 0 | `min_long`, `min_lat`, `max_long`, `max_lat` | the grid's bounding box (`db_cover`) |
| 16 | `parcel_width`, `parcel_height` | cell size in map units |
| 24 | `parcel_cnt_x`, `parcel_cnt_y` | grid size |
| 32 | `parcel_norm_x`, `parcel_norm_y` | local coordinate range per cell |
| 40 | `feaType` | 0 on layer 0, 190 on the others (meaning unknown) |
| 44 | `scaleCnt` | number of `scales` used |
| 48 | `scales[8]` | display scales this layer serves |
| 80 | `offset` | file offset of this layer's parcel directory |

The five layers on the reference disc:

| Layer | Cell (map units) | Grid | Norm | Scales | Directory at |
|---|---|---|---|---|---|
| 0 | 16,000 × 8,000 | 1363 × 717 | 16,000 × 8,000 | 50, 100, 200, 500 | 520 |
| 1 | 20,000 × 15,000 | 1091 × 382 | 50,000 × 50,000 | 1000, 2000, 5000 | 306,299,567 |
| 2 | 100,000 × 75,000 | 219 × 77 | 50,000 × 50,000 | 10000, 20000 | 529,687,381 |
| 3 | 400,000 × 200,000 | 270 × 85 | 50,000 × 50,000 | 50000, 100000 | 546,882,714 |
| 4 | 500,000 × 500,000 | 216 × 34 | 50,000 × 50,000 | 200000, 500000 | 551,614,306 |

The scales × 100 are map scale denominators (layer 0 = 1:5,000 – 1:50,000);
how the head unit uses them per zoom step is on
[Zoom Levels and Detail](Zoom-Levels-and-Detail).

Layers 0–2 cover Europe (−21.25° to 196.8° E, 32.7° to 90° N). Layers 3–4
cover a much larger box.

### Parcel directory

The directory is `parcel_cnt_x × parcel_cnt_y` records of 12 bytes,
`ParcelHeader{offset, byteCnt, byteCntZip}`. It is **a plain row-major
spatial grid**: record `iy * parcel_cnt_x + ix` is cell (`ix`, `iy`),
counted from the south-west corner. Plotting which cells are non-empty
draws the map of Europe, with the Mediterranean, Black Sea and Caspian
left empty.

- `byteCntZip == 0`: the cell is empty. Empty cells repeat the previous
  offset, which is why so many records looked identical.
- `byteCntZip == byteCnt`: the parcel is stored **uncompressed**. These
  are the "non-zlib gaps" between entries that earlier scans tripped over.
- Otherwise the parcel is one zlib stream of `byteCntZip` bytes that
  inflates to `byteCnt`.

## Parcel content

```
u32 feaCnt
feaCnt x FeatureDataHeader record:
    u8  category      1 line, 2 polygon, 4 point, 8 road, 16 label
    u8  type          what the feature is (table below)
    u8  style         draw style (see below)
    u8  scaleFlag     bit i set = shown at the layer's scales[i] (15 = all four);
                      scales x 100 = map scale 1:n, see Zoom Levels and Detail
    u8  lenAtt        attribute length
    u8  nameCnt       number of names
    u16 lenName       total length of the name block
    u32 feaPointCnt
    attribute[lenAtt]
    names[lenName]    nameCnt x [u8 language][u8 length][UTF-8 text]
    points[feaPointCnt] x (i16 dx, i16 dy)
```

The schema lists `lenName_1` / `lenName_2` as two 1-byte fields. They are
really the high and low bytes of one 16-bit length: the Sea of Japan's 25
names take 399 bytes. Language indices are the
[`eeu.abc`](eeu-abc-Alphabet-and-Languages) language table.

### Attributes by category

| Category | `lenAtt` | Fields |
|---|---|---|
| line (1) | 6 | `feaPriority`, `feaDimension`, `labelPoint` (2 × i16) |
| polygon (2) | 10 | `feaPriority`, `feaDimension`, `labelPoint`, `centrePoint` |
| road (8) | 3 | `segRank`, `segClass`, `segLandMark` |
| label (16) | 4 | `label_type`, packed `rank` / `name_type`, … |

**Road-number labels** (category 16, type 195). The 4 attribute bytes
decode as follows:

| Byte | Meaning |
|---|---|
| 0 `label_type` | bits 2–4: route class (1 E-road, 2 motorway, 3 national, 4 regional, 5 local); bits 5–7: importance group 1–4 (higher groups also appear on coarser layers); bits 0–1: a variant, not decoded |
| 1 | `rank` in bits 0–1 (`name_type`, bits 2–4, is almost always 0) |
| 2 | always 0 |
| 3 `vcountryID` | [`eeu.ctr`](eeu-ctr-Country-Table) country index |

The classes check out against the names: E-65 / E-75 are class 1; A1,
M3, RA6 are class 2; SS, SH, DN roads class 3; SP, SR class 4; plain
numbers class 5. The country index also checks out: labels with byte 3 = 2
average 12.4 E 42.6 N (Italy, `SP…`), = 8 Germany (`B…`, `K…`),
= 19 Bulgaria, = 20 Romania (`DN…`), = 31 Turkey (`D-400`).

A label's points are **candidate positions** scattered along the road,
not a path (one part, unordered). The viewer uses them for route
shields.

**Overview roads** (category 8, type 190; layers 1–4): `segRank` 1–4,
`segClass` 0–9 and `segLandMark` 0 or 5. They duplicate the coarse road
layers, so the viewer doesn't draw them.

`labelPoint` and `centrePoint` use the same local coordinates as the
points. `0x8000` in either half means "none". For built-up areas,
`feaDimension` is a 0–2 size class.

### Coordinates

```
x, y   = running int16 sums of (dx, dy)        # 16-bit wrap-around, first entry absolute
lon    = min_long + (ix + 0.5) * parcel_width  + x * parcel_width  / parcel_norm_x
lat    = min_lat  + (iy + 0.5) * parcel_height + y * parcel_height / parcel_norm_y
```

Local coordinates are relative to the **parcel centre** and span exactly
±norm/2. Every parcel's first feature is usually the land polygon (type 11),
which on layer 0 is the box (8000, −4000) → (−8000, −4000) →
(−8000, 4000) → (8000, 4000), i.e. the whole cell. The sums must wrap
at 16 bits on layers 1–4, as the head unit's own `getCoordinates()` does.

**Multi-part features**: a `(0, 0)` delta after the first point ends one
piece, and the next delta moves to the start of the next piece without
drawing. This matches `getCoordinates()`'s `(0,0)` terminator rule (see
[DBAL Decompilation](DBAL-Decompilation-and-dbal.py)). Polygon pieces are
separate rings with the same winding, not holes. Roads, rivers and railways
use this a lot; joining the pieces draws long false straight lines.

Checked against reality in central Sofia: Lake Ariana's label point decodes
to 42.6901 N 23.3375 E, and Doktorska Gradina's to 42.6955 N 23.3350 E. Both
are within about 100 m of the real places. Coastlines and rivers line up
with the [`eeuz.mp0`](MAP_COMPRESSED-Container-Format) roads in the viewer.

## Feature types

These types were named from the features' own names and from where they
fall on the map. The firmware's Java layer has no enum for them.

| Type | Category | Meaning | Example names |
|---|---|---|---|
| 10 | polygon | national / nature park | PARCO NAZIONALE DELL'ASPROMONTE |
| 11 | polygon | land (names are single digits) | |
| 12 | polygon | regional park | PARCO DELL'OGLIO NORD |
| 14 | polygon | forest | SILA GRANDE, ZAPADEN |
| 35 | polygon | built-up area (towns, every language) | SOFIA / SOFIE / SZÓFIA … |
| 55 | polygon | park | BORISOVA GRADINA |
| 75 | polygon | lake / reservoir | PANCHAREVO, ATATÜRK BARAJI |
| 80 | polygon | harbour / bay | NEUER HAFEN, HALIÇ |
| 90 | line, polygon | river / canal | KARASU ÇAYI |
| 95 | line, polygon | watercourse (unnamed) | |
| 110 | polygon | island | STRONGYLI, DRYONISI |
| 125 | polygon | sea | SUOMENLAHTI / FINSKI ZALIV … |
| 150 | polygon | airport | FLUGHAFEN GRAZ |
| 155 | line | airport runways / outline | |
| 183 | line | national border | |
| 190 | road | overview road (layers 1–4) | 514, 58 |
| 195 | label | road number label | R504 |
| 200 | line | railway | |
| 201 | polygon | hospital | (unnamed) |
| 202 | polygon | parking area | (unnamed) |
| 203 | polygon | parking garage | (unnamed) |
| 204 | polygon | golf course | CESENATICO GOLF CLUB |
| 206 | polygon | shopping centre | (unnamed) |
| 207 | polygon | commercial / industrial area | (unnamed) |
| 208 | polygon | university / school | (unnamed) |
| 210 | polygon | sports complex | (unnamed) |
| 211 | polygon | cemetery | (unnamed) |
| 214 | polygon | beach | (unnamed) |

### Naming the unnamed area types

Types 201–214 carry no names. They were identified by which POI
categories (`EDB/POI/POI.DB3`) fall inside their polygons, over 60,000
random layer-0 parcels. The control types confirm the method: 70% of golf
courses contain a "golfing" POI, airports contain "airport" POIs, and
parks contain "park" POIs.

| Type | Polygons | Strongest POI category inside | POI names inside, e.g. |
|---|---|---|---|
| 201 | 650 | hospitals (80%) | |
| 202 | 1,317 | parking (67%) | |
| 203 | 63 | parking (27%) | PARKHAUS …, TIEFGARAGE …, FRANKFURT-TERMINAL 1-P1 |
| 206 | 602 | shopping centers (71%) | |
| 207 | 8,531 | restaurants, gas station, shopping centers (~10% each) | LIDL, ALDI, SHELL, MCDONALD'S (MCDRIVE) |
| 208 | 280 | education (78%) | |
| 210 | 409 | sports complexes (62%) | |
| 211 | 1,517 | cemetery (75%) | |
| 214 | 399 | park (16%) | SPIAGGIA DI …, ПЛЯЖ, RÅGELEJE STRAND |

For unnamed areas, `labelPoint` is simply a boundary vertex, not an
interior point.

### Draw order: the `style` byte

`style` is a per-type draw style, e.g. 45 forest, 46 built-up area,
48 park, 63 lake, 64 river, 3 island, 1 sea. **The same value + 70**
(113, 115, 118, 133, 73, …) appears to mark a second level: a feature
lying on an island. This is confirmed for islands themselves: style 3
islands are sea islands (all 111 in the Cyclades), and style 73 islands sit
in lakes and rivers (662 of 677 in the Finnish lake district). For forests,
parks and lakes it is inferred from the same +70 pattern. Sea polygons cover
islands completely, so a working paint order (the viewer's) is:

1. sea → islands → land cover → rivers → lakes, for styles below 70
2. the same order again for styles of 70 and above

## What is still open

- Type 95 ("watercourse"): too few POIs fall inside it to confirm.
- The label variant bits (byte 0, bits 0–1) and what the overview roads'
  `segClass` / `segLandMark` values mean.
- `feaType` (0 vs 190) and the 8 bytes at 0x5C.

## Correction of earlier conclusions

Earlier sessions concluded that the directory was a hash table and that
the file stored no absolute positions. Both conclusions were wrong:

- **"Hash table, not spatial."** The directory was read from byte 80, but
  it starts at byte 520 (the layer-0 record's `offset`). Read 440 bytes
  out of phase, the records looked rotated and inconsistent, and the empty
  cells' repeated offsets looked like hash collisions.
- **"No absolute anchor in the file."** The anchor is the parcel's grid
  cell. `getCoordinates()` starts its accumulators at (0, 0) because local
  coordinates are relative to the parcel centre, which the caller knows
  from the cell index.
- The "4 directory tables T1–T4" are layers 0, 1, 3 and 2. The "weak 5th
  candidate at EOF" is layer 4.
