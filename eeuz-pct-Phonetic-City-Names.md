# `eeuz.pct` — Phonetic City Names

**Status: 🟡 Partially cracked** · 15.7 MB compressed / 27.4 MB decompressed ·
FLAT_COMPRESSED (see [container format](FLAT_COMPRESSED-Container-Format)) ·
Record format is ✅ cracked and validated at **full file scale**; the
grouping BEHAVIOR of the trailing field is ✅ cracked and validated with
real examples; what the group VALUE itself actually is remains ⚪ open.

A phonetic pronunciation catalog for **city names**, specifically — the
same family as [`eeuz.prd`](eeuz-prd-Phonetic-Pronunciation-Data) (road
names) but for major places, and covering many languages per place. Not
previously examined — only its FLAT_COMPRESSED container was known.

## Record format

94-byte header, then self-delimiting variable-length records:

```
uint8    name_len
bytes    name           -- name_len bytes
uint8    phon_len
bytes    phon           -- phon_len bytes, same phonetic alphabet as eeuz.prd
bytes[6] group           -- see below
```

**Validated at full scale**: parsing the entire 27,386,485-byte
decompressed body this way consumes every byte with **zero leftover at
EOF**, producing exactly **649,956** well-formed records.

## The 6-byte "group" field — clustering behavior confirmed

This field reliably groups **every language's name variant for the same
real place**. Checked directly against real, complete groups (not a
cherry-picked pair):

| Group (hex) | Members | Real place |
|---|---|---|
| `744f180bf414` | 26 | Venice, Italy — `VENEDIG`, `VELENCE`, `VENETSIA`, `VENICE`, `VENISE`, `BENÁTKY`, `VENETIA`, `VENEZA`, ... |
| `e4ac7f072c00` | 26 | Vatican City — `VATIKÁNVÁROS`, `CIUDAD DEL VATICANO`, `CITTÀ DEL VATICANO`, `VATICAN CITY`, ... |
| `9b7c220eb618` | 22 | Munich — `MÜNCHEN`, `MONACHIUM`, `MÚNICH`, `MONACHO`, `MNÍCHOV`, `MUNICH`, ... |
| `bb934d036b0e` | 22 | Frankfurt am Main |

314,645 distinct group values across 649,956 records; median group size 2.
The single largest "group" — `000000000000`, 73,396 members — is a
**sentinel for "no cross-language grouping"** (this project's established
`0` = unset/padding-sentinel convention, seen elsewhere in e.g. the
false-edge topology bug). Its members are small, single-language-looking
local place names, not a real 73,396-way collision.

## The group value's own meaning — not cracked

Three hypotheses tested and refuted this session:

- **Sequential index into [`eeu.cty`](eeu-cty-and-Place-Search)** — values
  interpreted as uint32 are tens to hundreds of millions, far outside
  `eeu.cty`'s 939,351-record range.
- **Byte offset into `eeu.cty`** (74,208,823 bytes) — doesn't land on a
  valid 79-byte record for any tested example.
- **Byte offset into [`eeuz.fea`](eeuz-fea-Place-Name-Gazetteer)**
  (553,149,233 bytes) — the most structurally plausible candidate, since
  `.fea` is itself a multi-language gazetteer with the exact same "many
  names, one real place" shape — but no tested offset lands on a
  recognizable zlib stream header.

A hash of the displayed name text is ruled out by construction (wildly
different spellings like `VENICE`/`VENEDIG`/`BENÁTKY` share one group
value). A hash of some other, not-yet-identified per-place database key
remains untested.

## Reader code

`research/pct_reader.py` — `iter_pct_records()`, `group_int()`. Full
methodology in its module docstring.
