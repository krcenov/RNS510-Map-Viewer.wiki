# `mv_generate_mnvr_name`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x5b54f8` (VA `0xf6e431ec`)
- **True prologue start**: `0x5b5314` (VA `0xf6e43008`)
- **Status**: 🟡 Found, reachable (5.99MB), not yet traced
- **Full mangled name**: `mv_generate_mnvr_name__FibP14Mv_Info_Struct`
  (global function, `int`, `bool`, `Mv_Info_Struct*`)

Part of the maneuver-generator (`mv_*`) internals — see
[`calculateManeuvers`](Firmware-Fn-calculateManeuvers) for the
subsystem's real entry point. Its own `Mv_Info_Struct` parameter
matches the class already named in README §3/the earlier
string-mining pass.

## Preview (first 5 instructions at the true start)

```
0x5b5314: stwu     r1, -0xa0(r1)
0x5b5318: mflr     r0
0x5b531c: stw      r29, 0x94(r1)
0x5b5320: stw      r30, 0x98(r1)
0x5b5324: stw      r31, 0x9c(r1)
```

Not traced further yet — a concrete next step.
