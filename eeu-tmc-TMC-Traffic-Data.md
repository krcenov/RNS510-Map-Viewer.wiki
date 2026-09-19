# `eeu.tmc` — TMC Traffic-Data File

**Status: 🟡 Partially cracked** · 25.8 MB · NOT_COMPRESSED · File
header and the 44-table directory decoded and validated at full scale;
the bulk per-location payload (67% of the file) not decoded.

The last "genuinely unexplored" NOT_COMPRESSED file on the disc,
cracked using ground truth found via
[`config/create_cd`](Disc-Root-Build-Script): `telemat/tmc2/
TMCCONFIG.ini` confirmed this disc's real ALERT-C/TMC conventions, and
`dbal/`'s own embedded source-file list independently confirms the real
handler is named `db_tmc.cpp` (plus a `db_tmc_deprecated.cpp` twin,
suggesting the format changed between DBAL versions).

## `eeu.mod`'s real schema for this table

[`eeu.mod`](eeu-mod-Database-Schema) names this table `"tmc file"` (74
raw strings). After the usual boilerplate, the real structure is:

```
tmc_file_header:
    no_of_location_tables
    max_segment_chain_len
    max_location_size
    location_table_headers[] -> location_table_header:
        name
        start_location
        no_of_locations
        offset_of_location_offset_table_p
        offset_of_location_offset_table_n
location_offset_tables:
    location_offset_table_p[] -> {chain_offset, start, location_p_end}
    location_offset_table_n[] -> {chain_offset, start, location_n_end}
location_chains:
    location_chains_p / location_chains_n -> segment_chains_for_one_location:
        chain_count, total_no_of_chains, no_of_internal_chains
        segment_chains[] -> segment_chain:
            start, vseg_id, side, no_of_segments
            exception: {start_exception_arm_no, start_exception_valid,
                        end_exception_arm_no, end_exception_valid}
            exploration_points[] -> exploration_point: {arm0, arm1, offset}
```

## Cracked, validated at full scale: the file header + 44-table directory

```
uint16 LE  no_of_location_tables  -- 44, exactly matching the number
                                      of directory records that follow
uint16 LE  ???                    -- 1716; position matches
                                      max_segment_chain_len, value not
                                      independently confirmed
uint16 LE  ???                    -- 240; position matches
                                      max_location_size, not confirmed

44 x 20-byte location_table_header records:
    bytes[4]   code         -- 3-char alphanumeric + NUL (e.g. "117",
                                "225", "A01", "F49") -- confirmed
                                exactly 3 characters + NUL on all
                                44/44 records
    uint32 LE  start_location?    -- position matches, not confirmed
    uint32 LE  no_of_locations?   -- position matches, not confirmed
    uint32 LE  offset_p           -- cracked (identity), see below
    uint32 LE  offset_n           -- cracked (identity), see below
```

**Validated**: the 44-record count exactly matches the header's own
`no_of_location_tables` field. `offset_p`/`offset_n` are monotonically
increasing across all 44 records (980, 105460, 209940, 452364, 838444,
..., up to 8,482,780) with `offset_n > offset_p` on every record, and
each record's own `offset_p` at or past the previous record's
`offset_n` — exactly the shape real, sequentially-allocated byte
offsets into a shared payload would have, matching `eeu.mod`'s own
field names by position exactly. Spot-checked: the bytes AT both
`offset_p[0]`=980 and `offset_n[0]`=105460 are themselves further
small, regular, non-random binary structure, not garbage/misalignment.

A real, unexplained sub-pattern: 4 consecutive tables (codes `714`-
`717`) share the exact same `start_location?` value (10001) — plausibly
sub-divisions of one larger region.

**The 44 codes are NOT the same identifier convention `telemat/tmc2/
TMCCONFIG.ini`'s own 14 Western-European countries use** (hex Country
Code + decimal LTN) — this disc's own 44 tables are a real, distinct
catalog, plausibly covering the "eeu" (East Europe) dataset's own wider
country/region footprint. Not matched against external ground truth.

## Not cracked: the bulk payload

The last table's own `offset_n` (8,482,780) leaves 17,331,222 bytes
(67% of the 25,814,002-byte body) unaccounted for by the directory
alone, consistent with this being where the real `location_chains`/
`segment_chains`/`exploration_points` data lives. A quick look at the
bytes there shows further repeating structure (a roughly-constant
2-byte value paired with a slowly, near-linearly incrementing one) but
nothing decoded into named fields.

## Reader code

`research/tmc_reader.py` — `read_tmc_directory()`.
