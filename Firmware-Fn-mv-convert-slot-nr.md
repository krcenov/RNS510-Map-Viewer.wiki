# `mv_convert_slot_nr`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x791580` (VA `0xf701f274`)
- **True prologue start**: `0x7914d0` (VA `0xf701f1c4`)
- **Status**: 🟡 Found, reachable (7.94MB), not yet traced
- **Full mangled name**: `mv_convert_slot_nr__FPi` (global function,
  `int*` argument)

Part of the maneuver-generator (`mv_*`) internals.

## Preview (first 5 instructions at the true start)

```
0x7914d0: stwu     r1, -0xd0(r1)
0x7914d4: mflr     r0
0x7914d8: stw      r31, 0xcc(r1)
0x7914dc: stw      r0, 0xd4(r1)
0x7914e0: mr       r31, r1
```

Not traced further yet — a concrete next step.
