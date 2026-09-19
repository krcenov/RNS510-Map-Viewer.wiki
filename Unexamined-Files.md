# Unexamined Files

**Status: ⚪ Not examined.** This 1 file (`eeu.tmc`) has never had any
reverse-engineering attempted on its actual content. This page is a
cheap first look — the shared header's now-cracked fields, a size
comparison, and honest speculation clearly labeled as such — to save a
future session some setup time.

(`eeu.abc`, `eeu.aff`, `eeu.cal`, `eeu.cat`, and `eeu.cny`, previously
listed here, are now cracked — see
[Alphabet/Languages](eeu-abc-Alphabet-and-Languages),
[Affix Table](eeu-aff-Affix-Table),
[Country Names](eeu-cal-Country-Names),
[Country Bounding Boxes](eeu-cat-Country-Bounding-Boxes), and
[County Catalog](eeu-cny-County-Catalog) — `.cal`'s, `.cat`'s, and
`.cny`'s derived record-size candidates below all turned out exactly
right. Investigating `eeu.aff`'s header led to cracking 3 more fields
shared by every NOT_COMPRESSED file's header — see
[Header Trailer Fields](Header-Trailer-Fields) — used below to derive
real record-size candidates for the remaining still-unexamined files.
`eeu.mod`, also previously listed here, turned out **not** to be a data
file at all — it's the disc's own schema dictionary, and cracking it is
now the single biggest lead for every file remaining on this page — see
[Database Schema](eeu-mod-Database-Schema) and the per-file notes below.
`eeu.pcl`, the one file `eeu.mod` couldn't identify at all, is also now
cracked — not through `eeu.mod`, but through the disc's own `files.cfg`
— see [Phoneme Cluster List](eeu-pcl-Phoneme-Cluster-List). `eeu.pmc`/
`eeu.pmm`, previously listed here as "not clean at k=0..4", are now
cracked too — the real wraparound multiple was just larger (k=62) than
the small search range originally tried — see
[Postal-Code Merge Tables](eeu-pmc-Postal-Code-Merge-Tables). `eeu.pmp`,
`eeu.pol`, and `eeu.pot`, previously listed here as confirmed-empty with
no further write-up, now have a full page reconstructing their intended
design from `eeu.mod`'s schema — see
[Postal-Code Files (Empty)](eeu-pol-pot-pmp-Postal-Code-Empty-Files).
`eeu.si`, whose 8-byte derived record size below was already exact, is
also now partially cracked — see
[Segment Classification Table](eeu-si-Segment-Classification-Table),
which also corrects this page's own "strong lead for `eeu.rd`'s
`bytes[1:5]`" claim below — that cross-reference doesn't hold up.
`eeu.stt`, previously the top "worth investigating first" candidate
below, is now fully cracked — see
[State/Region Catalog](eeu-stt-State-Region-Catalog), which also closes
the loop on `eeu.cny`'s own `state_id` field. `eeu.ti`, the last
remaining "worth investigating first" candidate, is now partially
cracked — see
[Time-Info / DST Rule Table](eeu-ti-Time-Info-DST-Table), which closes
the loop on `eeu.cny`'s own `timeinfo_id` field.)

## They all share the same known container

Every one of these starts with the identical 94-byte `SIEMENS`/
`(C) SIEMENS AG` NOT_COMPRESSED header already cracked for
[`eeu.rd`](eeu-rd-Road-Routing-Graph)/[`.il`](eeu-il-Name-Intersection-Index)/
[`.iof`](eeu-iof-Parallel-Road-Array)/[`.typ`](eeu-typ-Street-Type-Dictionary)/
[`.ctr`](eeu-ctr-Country-Table)/[`.cty`](eeu-cty-and-Place-Search) — so the
outer container is a known quantity for all of them, including 3 more
fields in the header's own tail ([full write-up](Header-Trailer-Fields)):

| File | Size | `file_type` | `record_count_lo16` | Derived record size | [`eeu.mod`](eeu-mod-Database-Schema) schema table |
|---|---|---|---|---|---|
| `eeu.tmc` | 25.8 MB | 16 | 0 | — (variable-length? see below) | `"tmc file"` (74 fields) |

Every remaining file's real table name and full field count is now known
from `eeu.mod` — none of these are actually unidentified anymore, only
un-opened. `research/mod_reader.py`'s `extract_blocks()` prints each
table's ordered field-name list directly and is the fastest way to start
any of the entries below (know what you're looking for before guessing at
byte offsets).

## Files whose original speculation was superseded by `eeu.mod`

- **`eeu.pmc`/`.pmm`** were originally guessed to be a POI
  ("point of interest") file family based on the shared `pm` prefix and
  the firmware's own `EDB/POI/*.db3` convention. `eeu.mod`'s schema
  already showed this was wrong — real postal-code list variants
  (`postalcodeListMergeCity`/`postalcodeListSeparate`) — and both files
  are now fully cracked: fixed 4-byte records (the real wraparound
  multiple needed `k=62`, not the small `k=0..4` range tried here), and
  the content is a provable placeholder identity array, confirming these
  are siblings of the three confirmed-empty `.pmp`/`.pol`/`.pot` files —
  see [Postal-Code Merge Tables](eeu-pmc-Postal-Code-Merge-Tables).
- **`eeu.pmp`/`.pol`/`.pot`** were confirmed empty early on but never
  given a full write-up; `eeu.mod`'s schema reconstructs each one's
  intended design (`.pot` uses the identical character-trie field
  template as `eeuz.rt`/`.ct`; `.pol` is a postalcode+lat/lon+list-index
  lookup record; `.pmp` is the third "merge" sibling of `.pmc`/`.pmm`,
  which is also what resolved `.pmc`/`.pmm`'s own open question about
  their field count) — see
  [Postal-Code Files (Empty)](eeu-pol-pot-pmp-Postal-Code-Empty-Files).
- **`eeu.mod` itself** was originally just another unexamined file in
  this table, guessed to be "variable-length" from its zero
  `record_count_lo16` alone (correctly, as it turned out) — now fully
  cracked, see [Database Schema](eeu-mod-Database-Schema).
- **`eeu.pcl`** was flagged here as having "no block at all" in
  `eeu.mod`'s schema, purpose completely open. `eeu.mod` genuinely
  couldn't identify it (confirmed: only appears as a prefix inside
  unrelated MAP_COMPRESSED tile field names, `pcl_cnt`/`pcl_dir`/etc.) —
  but the disc's own `files.cfg` names it directly (fileId 27, "phoneme
  cluster list") and is now cracked — see
  [Phoneme Cluster List](eeu-pcl-Phoneme-Cluster-List). A reminder that
  `eeu.mod`'s schema, while comprehensive, isn't the *only* source of
  ground truth on this disc.
