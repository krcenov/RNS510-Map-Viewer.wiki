# Unexamined Files

**Status: ⚪ Not examined.** These 12 files have never had any
reverse-engineering attempted on their actual content. This page is a
cheap first look — the shared header's now-cracked fields, a size
comparison, and honest speculation clearly labeled as such — to save a
future session some setup time.

(`eeu.abc`, `eeu.aff`, `eeu.cal`, and `eeu.cat`, previously listed here,
are now cracked — see [Alphabet/Languages](eeu-abc-Alphabet-and-Languages),
[Affix Table](eeu-aff-Affix-Table),
[Country Names](eeu-cal-Country-Names), and
[Country Bounding Boxes](eeu-cat-Country-Bounding-Boxes) — both `.cal`'s
and `.cat`'s derived record-size candidates below turned out exactly
right. Investigating `eeu.aff`'s header led to cracking 3 more fields
shared by every NOT_COMPRESSED file's header — see
[Header Trailer Fields](Header-Trailer-Fields) — used below to derive
real record-size candidates for the remaining still-unexamined files.)

## They all share the same known container

Every one of these starts with the identical 94-byte `SIEMENS`/
`(C) SIEMENS AG` NOT_COMPRESSED header already cracked for
[`eeu.rd`](eeu-rd-Road-Routing-Graph)/[`.il`](eeu-il-Name-Intersection-Index)/
[`.iof`](eeu-iof-Parallel-Road-Array)/[`.typ`](eeu-typ-Street-Type-Dictionary)/
[`.ctr`](eeu-ctr-Country-Table)/[`.cty`](eeu-cty-and-Place-Search) — so the
outer container is a known quantity for all of them, including 3 more
fields in the header's own tail ([full write-up](Header-Trailer-Fields)):

| File | Size | `file_type` | `record_count_lo16` | Derived record size |
|---|---|---|---|---|
| `eeu.cny` | 400 KB | 12 | 2,326 | **176 bytes** (exact) |
| `eeu.mod` | 40 KB | 17 | 0 | — (variable-length? see below) |
| `eeu.pcl` | 94 B | 48 | 0 | — (empty, no body) |
| `eeu.pmc` | 16.3 MB | 64 | 20,872 | not clean at k=0..4 |
| `eeu.pmm` | 16.3 MB | 63 | 20,872 | not clean at k=0..4 |
| `eeu.pmp` | 94 B | 65 | 0 | — (empty, no body) |
| `eeu.pol` | 94 B | 61 | 0 | — (empty, no body) |
| `eeu.pot` | 94 B | 62 | 0 | — (empty, no body) |
| `eeu.si` | 195 KB | 10 | 24,353 | **8 bytes** (exact) |
| `eeu.stt` | 79 KB | 13 | 691 | **114 bytes** (exact) |
| `eeu.ti` | 485 B | 47 | 17 | **23 bytes** (exact) |
| `eeu.tmc` | 25.8 MB | 16 | 0 | — (variable-length? see below) |

## Worth investigating first

- **`eeu.cny`, `.si`, `.stt`, `.ti`** now have a strong, exact
  candidate fixed record size (see table) — the natural next step for any
  of these is decoding that many bytes per record directly and looking for
  plausible content (embedded coordinate int32s, name strings, etc.),
  the same way `.rd`/`.typ`/`.ctr` were originally cracked.
- **`eeu.pcl`, `.pmp`, `.pol`, `.pot`** are all exactly **94 bytes** — the
  bare header with **zero body** (and `record_count_lo16 == 0`,
  consistent). On this specific disc these files are effectively empty
  placeholders. Worth checking whether a different region/market disc has
  real content in these (would help confirm what they're *for*), and
  whether `files.cfg` names them explicitly.
- **`eeu.pmc` and `eeu.pmm`** are **byte-identical in size**
  (16,336,510 bytes) and share a `pm` prefix with the two empty `.pmp`
  files above — plausibly a related POI ("point of interest" /
  Personal-POI-adjacent?) file family, given the firmware's own
  `EDB/POI/*.db3` convention noted in the README's firmware section. Their
  shared `record_count_lo16` (20,872) not dividing either file's body
  cleanly suggests either a variable-length format or a real count that
  needs a larger 65,536 wraparound multiple than tried. Pure speculation
  on purpose — not cross-checked against any content yet.
- **`eeu.tmc`** (25.8 MB) — the extension strongly suggests **TMC
  (Traffic Message Channel)** data, consistent with the firmware's known
  Traffic/TMC menu screens. `record_count_lo16 == 0` is consistent with a
  real TMC/ALERT-C location table, which typically isn't simple fixed
  records — worth checking against that standard format as a starting
  hypothesis.
- **`eeu.mod`** also shows `record_count_lo16 == 0` despite having real
  body content (40,929 bytes) — like `.il` (README/wiki: variable-length
  entries), plausibly not a fixed-record file at all.
- **`zone.cfg`** (81 bytes, plain text, not part of `files.cfg`'s
  compressed-data model, no SIEMENS header) — quick to just read directly
  with a text editor before writing any decoder.

## How to start

`research/*.py` all follow the same pattern: read the 94-byte header
(now including the 3 trailer fields, see
[Header Trailer Fields](Header-Trailer-Fields)), then try dividing
`(filesize - 94)` by the derived record size above (or small candidate
sizes if `record_count_lo16` was 0 or didn't divide cleanly), or look for
embedded plausible-range coordinate int32s (/100000, same convention used
everywhere else on this disc) if a fixed record size doesn't pan out.
