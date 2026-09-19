# `eeu.pmc` / `eeu.pmm` — Postal-Code Merge Tables

**Status: ✅ Cracked** · 16.3 MB each · NOT_COMPRESSED

Two files, one finding: both are fixed 4-byte-record arrays whose entire
content on this disc is a pure identity function — confirming the whole
postal-code subsystem is unpopulated, not that either file has an
unusual format.

## Record format — cracked, validated at full scale (4,084,104 records)

94-byte header, then fixed 4-byte records:

```
uint32 LE  value   -- on this disc: value == record's own 0-based index,
                       for every record, no exceptions
```

The real record count is **4,084,104** — not obviously derivable from
the shared header's own `record_count_lo16` field (see
[Header Trailer Fields](Header-Trailer-Fields)) using small wraparound
multiples: this file was originally flagged in
[Unexamined Files](Unexamined-Files) as "not clean at k=0..4" because
only `record_count_lo16 + 65536×k` for `k=0..4` was tried. The real
multiple needed **k=62**: `20,872 + 65,536×62 = 4,084,104`, and
`4,084,104 × 4 = 16,336,416` bytes — an exact match to the real body
size, zero leftover. The convention held after all; the earlier search
just wasn't wide enough.

## The content — a perfect identity function

Checked exhaustively across all 4,084,104 records, zero exceptions:
record `i`'s value is exactly `i` — `0, 1, 2, 3, ..., 4084103`. A real
"merge" table, even a mostly-trivial one, would be expected to have at
least *some* entries pointing elsewhere; a perfect identity sequence
across 4 million+ records is the strongest possible signal of an
auto-generated placeholder array, not populated data.

## `eeu.pmc` and `eeu.pmm` are byte-identical in body content

[`eeu.mod`](eeu-mod-Database-Schema)'s own schema names `eeu.pmc`
`postalcodeListMergeCity` (13 fields) and `eeu.pmm`
`postalcodeListSeparate` (15 fields); the disc's own `files.cfg` calls
them "postalcode merge city file" and "postalcode merge separator file"
respectively. Despite the different declared schemas, direct comparison
shows the two files' **bodies are byte-identical** — the same
4,084,104-entry identity array. Only the 94-byte header's `file_type`
byte (`63` for `.pmm` vs. `64` for `.pmc`) differs between the two files.

## This confirms the whole postal-code subsystem is unpopulated

Combined with the already-confirmed-empty
[`eeu.pcl`](eeu-pcl-Phoneme-Cluster-List)'s siblings `eeu.pmp`
(`postalcodeListMergePostalcode`), `eeu.pol` (`postalcodeList`), and
`eeu.pot` (`postalcodeTree`) — all bare 94-byte headers with zero body —
**the entire postal-code subsystem (`.pol`/`.pot`/`.pmm`/`.pmc`/`.pmp`)
is unpopulated on this specific EU East V17 disc.** Plausibly this
East-Europe dataset's country set didn't have licensed/available postal
code data at build time, or the feature wasn't enabled for this
particular release — not independently confirmed (no other region/market
disc was available this session to compare against a populated
postal-code subsystem).

## Open question — not resolved

Why a 4-byte record when `eeu.mod`'s schema declares 13/15 named fields?
`eeu.mod`'s own exact per-field binary type/width encoding was never
fully cracked (see [Database Schema](eeu-mod-Database-Schema)), so this
isn't a contradiction so much as an unresolved gap — plausibly most of
those logical fields are zero-width/flag-only in the compiled physical
layout when unpopulated, and only the one physically-fixed field (this
uint32) actually exists on disc; or the schema describes a richer
pre-compaction data model than the final physical format. Not testable
without a populated postal-code disc to compare against.

## Also superseded: the original POI speculation

`eeu.pmc`/`.pmm` were originally guessed (in
[Unexamined Files](Unexamined-Files)) to be a POI ("point of interest")
file family, based on the shared `pm` prefix and the firmware's own
`EDB/POI/*.db3` convention. `eeu.mod`'s schema already corrected this to
"real postal-code list variants" before either file's actual bytes were
opened; this page's content analysis confirms that correction and adds
the further finding that the data itself is a placeholder.

## Reader code

`research/pmc_reader.py` — `read_pmc()`, `is_identity_placeholder()`
(works identically against `eeu.pmm`).
