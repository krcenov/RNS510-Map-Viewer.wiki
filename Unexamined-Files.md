# Unexamined Files

**Status: ⚪ Not examined.** These 15 files have never had any
reverse-engineering attempted on them. This page is a cheap first look —
just the shared header, a size comparison, and honest speculation clearly
labeled as such — to save a future session some setup time.

(`eeu.abc`, previously listed here, is now [cracked](eeu-abc-Alphabet-and-Languages)
— it turned out to be the disc's character-repertoire/supported-language
table. Its own `0x54`-header byte was `0x1c` (28), for reference against
the still-unexamined files' own values below.)

## They all share the same known container

Every one of these starts with the identical 94-byte `SIEMENS`/
`(C) SIEMENS AG` NOT_COMPRESSED header already cracked for
[`eeu.rd`](eeu-rd-Road-Routing-Graph)/[`.il`](eeu-il-Name-Intersection-Index)/
[`.iof`](eeu-iof-Parallel-Road-Array)/[`.typ`](eeu-typ-Street-Type-Dictionary)/
[`.ctr`](eeu-ctr-Country-Table)/[`.cty`](eeu-cty-and-Place-Search) — so the
outer container is a known quantity for all of them. (Every `eeuz.*`
compressed file, by contrast, has at least been triaged once — see
[Home](Home) — so the fully-unexamined set is entirely the small-to-medium
NOT_COMPRESSED files.)

A single byte at header offset `0x54` (84) varies per file and looks like
a per-file-type code (plausibly tied to `files.cfg`'s own logical file
type registry) — **not decoded**, just noted as a lead:

| File | Size | Byte @ 0x54 |
|---|---|---|
| `eeu.aff` | 138 B | `0x02` |
| `eeu.cal` | 22.8 KB | `0x2e` (46) |
| `eeu.cat` | 759 B | `0x33` (51) |
| `eeu.cny` | 400 KB | `0x0c` (12) |
| `eeu.mod` | 40 KB | `0x11` (17) |
| `eeu.pcl` | 94 B | `0x30` (48) |
| `eeu.pmc` | 16.3 MB | `0x40` (64) |
| `eeu.pmm` | 16.3 MB | `0x3f` (63) |
| `eeu.pmp` | 94 B | `0x41` (65) |
| `eeu.pol` | 94 B | `0x3d` (61) |
| `eeu.pot` | 94 B | `0x3e` (62) |
| `eeu.si` | 195 KB | `0x0a` (10) |
| `eeu.stt` | 79 KB | `0x0d` (13) |
| `eeu.ti` | 485 B | `0x2f` (47) |
| `eeu.tmc` | 25.8 MB | `0x10` (16) |

## Worth investigating first

- **`eeu.pcl`, `.pmp`, `.pol`, `.pot`** are all exactly **94 bytes** — the
  bare header with **zero body**. On this specific disc these files are
  effectively empty placeholders. Worth checking whether a different
  region/market disc has real content in these (would help confirm what
  they're *for*), and whether `files.cfg` names them explicitly.
- **`eeu.pmc` and `eeu.pmm`** are **byte-identical in size**
  (16,336,510 bytes) and share a `pm` prefix with the two empty `.pmp`
  files above — plausibly a related POI ("point of interest" /
  Personal-POI-adjacent?) file family, given the firmware's own
  `EDB/POI/*.db3` convention noted in the README's firmware section. Pure
  speculation — not cross-checked against any content yet.
- **`eeu.tmc`** (25.8 MB) — the extension strongly suggests **TMC
  (Traffic Message Channel)** data, consistent with the firmware's known
  Traffic/TMC menu screens. Worth checking against a standard TMC location
  table format (ALERT-C) as a starting hypothesis.
- **`eeu.cal`** — possibly a calendar/schedule-related table (event
  restrictions, e.g. seasonal road closures)? Speculative, extension-only
  guess.
- **`zone.cfg`** (81 bytes, plain text, not part of `files.cfg`'s
  compressed-data model) — quick to just read directly with a text editor
  before writing any decoder.

## How to start

`research/*.py` all follow the same pattern: read the 94-byte header,
then try dividing `(filesize - 94)` by small candidate record sizes
looking for an exact match (as worked for `.rd`/`.iof`/`.typ`/`.ctr`/
`.cty`), or look for embedded plausible-range coordinate int32s (/100000,
same convention used everywhere else on this disc) if a fixed record size
doesn't divide evenly.
