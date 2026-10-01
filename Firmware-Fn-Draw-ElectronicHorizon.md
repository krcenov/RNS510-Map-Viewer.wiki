# `Draw` — `ElectronicHorizon::Draw`

Part of [Firmware Reversing](Firmware-Reversing).

- **File offset**: `0x81e070` (VA `0xf70abd64`) — confirmed as the real
  entry point via a reliable source: a direct, already-verified
  `lis`/`addi` call site on [`registerBlocking`](Firmware-Fn-registerBlocking)
  (`CArr_DYNA_Main::registerBlocking`), not a cold symbol-table lookup.
- **Status**: 🟡* Partially traced — fully bounded (672 bytes,
  `0x81e070`-`0x81e384`, clean matching `blr`), but with a real
  stack-frame allocation (`stwu r1,-0x30(r1)`) appearing PARTWAY
  through rather than at the very start — the function's true entry
  (per the confirmed call site) does real work with no frame at all
  before that point, consistent with everything else learned this
  session about this codebase's unusual inline-data/frame layout, not
  independently resolved further.
- **Full mangled name**: `Draw__17ElectronicHorizonRC8MapPoint`

## Real, confirmed behavior

A genuine, self-contained **runtime tag/markup parser** — not a
geometry-drawing routine in the literal sense its name might suggest.
Scans a string character-by-character (`lbzu`/`lbz` with `extsb`, a
classic byte-by-byte string-scan idiom), explicitly checking for the
literal characters `'X'`/`'x'`, `'M'`/`'m'`, `'L'`/`'l'` in sequence
(case-insensitive) — i.e. detecting the literal tag/attribute name
`XML` (or `xml`) at the very start of its real logic. Continues
scanning for a `'>'` (`0x3e`) tag terminator, handles multi-character
lookahead (checking for several different fixed-length attribute-name
candidates via small jump-table-like byte-value comparisons), and
calls one real, confirmed LOCAL function via a direct relative branch
(`bl 0x81dfcc` — a guaranteed-correct target, no relocation needed to
resolve it, unlike most calls on this wiki) partway through.

## Net read

`ElectronicHorizon::Draw(const MapPoint&)` almost certainly doesn't
draw raw pixels/vectors itself — it parses an **XML-like markup string**
associated with the given `MapPoint` (plausibly an icon/symbol
description, or a styling/attribute string attached to electronic-
horizon point data) as its first real step, looking for tag boundaries
and named attributes, before presumably dispatching to real drawing
logic based on what it finds (not reached in the traced portion). This
is a genuinely unusual, concrete design detail for a real-time
automotive ADAS display feature — using a small embedded markup parser
rather than a fixed, compiled-in icon table.

## Callees

- `0x81dfcc` (direct relative call, not yet separately traced — the
  nearby, guaranteed-correct target this function calls while scanning
  for a tag's closing `>`)
