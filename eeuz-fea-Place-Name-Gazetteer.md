# `eeuz.fea` — Place-Name Gazetteer

**Status: 🟡 Partially cracked** · 553 MB · FEATURE_COMPRESSED
(compressionType `3` — a different directory encoding from MAP_COMPRESSED,
despite sharing the same 80-byte header and zlib-stream-packing shell)

This is the file that answers "why has no cracked road tile ever shown a
lake, river, park, or coastline" — it's **not** road/water-polygon
geometry at all.

## What it contains (confirmed)

A general **multi-language named-place gazetteer**: cities/towns/villages
at every scale, named water bodies (Mediterranean, Black, Baltic, North,
Caspian Seas; Gulf of Bothnia), islands (the whole Greek archipelago), and
— not part of the original hypothesis — **road/route shield labels**
(European route numbers E50/E58/..., national route codes R22/A375/M4/...,
Asian Highway numbers AH30/AH61/...). None of the already-cracked
road-geometry files carry this content.

## Container

Same 80-byte `(*$SIEMENS&^)`/`Copyright 1998` header as MAP_COMPRESSED,
then an ~11.7MB directory region (byte 80 → file offset 11,727,784), then
standard RFC1950 zlib streams packed back-to-back to EOF — chaining
verified byte-exact across thousands of consecutive entries, with
occasional small non-zlib "gaps" between entries (not understood; skipped
via local brute-force re-scan, which works reliably).

## Entry content

Unrelated to MAP_COMPRESSED's tile schema (no `0x0146` magic, no
anchor+delta blocks). Entries are much smaller than tiles (42–63,348
bytes decompressed, mean ~380 bytes) and pack multiple small sub-records.
Most are compact, near-identical "stub" placeholder records; a minority
carry a **multi-language name table**:
`[1-byte language id][1-byte UTF-8 length][UTF-8 name bytes]`, repeated
once per language (20–26 languages for a major place).

**Validated**: an entry decodes a 26-language name table unambiguously
"Mediterranean Sea" in every language on the disc's market. A wide scan
(11 sample windows across the whole file, 33,628 entries, 922 with a
decodable name) found hundreds more real matches, including a Iași,
Romania entry decoding `IASI, JASY, IASIO, JÁSZVÁSÁR, JASSY, YASSY, YAS` —
every one a genuine historical/foreign exonym for that same real city
already validated via [`eeu.rd`](eeu-rd-Road-Routing-Graph) and
[`eeu.cty`](eeu-cty-and-Place-Search).

## What's NOT cracked

- **Per-record coordinates.** Exhaustive scans for a plausible embedded
  lon/lat pair, and for an embedded pointer to the same place's
  [`eeu.cty`](eeu-cty-and-Place-Search) self-index (14 encodings × 6
  independent real cities, all zero hits, plus a directory-wide check) —
  both directly refuted, not just unconfirmed. A `.fea` entry can
  currently only be geolocated via its embedded name (cross-referenced
  against real-world geography or `eeu.cty`), not a stored position.
- **The directory format.** The region divides exactly into 977,308 fixed
  12-byte records plus an 8-byte trailer, but the natural 3×uint32
  grouping doesn't produce a clean offset/count table. **Also found**: this
  same 12-byte-record directory shape recurs *inside the payload* too — a
  full-file enumeration hit a 5,001,156-byte gap (exactly
  `416,763 × 12 + 0`) with the identical structural signature, most likely
  marking a section/region boundary. So this file is not
  `[header][one directory][one payload run]` — it embeds at least one
  more directory-shaped region mid-payload, not yet mapped.

## Practical fallback (validated, useful on its own)

`enumerate_entries()` — brute-force but efficient back-to-back zlib
walking with automatic (now escalating-window) gap recovery — reliably
enumerates real entries across the whole file; `scan_names()` extracts the
multi-language name table from any given entry. Together these are, right
now, the only working way to enumerate and approximately geolocate
`.fea` content (via names), without a byte-level directory crack.

## Reader code

`research/feature_reader.py` (full validation numbers, every refuted
hypothesis, and remaining candidate leads in its module docstring).
