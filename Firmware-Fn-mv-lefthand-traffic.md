# `mv_lefthand_traffic`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x75079c` (VA `0xf6fde490`)
- **True prologue start**: `0x7503dc` (VA `0xf6fde0d0`)
- **Status**: 🟡 Found, reachable (7.67MB), not yet traced
- **Full mangled name**: `mv_lefthand_traffic__FP8position` (2 real
  symbol-table records share this general name — see below)

Part of the maneuver-generator (`mv_*`) internals. Real, plausible
purpose given the name: deciding left-hand-traffic-specific maneuver
logic (relevant for e.g. UK/Ireland/Japan map data on this disc).

## Preview (first 5 instructions at the true start)

```
0x7503dc: stwu     r1, -0x1a0(r1)
0x7503e0: mflr     r0
0x7503e4: stw      r25, 0x184(r1)
0x7503e8: stw      r26, 0x188(r1)
0x7503ec: stw      r27, 0x18c(r1)
```

## Other, related symbol-table entries (not traced, listed for completeness)

The symbol table has multiple near-duplicate/overload records touching
this name, at different addresses — a reminder that this table can
contain real duplicate entries, not always a 1:1 name-to-function map:

- `mv_lefthand_traffic__FUl` — file offset `0xb3ddf0` (11.79MB,
  unreachable, 9MB+)
- `lefthand_traffic__FP8position` — file offset `0xaef49c` (11.47MB,
  unreachable, 9MB+)

Not traced further yet — a concrete next step.