- **`eeu.si`** was flagged here as "a strong lead for `eeu.rd`'s own
  long-unresolved `bytes[1:5]`". Opened and partially cracked (`rank`/
  `class`/`divided` and `route_num_type`/`paved`, in exact schema order)
  — but the `eeu.rd` cross-reference itself doesn't hold up: `eeu.rd`'s
  `bytes[1:5]` has only ~5 distinct patterns, far too few to index
  `eeu.si`'s 20,381 distinct records. See
  [Segment Classification Table](eeu-si-Segment-Classification-Table) for
  the corrected lead (the real `seginfoID` FK more likely lives on the
  MAP_COMPRESSED tile format's own segment records instead).
- **`eeu.stt`** was the top "worth investigating first" candidate here,
  on the strength of its 114-byte exact record-size match to
  `eeu.cny`'s own 691 distinct `state_id` values. Opened and fully
  cracked: `country_id` is a real FK into `eeu.ctr`'s own row order (not
  `eeu.cal`'s numbering — a 3rd distinct country-numbering scheme on this
  disc), and `eeu.cny`'s `state_id` is now confirmed a genuine FK into
  this table by full set equality, not just plausibility — see
  [State/Region Catalog](eeu-stt-State-Region-Catalog).
- **`eeu.ti`** was the last "worth investigating first" candidate here
  (17 records, 23-byte exact candidate, small enough to fully
  hand-inspect). Opened and partially cracked: `timeinfo_id`/`seqnr`/
  grouping confirmed, and `eeu.cny`'s own `timeinfo_id` field is now
  confirmed a genuine FK into this table by an exact id-frequency
  correspondence (not just schema-consistency) — but the 14 remaining
  named fields (the actual transition-date/duration data, plausibly a
  DST rule) weren't decomposed — see
  [Time-Info / DST Rule Table](eeu-ti-Time-Info-DST-Table).

