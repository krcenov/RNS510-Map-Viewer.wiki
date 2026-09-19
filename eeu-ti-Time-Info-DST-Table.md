# `eeu.ti` — Time-Info / DST Rule Table

**Status: 🟡 Partially cracked** · 485 bytes · NOT_COMPRESSED · Record
framing and grouping cracked and confirmed against real cross-file
content; the field carrying the actual transition-date/duration data is
not decomposed into individual named fields.

The real "timeinfo" table [`eeu.cny`](eeu-cny-County-Catalog)'s own
`timeinfo_id` field points into — `eeu.cny`'s previously "plausible, not
independently confirmed" identification is now confirmed directly. Only
17 records — small enough to fully hand-inspect in one pass.

## Record format

94-byte header (record count 17 read straight from the header), then
exactly **17 fixed 23-byte records**:

```
uint16 LE  timeinfo_id  -- 1-13, CONFIRMED to match eeu.cny's own
                            timeinfo_id range exactly (see below);
                            NOT a per-record primary key — multiple
                            physical records can share one value
uint16 LE  ???           -- eeu.mod's real field name: timezone,
                            position cracked, meaning not cracked (see
                            below)
uint8      seqnr         -- a clean 0, 1, 2 sub-entry counter within one
                             timeinfo_id group
bytes[18]  ???           -- 14 more named fields (typeofentry,
                            startyear, monthorweek, flcount, startday,
                            starthour, startminute, durationnegative,
                            durationyears, durationmonths,
                            durationweeks, durationdays, durationhours,
                            durationminutes) — not decomposed into
                            individual fields this session
```

## Grouping — cracked: `timeinfo_id` is a real one-to-many key

17 physical records cover only 13 distinct `timeinfo_id` values:
`timeinfo_id=1` has 3 sub-records (`seqnr` 0, 1, 2); `timeinfo_id=3` has
3 sub-records; every other value (2, 4-13) has exactly 1 sub-record each
(`3 + 3 + 11×1 = 17`, exact). The unresolved `timezone` field is constant
within each group — consistent with it being a real per-group attribute.

## Cross-validated exactly against `eeu.cny`'s own `timeinfo_id` distribution

The 2 values with rich 3-sub-record groups here (1 and 3) are exactly
the 2 most common values in [`eeu.cny`](eeu-cny-County-Catalog)'s own
`timeinfo_id` field:

| `timeinfo_id` | `eeu.cny` counties | `eeu.ti` sub-records |
|---|---|---|
| 1 | 1,674/2,326 (72%) | 3 (rich) |
| 3 | 398/2,326 (17%) | 3 (rich) |
| 2, 4-13 | 2-180 each | 1 each (simple) |

This is an exact, non-coincidental correspondence — the two heavily-used
"default" time-info profiles are exactly the two with real, detailed
sub-schedule data — and closes the loop `eeu.cny`'s own page left open:
`timeinfo_id` really is a genuine foreign key into this real,
independently-verifiable table, not a guess.

## Record shapes — cracked (structural pattern), not decomposed into named fields

Every record's `bytes[5:23]` falls into one of 2 clean shapes:

- **"Real entry"** (14/17 records — both `seqnr=0`/`seqnr=1` records in
  each rich group, and all 11 singleton records): `byte[5] = 0x79`. The
  11 singleton records additionally share an *identical* 18-byte tail —
  every rare/simple `timeinfo_id` profile carries the exact same
  "no extra schedule" default payload, differing from each other only in
  `timeinfo_id` and the unresolved `timezone` field.
- **"Terminator"** (the 2 `seqnr=2` records, one per rich group):
  `byte[5] = 0x2a`, every other byte in `bytes[5:23]` is zero —
  consistent with a list-terminator or count marker, not independently
  confirmed.

## Plausible (untested) interpretation: a DST transition-rule table

From the schema's own field names: `eeu.ti` is likely a real **Daylight
Saving Time (DST) transition-rule table**. The field list
(`startyear`/`monthorweek`/`startday`/`starthour`/`startminute` = when a
transition happens; `durationnegative`/`durationyears`/.../
`durationminutes` = how far the clock shifts, and in which direction)
matches the classic shape of a DST rule (e.g. POSIX TZ rules or Windows
`TIME_ZONE_INFORMATION`, which also encode transition dates as
day-of-week + week-of-month). A real DST profile needs exactly 2 rules —
"spring forward" and "fall back" — which is exactly the `seqnr=0`/
`seqnr=1` pair found in both rich groups, with `seqnr=2` as a
count/terminator record.

**Not verified byte-by-byte**: the "real entry" tail bytes weren't
decomposed into individual fields this session, and the `timezone`
field's own values (1300, 1400, 1400, 1500, ..., 2400 — stepping by ~100
per group rather than resembling a real UTC offset) weren't explained.
More likely an internal catalog index/offset than a literal timezone
value.

## Reader code

`research/ti_reader.py` — `read_ti()`.
