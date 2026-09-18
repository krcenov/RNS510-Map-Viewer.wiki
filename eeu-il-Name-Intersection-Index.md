# `eeu.il` — Name / Intersection Index

**Status: ✅ Cracked** · 39 MB · NOT_COMPRESSED

A lightweight index that lets you look up an `eeu.rd` record by name
without scanning the whole 590MB road file.

## Layout

- Same 94-byte header as every NOT_COMPRESSED file.
- **Variable-length entries**: `[11-byte prefix][ASCII name][0x00]`.
- `bytes[0:4]` of the prefix (little-endian uint32) is a **verified exact
  record index into `eeu.rd`** — it points at that same entry's name.
  Confirmed by decoding 20 real entries and cross-checking against
  `eeu.rd` (this corrected an earlier off-by-one guess from an older
  session).
- The remaining 7 prefix bytes are unresolved. When the GUI tool appends a
  new `.il` entry, they're best-effort copied from a nearby similar entry.

## Practical notes

- `eeu.il` can contain **multiple entries pointing at the same `eeu.rd`
  record index** (observed on the real disc) — don't assume a 1:1
  mapping when building a UI row id from a search result; use the row's
  own position, not the record index.
- This is a separate, much smaller catalog than `eeuz.rl`/`.prl` (see
  [Name Search Catalog](Name-Search-Catalog-rt-rl-prl)) — `.il` looks like
  a simple lookup index, while `.rl`/`.prl` is ~5.3x bigger than `eeu.rd`
  itself and carries sort-key-rewritten variants of each name. Which one
  (if either) the real unit's on-screen address-entry search actually
  uses is unconfirmed on hardware.

## Reader code

`rns510_core.py` (used by the GUI editing tool's search feature).
