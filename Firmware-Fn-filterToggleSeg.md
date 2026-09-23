# `filterToggleSeg`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x607074` (VA `0xf6e94d68`)
- **True prologue start**: `0x606e64` (VA `0xf6e94b58`)
- **Status**: 🟡 Found, reachable (6.32MB), not yet traced
- **Full mangled name**: `filterToggleSeg__FP4vseg` (a global function,
  not a class method — `__F` mangling prefix)

Takes a single `vseg` argument — directly relevant to this project's
own segment-attribute work.

## Preview (first 5 instructions at the true start)

```
0x606e64: stwu     r1, -0x10(r1)
0x606e68: mflr     r0
0x606e6c: stw      r30, 8(r1)
0x606e70: stw      r31, 0xc(r1)
0x606e74: stw      r0, 0x14(r1)
```

Not traced further yet — a concrete next step.
