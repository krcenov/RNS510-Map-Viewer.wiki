# `eeu.stt` — State/Region Catalog

**Status: ✅ Cracked and validated at full scale against real geography
AND real cross-file content** · 79 KB · NOT_COMPRESSED

The real "state" table — sub-national regions/cantons/provinces, one
level above [`eeu.cny`](eeu-cny-County-Catalog)'s counties.
`eeu.cny`'s own `state_id` field (cracked earlier, via
[`eeu.mod`](eeu-mod-Database-Schema)) is a foreign key straight into this
file — this page closes that loop.

## Record format — cracked, validated at full scale (691 records)

94-byte header (record count 691 read straight from the header), then
exactly **691 fixed 114-byte records**. Every byte range was checked
across the whole file (not sampled) for "always zero" vs. real content,
giving an exact, unambiguous layout:

```
uint16 LE  state_id    -- ascending 0-690, primary key
bytes[22]              -- always zero (691/691) -- eeu.mod's zoneID/
                          start_countyID/end_countyID/cover/bbox fields,
                          unpopulated -- the SAME pattern already found
                          in eeu.cny's own analogous region
bytes[36]  name        -- NUL-padded, in the parent country's own
                          language (matching eeu.ctr's own convention)
uint8      country_id  -- CRACKED, see below
bytes[53]              -- always zero (691/691) -- eeu.mod's
                          alpha_counties/countyID fields, unpopulated
```

## `name` — real sub-national divisions, named in the parent country's own language

Confirmed directly: `KRITI` (Crete, Greece), `GENÈVE`/`WALLIS`/`TICINO`
(3 real Swiss cantons, German/French as `eeu.ctr` itself uses for that
country), `VALLE D'AOSTA`/`PIEMONTE`/`LIGURIA` (3 real Italian regions).

## `country_id` — a real foreign key into `eeu.ctr`'s own row order (a 3rd distinct country-numbering scheme on this disc)

Validated exactly against all 691 records, zero anomalies. Brute-force
checked against [`eeu.cal`](eeu-cal-Country-Names)'s
alphabetical-by-ISO-rank `country_id` first and found **no** matching
byte offset at all; checked instead against `eeu.ctr`'s own literal row
position and found an exact match:

| `country_id` | `eeu.ctr` row | Real country |
|---|---|---|
| 0 | 0 | `SCHWEIZ` (Switzerland) |
| 2 | 2 | `ITALIA` (Italy) |
| 13 | 13 | `ELLADA` (Greece) |

Extended to the full file: every one of 691 records' `country_id`
decodes to a real `eeu.ctr` country, summing to exactly 691 with zero
unmapped values. Sanity-check counts per country are plausible (Vatican
City=1, San Marino=1, Liechtenstein=2 — microstates; Turkey=81 — many
provinces), with one unexplained outlier (Latvia=119, surprisingly high
relative to similarly-sized countries — not independently resolved).

**This is now the third distinct country-numbering scheme confirmed on
this disc** — alongside [`eeu.cal`](eeu-cal-Country-Names)'s
alphabetical `country_id` and `eeu.cty`'s own coarser per-country tag
(see [`eeu.cty`](eeu-cty-and-Place-Search)). Every table that references
a country on this disc uses its own locally-consistent scheme, not one
shared space.

## Cross-validated against `eeu.cny`'s own `state_id` field — full set equality, not just spot checks

[`eeu.cny`](eeu-cny-County-Catalog)'s 691 distinct `state_id` values are
the exact same *set* as this file's own 691 `state_id` values (both
`{0, ..., 690}`, verified by direct set comparison). 3 individual
spot-checks, each independently correct:

| `eeu.cny` county | `state_id` | `eeu.stt` state | `country_id` | Real country |
|---|---|---|---|---|
| `CHANIA` (Crete) | 0 | `KRITI` | 13 | Greece |
| `IMPERIA` (Liguria) | 39 | `LIGURIA` | 2 | Italy |
| `SION` (Valais) | 4 | `WALLIS` | 0 | Switzerland |

All exactly right — `eeu.cny`'s `state_id` really is a genuine foreign
key into this real, independently-verifiable table, not a guess.

## Reader code

`research/stt_reader.py` — `read_stt()`.
