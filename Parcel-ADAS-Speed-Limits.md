# Parcel ADAS Section — Speed Limits

**Status: ✅ main record decoded and validated** · `eeuz.mp0` only

Each `mp0` parcel can carry an `adas` section (located through the
[parcel header](Parcel-Header-pcl_offs): `adas_list` / `adas_cnt`) with
per-segment **speed limits**, lane counts and a built-up-area flag.
`mg1`–`mg4` have none.

Reader: `research/parcel_reader.py` — `decode_adas()`. The map viewer
reads it through `map_compressed_reader._adas_speed_limits()` and
shows it with the "Speed limits" checkbox ([Map Viewer Tool](Map-Viewer-Tool)).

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

### `adas_speed` (not decoded yet)

A second section with `Σ no_of_speed_limits` records (checked: equal in
every tile). Schema fields: `speed` (u8), `content` (`type` 3 bits,
`is_direction` 1 bit, `no_of_op_or_time` 4 bits), then optional
`time_zone_id` and `direction`. Most records are `type` 4 with opening
times, i.e. **conditional / time-dependent** limits. The condition for
`time_zone_id` being present is not pinned down: no simple rule consumed
the section exactly in every tile. The viewer ignores this section.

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

---

## Reproduce

```python
import parcel_reader as pr
blob = pr.read_parcel_blob(r"...\db\eeuz.mp0", 170360,
                           catalog=pr.read_catalog(r"...\db\eeuz.mp0"))
for r in pr.decode_adas(blob)[:5]:
    print(r)
```

`py test_parcel_reader.py` checks the fixture tile: 147 records, 60 km/h.
