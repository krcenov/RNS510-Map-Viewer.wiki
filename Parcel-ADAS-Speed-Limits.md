# Parcel ADAS Section — Speed Limits

**Status: ✅ decoded and validated** (speed limits and conditional
limits; the meaning of 4 of the 7 conditional types is still open) ·
`eeuz.mp0` only

Each `mp0` parcel can carry an `adas` section (located through the
[parcel header](Parcel-Header-pcl_offs): `adas_list` / `adas_cnt`) with
per-segment **speed limits**, lane counts and a built-up-area flag, plus
two linked sections for **conditional speed limits** (`adas_speed`) and
their **time windows** (`adas_oot`). `mg1`–`mg4` have none.

Reader: `research/parcel_reader.py` — `decode_adas()`,
`decode_adas_speed()`, `decode_adas_oot()`, `decode_adas_conditions()`.
The map viewer reads them through
`map_compressed_reader._adas_speed_limits()` and shows them with the
"Speed limits" checkbox and in click-identify ([Map Viewer Tool](Map-Viewer-Tool)).

---

## Record layout (`adas`)

Field names and order from `eeu.mod`'s schema; one variable-length record
per segment that has ADAS data, sorted by segment index.

```
u16 segIDX               segment index within the parcel
u8  content              bit1 speed_restricted
                         bits2-3 no_of_lanes_present
                         bit6 speed_restricted_rl
                         bit7 speed_restricted_lr
u8  speed_restrictions   if bit1     km/h, both directions
u8  no_of_lanes          if bits2-3
u8  no_of_speed_limits   count of this segment's records in adas_speed
u8  speed_restriction_rl if bit6     km/h, right node -> left node
u8  speed_restriction_lr if bit7     km/h, left node -> right node
u8  incity
```

The firmware (`DBAL.OUT` `db_upack_adas`) unpacks the same fields into an
8-byte in-memory record (`segIDX`, `content`, then one byte each for the
limit, lane count, number of limits, rl and lr limits).

A road has either one both-directions limit or per-direction limits.
Divided roads (motorways, boulevards) are stored as one-way carriageways
and use the per-direction fields; a per-direction value of `0` means no
limit for that direction.

`no_of_lanes` values are mostly `0x11`, `0x20`, `0x02`, … — plausibly a
lane count per direction in each nibble; **not verified**. `incity`
takes the values 0, 1, 4 (and rarely 2, 3); 1 lines up with built-up
areas (below); 4 is not explained.

---

## Conditional speed limits (`adas_speed`)

One record per conditional limit. An `adas` record's
`no_of_speed_limits` = *k* means the next *k* `adas_speed` records (in
section order) belong to that segment.

```
u8  speed            km/h (not for type 7, see below)
u8  content          bits0-2 type
                     bit3    is_direction
                     bits4-7 no_of_op_or_time   (adas_oot records)
u8  time_zone_id     if type == 4
u8  direction        if is_direction: 1 left->right, 2 right->left, 3 both
```

The presence rules come from the schema's per-field conditions in
`eeu.mod`: each optional field's descriptor carries
`(field id, operator, value)`, e.g. `time_zone_id` → (`type`, ==, 4),
`direction` → (`is_direction`, != 0), `seginfoIDext1` →
(`seginfoID_ext_count`, ≥, 1). Direction values match `DBAL.OUT`'s
`db_adasSetSpeedForSpeedLimit`: a query for direction 1 accepts records
with direction 1 or 3, direction 2 accepts 2 or 3.

### Time windows (`adas_oot`)

A record's `no_of_op_or_time` = *n* takes the next *n* `adas_oot`
records. Bit layout from the schema and `DBAL.OUT`'s
`db_get_next_op_or_time` (which unpacks exactly these fields):

```
u8  type            bits0-2 type, bits3-7 comp1..comp5 present
u16 comp1  bit3     start_hour:5  duration_hours:5  duration_minutes:6
u8  comp2  bit4     start_day:5   duration_days:3
u16 comp3  bit5     start_minute:6  start_month_or_week:6  duration_months:4
u8  comp4  bit6     duration_years:7  duration_sign:1
u16 comp5  bit7     start_year:7  duration_weeks:6  f_l_count:3
```

**The *n* records are a postfix (reverse Polish) expression.** `type`
0 = **AND** and `type` 2 = **OR** of the two previous terms; the other
types are terms:

* `type 4`: day-of-week range (`start_day`, 1 = Sunday … 7 = Saturday,
  for `duration_days`) and/or time of day (`start_hour`, plus
  `start_minute` from comp3 when present, for `duration_hours` /
  `duration_minutes`).
* `type 3`: date range: months (`start_month_or_week` 1–12 for
  `duration_months`), or a week-based rule (`duration_weeks`,
  `f_l_count`, …) whose exact semantics are **not decoded**.
