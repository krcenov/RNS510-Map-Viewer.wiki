# `eeuz.prd` — Phonetic Pronunciation Data

**Status: 🟡 Partially cracked** · 279 MB compressed / 572 MB decompressed ·
FLAT_COMPRESSED (see [container format](FLAT_COMPRESSED-Container-Format)) ·
Record format and the road-index field are ✅ cracked and validated at
**full file scale**; two other per-record fields are ⚪ open, with two
hypotheses tested and refuted.

A phonetic pronunciation catalog for road names — presumably feeding the
same text-to-speech engine [`eeuz.pca`](Home)'s phoneme catalog serves for
voice guidance. This file's content had never been examined before this
session — only its FLAT_COMPRESSED container was known.

## Record format

94-byte header, then self-delimiting variable-length records back-to-back:

```
uint8    name_len
bytes    name          -- name_len bytes, ASCII
uint8    phon_len
bytes    phon           -- phon_len bytes, ASCII
uint32 LE  f1           -- eeu.rd record index (CRACKED, see below)
uint32 LE  f2           -- NOT cracked
uint32 LE  f3           -- NOT cracked
```

**Validated at FULL scale, not a sample**: parsing the entire 572MB
decompressed body this way consumes every byte with **zero leftover bytes
at EOF**, producing exactly **11,960,527** well-formed records. A wrong
record-format guess would almost certainly drift and crash or leave a
large remainder well before reaching that much real data — about as
strong a structural confirmation as a variable-length format can get
without an explicit spec.

## `name` — the natural-order full name

The full human-readable name, type word **first**, natural spoken order
— e.g. `"VIA LIDO AZZURRO"`. Unlike
[`eeuz.prl`](Name-Search-Catalog-rt-rl-prl)'s `;`-demoted sort-key form
(type word moved after the core name for alphabetical search), this is
exactly how you'd want it *spoken*.

## `phon` — the phonetic transcription

A custom, X-SAMPA-like phonetic alphabet: `|` separates syllables, `"`
marks primary stress on the following syllable, `%` marks secondary
stress. Confirmed genuinely linguistically correct across **unrelated
language families** — strong evidence this is real phonetic data, not
structured-looking noise:

| Name | Phonetic | Why it's right |
|---|---|---|
| `CONTRADA GUITGIA` (Italian) | `kon\|"tra\|da "gwit\|dZa` | `dZ` = the correct voiced postalveolar affricate for Italian soft "gi" |
| `VIA MASSIMO D'AZEGLIO` (Italian) | `"vi\|a "mas\|si\|mo dad\|"dzEL\|Lo` | `dz` for the "z", `E` for the open-e, doubled `L` for the palatal "gli" /ʎ/ |
| `E75` (Norwegian) | `"e: s2\|ti\|"fem` | literally "E syttifem" ("E seventy-five") — genuine number-to-speech, not digit-by-digit playback |
| `341` (Norwegian) | `"tre: ""h}n\|dr@ %O f2\|ti\|"e:n` | "tre hundre og førtién" ("three hundred and forty-one") |

## `f1` — ✅ cracked: the `eeu.rd` index

A direct [`eeu.rd`](eeu-rd-Road-Routing-Graph) record index. Validated on
a 5,000-record random sample spanning the whole file: **100%** are valid
indices, and **100%** of those have `eeu.rd`'s own (type-word-free) name
as an exact substring/suffix of this record's own `name` field.

**Coverage**: 5,981,409 / 8,809,081 (67.9%) of `eeu.rd` records have at
least one `.prd` entry. Multiplicity: most roads get 1–3 entries (2 is
the single most common count, 2,721,836 roads), tailing off sharply after
that (max observed: 9, on 2 roads).

## `f2` / `f3` — ⚪ not cracked, two hypotheses tested and refuted

**Refuted: "index of a nearby/related road."** An early small sample (the
first ~40 records, all from one tight Sicily cluster) looked like `f2`/
`f3` were `eeu.rd` indices of geographically close roads — every pair
under 1km apart. This did **not** hold up at proper scale: a random
5,000-record sample across the whole file found a **median ~1,700km**
"distance" between a record's road and its `f2`/`f3` targets — essentially
uncorrelated with real geography. The early result was a sampling
artifact: in that one tight cluster, every small index (both origin and
"target") happens to be close to every other, regardless of any real
relationship — caught only by re-testing at real scale.

**Refuted: "total count of `eeu.rd` records sharing this exact name."**
`f3` is usually a small number. Real whole-disc name-frequency counts for
the same sample roads are far larger (e.g. `"MASSIMO D'AZEGLIO"` occurs
556 times across the whole disc; that record's own `f3` was 3) — doesn't
match at whole-disc scope. A per-local-area-scoped version of this idea
was **not** tested (no ready per-area grouping was available to test
against).

**Observed, not yet explained:**
- Both fields are **identical across every one of a road's own multiple
  `.prd` entries** — this rules out a "1st/2nd/3rd phonetic variant"
  rank hypothesis too (checked directly: duplicate-entry groups show the
  same `(f2, f3)` pair repeated, not incrementing).
- `f2` is 0 for 26.5% of records; when nonzero, heavily concentrated at
  small values (median 1 — `f2==1` alone covers roughly half of all
  11.96M records). Looks rank/count-like, not like an arbitrary pointer.
- `f3` shares the same zero cases as `f2` but has a wider, less
  concentrated nonzero spread (median 20).

**A real, useful side finding**: where a road has multiple `.prd`
entries, a common (not universal) pattern is one bare-name entry plus one
`"<name>, <containing place>"` entry — the same `<place>, <parent place>`
convention [`eeu.cty`](eeu-cty-and-Place-Search) uses. E.g. `eeu.rd`
record 8 ("CRISTOFORO COLOMBO") has entries for plain "VIA CRISTOFORO
COLOMBO" and for "VIA CRISTOFORO COLOMBO, LAMPEDUSA E LINOSA" — plausibly
for disambiguating a common street name by speaking the containing city
too (unconfirmed on hardware).

## Reader code

`research/prd_reader.py` — `iter_prd_records()` (streams records from an
already-decompressed buffer), `rd_name_and_lonlat()`. Full methodology
and every validation number are in its module docstring.
