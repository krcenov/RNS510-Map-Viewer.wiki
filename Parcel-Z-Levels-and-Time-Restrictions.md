# Parcel Z-Levels and Time-Dependent Restrictions

**Status: ✅ decoded and validated** (traffic_type, restclass /
timeInfoID and the fields of time-window term type 5 not identified) ·
all layers

Two smaller parcel sections (located through the
[parcel header](Parcel-Header-pcl_offs)).

Reader: `research/parcel_reader.py` — `decode_z_levels()`,
`decode_drivable_time_dependent()`. Map viewer: click-identify
([Map Viewer Tool](Map-Viewer-Tool)).

---

## Z-levels: `alt` / `exc_alt`

`eeu.mod` calls these `alt_list` → `altitude_data` {`nodeIndex` u16,
`altitude` u8}, 3 bytes per record, one section per position array
(`alt` → positions, `exc_alt` → exc positions; node ids are position
indices).

**The byte is not a height.** It is a signed **grade-separation level**:
`+1` a node raised over another road (bridge / overpass), `-1` one
passing under it (underpass / tunnel); nodes not listed are level 0.

* Values on the whole disc: +1 651,970, −1 50,558, +2 445, −2 111
  (703,084 nodes, all layers). Real terrain heights play no part: nodes in
  Sofia (~550 m), Moscow (~150 m) and Venice (~3 m) all read 1 or 255.
* **Crossings:** a grade-separated crossing is stored as two nodes at the
  same coordinates on different levels, so the two roads do not meet.
  74% of level −1 nodes and 20% of level +1 nodes share their exact
  position with another node (almost always level 0), against 1.4% of
  random nodes. (+1 nodes over water or railway have no road beneath.)
* Records are sorted by node index; every index is a real position.

## Time-dependent restrictions: `drivable_time_dependent` / `drivable_oot`

```
u16 segIDX
u16 drivableInfo   bit 0 type
  type 1  bits 1-2 drivable while the restriction applies:
                   bit 1 drivable_lower (right -> left), bit 2 drivable_upper
                   (left -> right)
          bits 3-4 traffic_type
          bits 5-10 no_of_op_or_time  -> that many drivable_oot records
  type 0  bits 1-3 restclass, bits 4-15 timeInfoID,
          then u8 r_restr_left, u8 r_restr_right          (6 bytes total)
```

The optional `r_restr_*` bytes follow when `type == 0`, per the schema's
presence condition (field `type`, operator "==", value 0).

`drivable_oot` uses the time-window record layout of the
[ADAS conditional speed limits](Parcel-ADAS-Speed-Limits) and the same
postfix expressions, with one more **operator, type 1 = EXCEPT**, and one
more term type, 5 (1,530 uses, often the right side of EXCEPT). Of
160,610 expressions, 160,060 reduce to one term with types 0 / 1 / 2 as
AND / EXCEPT / OR; the other 550 have an operator short of its left
operand (e.g. `[Jul–Aug] EXCEPT`), read as "always except". The head
unit's own `VAdasOpOrTimeType` enum confirms the operators and names the
term: 1 = `ADAS_OP_MINUS`, 5 = `ADAS_TIME_YMF` (its fields are not
decoded); see [Parcel ADAS](Parcel-ADAS-Speed-Limits) → *Firmware names*.

Examples (decoded):

| restriction | reads as |
|---|---|
| type 1, drivable 00 | closed both ways 22:00–24:00 or 00:00–06:00 (night closure) |
| type 1, drivable 00 | closed both ways (Mon–Sat 08:00–08:45 or 12:45–13:00) except Jul–Aug (school street) |
| type 1, drivable 01 | only right → left (Mon–Sat 07:30–09:00 or 12:30–14:00) except Jul–Aug |
| type 1, drivable 00 | closed both ways Nov–Dec or Jan–Apr (winter closure) |

### Validation

* **Every tile, every layer:** records fill the section exactly, and
  `Σ no_of_op_or_time` = `drivable_oot_cnt`, in all tiles that have the
  section (`mp0` 10,411, `mg1` 4,139, `mg2` 1,521, `mg3` 355, `mg4` 30);
  `drivable_oot` fills its section exactly. 306,948 records, 0 errors.
* Type 1 records are mostly `drivable` 00 (closed while the time window
  applies); `traffic_type` takes 1, 2, 3 (meaning open).
