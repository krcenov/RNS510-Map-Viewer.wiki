# `config/create_cd` and the Disc-Root Subsystems

**Status: ✅ Cracked** (the build script itself — plain text, nothing to
decode) · **🟡 Mixed** for the 5 subsystems it revealed — one
(`EDB/POI/POI.DB3`) opened and confirmed, 4 more identified but not yet
opened.

`config/create_cd` (5,105 bytes, plain text, disc root — not under
`db/`) is the disc's own build/mastering script: the literal,
authoritative record of how `CD_8555.ISO` was assembled, not inferred
or reverse-engineered. Shell-like syntax (`mkdir`/`cd`/`cp`/`cp -r`),
dated 22.07.2019 (matching every file's own real mtime on this disc),
and self-referential — its own last lines copy itself into
`config/create_cd`.

## What it confirms about files this project already cracked

Every `cp` line's source is a real internal Navteq/Siemens production
file-server path, most under a mapped drive `v:\db\PRODUCTION\NT\VW\
EU2019Q1\eu910\eeu\eeu\505.30.910.1.84\...`.

- **The origin of the `EEU50530910.84` version string** every
  NOT_COMPRESSED file's own 94-byte header carries (verified directly:
  `eeu.rd`'s own header bytes spell out exactly `EEU50530910.84`). The
  correspondence is strong but not a trivial dot-stripping match: the
  path's `505.30.910.1.84` has 5 dot-separated components; the header
  string is `EEU` + `50530910` + `.` + `84` — the first 3 path
  components concatenated, then the LAST component after a literal dot,
  with the 4th component (`1`) not represented at all.
- **`ZIP_3kb` is the source tree's own real folder name** for every
  `eeuz.*` file's compressed variant — `block_size=3072` was a
  deliberately named packaging choice at the source, not just an
  empirically observed constant. `eeuz.fea` (FEATURE_COMPRESSED, a
  different container) is ALSO sourced from a `ZIP_3kb` folder,
  consistent with the shared 80-byte-header/zlib-block-packing
  primitive both formats reuse.
- `db/zone.cfg` and `files.cfg` are copied from a SEPARATE path
  (`d:\GDVDImages\CD_8555\...`, the disc-mastering staging area) — not
  from the `eeu` map-data production tree at all.

## 5 disc-root subsystems this project had never examined

Alongside the already-extensively-investigated `db/`:

### `EDB/POI/POI.DB3` — ✅ cracked

A real, standard SQLite database (open directly, no proprietary
container). Confirms this project's own firmware investigation, which
had already predicted a `.db3` POI file at exactly this path from
`vdo.nav.api.edb.*` strings but never had disc access to open one until
now.

**4,733,183 real POIs**, most with a full address (house number/street/
city/region/country, each dedup'd through a shared 5,091,214-row string
pool — the same pattern `eeuz.prl` uses). Real, immediately-recognizable
content: fuel-brand POIs `Q8`/`ENI`/`TAMOIL`/`ESSO`/`IP` (all genuine
European petroleum retailers) under a real `"gas station"` category.

**Confirms this POI database is shared across the whole VW Group brand
family**: real category names include `"main seat"`/`"main skoda"`/
`"main vw"`/`"main bentley"`.

One metadata row's own ClearCase config-spec text names the real
internal codebase `arriba2`/`arriba2_VW` directly — independently
corroborating [`eeu.mod`](eeu-mod-Database-Schema)'s own `Arriba`/`5.3`
self-identification from the OTHER side (the tool that built this
database, not just the firmware that reads it) — and a Java Swing
authoring tool under the same `vdo/nav/...` package namespace already
found in the firmware.

**Not cracked**: `Poi_BaseAttributes.Coordinate` is a single 64-bit
integer, not this disc's usual `/100000`-scaled int32 lon/lat pair —
likely a space-filling-curve index or other proprietary encoding, not
reverse-engineered yet.

### `telemat/tmc2/` — 🟡 config cracked, binary tables not decoded

Real, standard ALERT-C (ISO 14819) TMC traffic location tables for 14
European countries, plus 19 per-language event-text tables.
`TMCCONFIG.ini` is plain, self-documenting text — `PROD = "RNS_EU_38"`,
and one line per country giving its real ALERT-C Country Code +
Location Table Number, ISO 3166-1 alpha-2 code, and a real bounding box
in plain decimal degrees:

```
AUSTRIA = 0xa, 1, "AT", "aut_A_1_3_4", 9.53485, 46.41923, 17.11080, 48.99898, 0, 272678, , "A"
```

Germany's own line (`5.877°E–15.0087°E, 47.387°N–55.017°N`) is
immediately verifiable as its real bounding box, no scaling needed.

**A strong new lead for `eeu.tmc`** (still unexamined): scanning its
first ~20KB for short ASCII-digit runs finds a real sequence of small,
mostly-ascending integers (117, 118, 225, 259, 305, 306, 336, 338, 339,
340, ... up to 951) — consistent with real ALERT-C Location Code (LCD)
point numbers. Not cross-checked against any country's own `.lt`
content, and no surrounding field structure decoded — left as a
concrete starting point for a future, dedicated `eeu.tmc` session.

### `tpd/` — ⚪ identified, not opened

`TPD3.DIC` + per-language subfolders (`CZE`/`DUT`/`ENG`/`FRE`/`GER`/
`ITA`/`POR`/`SPA`) with `.HTM` template pages (`CATTEMPLATE.HTM`,
`SF_*.HTM`) plus icon/image/table resources. Plausibly POI-category
icons and per-language help/legal template pages.

### `speech/` — ⚪ identified, not opened

`SpeechRes.xml` + 8 per-locale ZIPs (`uvo_csCZ_01.zip`, etc.), sourced
from a different, much OLDER internal server path (dated 2006) than the
map data itself — a long-lived, slowly-updated shared speech-resource
component. A real lead for the actual TTS ENGINE, as opposed to the
phoneme/pronunciation DATA this project has already extensively cracked
([`eeu.abc`](eeu-abc-Alphabet-and-Languages),
[`eeuz.pca`](eeuz-pca-Country-Phoneme-Catalog),
[`eeuz.prd`](eeuz-prd-Phonetic-Pronunciation-Data),
[`eeuz.pct`](eeuz-pct-Phonetic-City-Names),
[`eeu.pcl`](eeu-pcl-Phoneme-Cluster-List)).

### `dbal/` — ⚪ identified, not opened

`VERSIONS.CFG` + 5 versioned `DBAL.OUT` binaries ("Database Abstraction
Layer", one per supported head-unit software generation). Binary, no
obvious text structure from a quick look.

### Also not opened

`cdrom.toc` (disc mastering table-of-contents) and `DBINFO.TXT` (name
suggests a human-readable manifest — a good first candidate for a
future session), both disc-root files.

## Reader code

`research/create_cd_reader.py` (documentation only — `create_cd` is
plain text, read directly) and `research/poi_db_reader.py`
(documentation only — `POI.DB3` is standard SQLite, use Python's
built-in `sqlite3` module directly).
