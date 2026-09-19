# `eeu.cny` — County Catalog

**Status: 🟡 Cracked (structure + content identity); 2 numeric fields not
fully explained** · 400 KB · NOT_COMPRESSED

A real sub-national administrative catalog — one level below
[`eeu.cal`](eeu-cal-Country-Names)'s countries, one level above
[`eeu.cty`](eeu-cty-and-Place-Search)'s cities/localities. Previously
entirely unexamined — only a candidate 176-byte record size had been
derived from the shared header fields (see
[Header Trailer Fields](Header-Trailer-Fields)).

## Record format

94-byte header (record count 2,326 read straight off its own header
field), then exactly **2,326 fixed 176-byte records** — **validated at
full scale**: every record parses cleanly, zero exceptions.

```
uint16 LE  index       -- plain ascending 0..2325
uint16 LE  region_id   -- see below
bytes[26]              -- always zero
bytes[36]  name        -- NUL-padded
uint8      level       -- see below
bytes[109]             -- always zero
```

## `name` — real administrative divisions

Confirmed directly, not just plausible-looking. The first 5 records alone
are `CHANIA`, `RETHYMNO`, `IRAKLEIO`, `LASITHI` — the 4 real prefectures
of Crete, Greece, in their real west-to-east geographic order — followed
immediately by `IMPERIA`, a real Italian province in Liguria. Further
records include:

- All 8 real provinces of Piedmont, Italy: `TORINO`, `CUNEO`, `ASTI`,
  `ALESSANDRIA`, `BIELLA`, `VERCELLI`, `NOVARA`, `VERBANO-CUSIO-OSSOLA`.
- Real districts of the Swiss canton **Valais**: `MONTHEY`,
  `SAINT-MAURICE`, `MARTIGNY`, `ENTREMONT`, `CONTHEY`, `SION`, `HERENS`,
  `SIERRE`, `LEUK`, `VISP`, `BRIG`.
- Real districts of **Vaud**: `NYON`, `MORGES`, `LAUSANNE`, `AIGLE`, ...
- Real districts of **Fribourg**: `LA SARINE`, `LA GRUYÈRE`, `LA GLÂNE`,
  `SENSE`, ...

## `region_id` — groups counties into their real region/canton/province

Not a country reference — [`eeu.cal`](eeu-cal-Country-Names)/
[`eeu.cat`](eeu-cat-Country-Bounding-Boxes)'s own `country_id` tops out at
34; this reaches 690, a genuinely finer-grained identifier one level
between country and county.

Validated directly: every county with `region_id=4` is a real Valais
district; `region_id=6` is Vaud; `region_id=8` is Fribourg; `region_id=3`
groups Piedmont's 8 provinces; `region_id=39` groups Liguria's (Imperia,
Savona). **691 distinct values** total — plausible for ~34 countries'
real regional/cantonal subdivisions (Italy alone has 20 real regions
further split into ~107 provinces; Switzerland has 26 cantons with
further district splits).

Not allocated in the file's own record order — the first-seen sequence
(by increasing `index`) is `0, 39, 3, 1, 4, 2, 5, 6, ...`, not
`0, 1, 2, 3, ...` — and records sharing one `region_id` aren't necessarily
contiguous (Liguria's two members, Imperia and Savona, are 11 records
apart with unrelated Swiss/Italian counties in between). An opaque id
assigned elsewhere in the source database, referenced here in whatever
order the file's own real geographic clustering happens to produce.

## `level` (byte 66) — not fully cracked

Range 1–13, heavily skewed: `1` alone covers 1,674/2,326 (72%) of all
records; `3` is next-most-common (398, 17%); the rest are rare (2–180
records each).

**Confirmed characterized**: constant within 681/691 (98.6%) of
`region_id` groups — clearly tied to the same region/hierarchy concept
`region_id` encodes, not an independent per-county property. The 10
exceptions cluster at the highest `region_id` values (679–690) and
weren't investigated further.

**Hypotheses tested and refuted**:
- A direct country reference — doesn't match `eeu.cal`/`eeu.cat`'s
  numbering, and the same `level` value recurs across clearly different
  real countries (both Italian and Swiss counties commonly show `level=1`).
- A count of that county's own child localities in `eeu.cty` — real
  sub-locality counts for 5 sample counties (Chania/Rethymno/Irakleio/
  Imperia/Torino: 15/6/35/8/31) don't relate to their `level` values
  (3/3/3/1/1).

A plausible, untested idea: some kind of real administrative-depth
indicator, since European countries genuinely differ in how many admin
levels sit between "country" and "county" (e.g. Greece's nomoi vs. a
Swiss canton's own districts) — `level=3` uniformly on the 4 (real,
single-level) Greek prefectures sampled is at least consistent with this,
not proof of it.

## Practical use

Combine with [`eeu.cal`](eeu-cal-Country-Names)/
[`eeu.cat`](eeu-cat-Country-Bounding-Boxes) for a 3-level administrative
hierarchy (country → region → county), and with
[`eeu.cty`](eeu-cty-and-Place-Search) for the 4th level down (city/
locality) — though the exact cross-file key linking a `region_id` back to
a specific country_id wasn't recovered this session.

## Reader code

`research/cny_reader.py` — `read_cny()`.
