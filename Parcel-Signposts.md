# Parcel Signposts (the `attr` section)

**Status: ✅ decoded and validated** · `eeuz.mp0` only

Each `mp0` parcel can carry an `attr` section (located through the
[parcel header](Parcel-Header-pcl_offs): `attr_list` / `attr_cnt`, entry
6) with **signpost** records: the route numbers and destination names
shown on direction signs, per road segment and travel direction.
`mg1`–`mg4` have none.

Reader: `research/parcel_reader.py` — `decode_signposts()`,
`decode_signposts_section()`, `split_sign_text()`. Map viewer:
"Signposts" checkbox and click-identify ([Map Viewer Tool](Map-Viewer-Tool)).

> **Correction.** The "district / neighbourhood name table" found earlier
> inside `mp0` tiles by pattern search (`extract_district_names()`, see
> [eeu.mod](eeu-mod-Database-Schema) and
> [eeu.abc](eeu-abc-Alphabet-and-Languages)) is this section. Its
> unexplained fields map exactly: `X` = `rec_len`, `WW` = `msgLen`,
> `Y` (the "pair id") = `seg_idx`: paired entries are a route sign and a
> destination sign on the same segment, and `ZZ`'s "families" 16/17 vs
> 4/5 = the `signInfo` byte (type 4 destination vs type 1 route; the
> 16-vs-17 "parity" split is the travel direction, not the text length).

---

## Record layout

Field names from `eeu.mod` (`attr` → `rec_len`, `seg_idx`, `attrID`,
`attrData` → `signData`); all little-endian.

```
u16  rec_len     whole record incl. 1-2 padding bytes (always odd)
u16  seg_idx     segment the sign belongs to
u16  attrID      1 = sign (the only value on the reference disc)
u8   signInfo    bits0-1 signLevel = travel direction the sign applies to:
                         1 left node -> right node, 0 right -> left
                 bits2-4 signType: 4 destination names, 1 route numbers /
                         street names
u16  msgLen
u8[8] exitNums   exit number, NUL-padded ASCII ("3", "12", ...), else 0
msgLen bytes     UTF-8 text
```

`DBAL.OUT`'s `db_upack_signs` reads the same fields (`seg_idx`,
`rec_len`, `signInfo`, `exitNums` / `exitNumStr`, `msg`) into 264-byte
in-memory records, and flags the segment's seginfo as "has signs".

### Text

```
67^BEZHETSK$66^БЕЖЕЦК/67^KIMRY$66^КИМРЫ
```

* `/` separates **destinations**, `$` separates **language variants** of
  one destination, and each variant is `<index>^<text>`.
* `<index>` is a row of `eeu.abc`'s [language table](eeu-abc-Alphabet-and-Languages):
  e.g. 66 and 67 are both `rus` (Cyrillic and Latin spellings), 33 `ger`,
  28 `fin`. Rows with flag pair `(4, 8)` are **phonetic transcriptions**
  for voice output, e.g. `34^"?e: "fYnf|?Un|%tsvan|tsIk` (`ger`
  phonetic: "E fünfundzwanzig") or `79^"sa|ta|ma` (`swe` phonetic).
* Destination signs often list route numbers too:
  `A1 / E80 / PLOVDIV / SVILENGRAD` (Sofia ring road).

---

## Validation

* **Every tile:** 110,396 `mp0` tiles, **915,662** records, **1,693,503**
  destinations. Records chain exactly through the section in every tile
  (`rec_len` steps end on the section end), all text decodes as UTF-8,
  `attrID` is always 1, every `seg_idx` is a real segment, padding is
  always 1 or 2 bytes. 0 errors. `mg1`–`mg4`: no records.
* **signInfo:** only four values occur: type 4 with level 0 / 1
  (361,651 / 360,360) and type 1 with level 0 / 1 (96,840 / 96,811).
* **signLevel = travel direction:** on one-way segments (eeu.si drivable
  bits, `drivable_upper` = left → right), level 1 occurs only on
  left → right one-ways (1,126 / 1,126) and level 0 only on
  right → left ones (1,186 / 1,186). Two-way segments carry both.
* **Real places:** e.g. the fixture tile 170360 (Moscow) signs
  `SOFIYSKAYA NABEREZHNAYA / RAUSHSKAYA NABEREZHNAYA`; the Sofia ring
  road (`OKOLOVRASTEN PAT`) signs `A1 / E80 / PLOVDIV / SVILENGRAD` one way
  and `E80 / KALOTINA / E79 / KULATA` the other.

## Open

* Other `attrID` values (`rawData`) exist in the schema but not on this
  disc.
* A sign's exact position along its segment is not stored: it belongs
  to the segment and travel direction, and the viewer shows it at the
  segment end it points towards.
