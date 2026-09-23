# `mv_check_turn`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x587440` (VA `0xf6e15134`)
- **True prologue start**: `0x5872d0` (VA `0xf6e14fc4`)
- **Status**: 🟡 Found, reachable (5.80MB), not yet traced
- **Full mangled name**: `mv_check_turn__Fii` (global function, 2 `int` args)

Part of the maneuver-generator (`mv_*`) internals — see
[`calculateManeuvers`](Firmware-Fn-calculateManeuvers) for the
subsystem's real entry point.

## Preview (first 5 instructions at the true start)

```
0x5872d0: stwu     r1, -0x40(r1)
0x5872d4: mflr     r0
0x5872d8: stw      r28, 0x30(r1)
0x5872dc: stw      r29, 0x34(r1)
0x5872e0: stw      r30, 0x38(r1)
```

Not traced further yet — a concrete next step.