* `63` / `127` are "unset" values (the firmware's own defaults).

Examples, decoded:

| tile | limit | expression | reads as |
|---|---|---|---|
| 114988 (S. Poland) | 60 (base 50) | `[23:00 +1h] [00:00 +5h] OR` | 23:00–05:00 |
| 9400 | 40 (base 50) | `[day 2 +5] [07:00 +14h] AND` | Mon–Fri 07:00–21:00 |
| 130080 (Finland) | 80 (base 100) | `[month 11 +2] [month 1 +3] OR` | Nov–Dec or Jan–Mar |
| 69284 | 30 (base 40) | 11 records: 6 terms, 3 ANDs, 2 ORs | Sat, Mon–Fri, Sun 07:00–21:00 |

### Conditional types

The firmware passes `type` through without interpreting it, so the
meanings below come from the data (counts over every `mp0` tile):

| type | records | typical | evidence | meaning |
|---:|---:|---|---|---|
| 4 | 600,329 | 60 km/h **above** base 50, 23:00–05:00, central Poland | Polish law: built-up areas 50 by day, 60 at night; only type with `time_zone_id` | ✅ **time-dependent** |
| 5 | 36,813 | 80 km/h below base 100, Nov–Mar, 61–64°N | Finland's winter speed limits | ✅ **seasonal** |
| 1 | 11,444 | 30 km/h below base, mostly Mon–Fri daytime windows | school-zone shape, but also some night windows | ❓ |
| 2 | 23,364 | lower, no time window; motorway 130→80 or 130→110 | the pattern of wet-weather limits (DE "bei Nässe" 80, IT 130→110 in rain) | ❓ likely wet weather |
| 3 | 14,473 | lower, no time window; e.g. 140→70, 130→60 | | ❓ |
| 0 | 65,139 | lower, mostly no time window; 90→70/50, 50→40/30 | | ❓ |
| 7 | 23,398 | `speed` byte 0–5 (not km/h), no direction; motorways, usually with no fixed base limit; Zürich, Stockholm, Ruhr | variable-sign motorways | ❓ |

---

## Validation

* **Every `mp0` tile (194,705; 177,158 with ADAS):** records fill the
  section exactly (allowing the 2 trailing bytes described on the
  [parcel header](Parcel-Header-pcl_offs) page), every `segIDX` is a real
  segment, `segIDX` is strictly increasing, and
  `Σ no_of_speed_limits = adas_speed_cnt`.
* **Values are real km/h limits:** both-direction values are 20–130 in
  steps of 10, dominated by 50 / 90 / 60 / 70 / 80; per-direction values
  reach 110 / 120 / 130 / 140 (motorway carriageways).
* **Built-up flag:** `incity = 1` → median 50 km/h (mostly 50 / 30 / 40);
  `incity = 0` → median 90 km/h (mostly 90 / 100 / 70 / 80).
* **Road rank (`eeu.si`):** median limit 50 (rank 1), 60 (rank 2),
  70 (rank 3), 90 (rank 4).
* **Known roads:**

  | road | decoded | legal limit |
  |---|---|---|
  | Trakia motorway (A1), Bulgaria | 140 per direction | 140 (BG motorways) |
  | M1, Budapest | 130 per direction | 130 (HU motorways) |
  | Sofia arterial roads | mostly 50 | 50 (BG built-up) |
  | Bersenevskaya embankment, Moscow (fixture tile 170360) | 60 | 60 (RU built-up) |

* **Coverage:** ADAS limits exist on ranked roads only. In sampled city
  and motorway areas, 83–100% of arterial/motorway segments have a
  limit; local (rank 0) streets have none.
* **Conditional limits, every `mp0` tile:** `adas_speed` and `adas_oot`
  fill their sections exactly and the counts chain with no remainder
  (`Σ no_of_speed_limits` = `adas_speed_cnt`,
  `Σ no_of_op_or_time` = `adas_oot_cnt`): 33,106 tiles, 771,345
  segments, 0 errors. All **647,846** time-window expressions are valid
  postfix expressions (0 invalid).

---

## Reproduce

```python
import parcel_reader as pr
blob = pr.read_parcel_blob(r"...\db\eeuz.mp0", 170360,
                           catalog=pr.read_catalog(r"...\db\eeuz.mp0"))
for r in pr.decode_adas(blob)[:5]:
    print(r)
```

```python
blob = pr.read_parcel_blob(r"...\db\eeuz.mp0", 114988,
                           catalog=pr.read_catalog(r"...\db\eeuz.mp0"))
for seg, conditions in pr.decode_adas_conditions(blob).items():
    print(seg, conditions)
```

`py test_parcel_reader.py` checks both fixture tiles: 170360 (147 ADAS
records, 60 km/h) and 114988 (10 conditional limits, 60 km/h 23:00–05:00).