## Still genuinely unexplained

- **`eeu.tmc`** (25.8 MB) — schema name `"tmc file"` (74 fields), and the
  extension still strongly suggests **TMC (Traffic Message Channel)**
  data, consistent with the firmware's known Traffic/TMC menu screens.
  `record_count_lo16 == 0` is consistent with a real TMC/ALERT-C location
  table, which typically isn't simple fixed records — worth checking
  against that standard format as a starting hypothesis, now with a real
  74-field schema to check candidate offsets against. **A real, strong
  new lead**: the disc's own `telemat/tmc2/` folder (found via
  [`config/create_cd`](Disc-Root-Build-Script), the disc's build script)
  carries real, standard ALERT-C location tables for 14 countries with a
  plain-text, self-documenting config (`TMCCONFIG.ini` — real Country
  Code/Location Table Number/ISO code/bounding box per country). A quick
  scan of `eeu.tmc`'s own first ~20KB for short ASCII-digit runs already
  finds a plausible sequence of real ALERT-C Location Code numbers (117,
  118, 225, 259, ..., up to 951) — not yet cross-checked against any
  country's own `.lt` table content or decomposed into a full record
  structure. `dbal/`'s own embedded real source-file list (also found via
  `config/create_cd`, see [Disc-Root Subsystems](Disc-Root-Build-Script))
  names BOTH `db_tmc.cpp` and `db_tmc_deprecated.cpp` — suggesting the
  on-disc TMC format changed between DBAL versions, a real detail worth
  keeping in mind for a future session.
- **`zone.cfg`** (81 bytes, plain text, not part of `files.cfg`'s
  compressed-data model, no SIEMENS header, and not in `eeu.mod`'s schema
  either) — quick to just read directly with a text editor before writing
  any decoder.

## Files declared by the format but not on this disc at all

Reading `files.cfg` in full (while tracking down `eeu.pcl`) surfaced 3
more logical file types the format defines that this disc doesn't even
create — not even as an empty 94-byte placeholder like `eeu.pcl`/
`.pmp`/`.pol`/`.pot`: `7 = ptp` ("point types"), `15 = pdx` ("poi index
file"), `16 = pti` ("point types international"). None of
`eeu.ptp`/`eeu.pdx`/`eeu.pti` (or their `eeuz.` compressed forms) exist
under `db/` on this reference disc. Not pursued further — noted here in
case a different region/market disc does populate them.

## How to start

`research/*.py` all follow the same pattern: read the 94-byte header
(now including the 3 trailer fields, see
[Header Trailer Fields](Header-Trailer-Fields)), then try dividing
`(filesize - 94)` by the derived record size above (or small candidate
sizes if `record_count_lo16` was 0 or didn't divide cleanly), or look for
embedded plausible-range coordinate int32s (/100000, same convention used
everywhere else on this disc) if a fixed record size doesn't pan out.
Cross-check candidate field boundaries against
[`eeu.mod`](eeu-mod-Database-Schema)'s own ordered field-name list for
that table (`research/mod_reader.py`'s `extract_blocks()`) before
guessing blind.
