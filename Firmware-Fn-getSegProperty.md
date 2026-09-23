# `getSegProperty` — `RoutePath::getSegProperty`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x7f6bac` (VA `0xf70848a0`)
- **True prologue start**: `0x7f6594` (VA `0xf7084288`)
- **Status**: 🟡 Found, reachable (8.35MB), not yet traced
- **Full mangled name**: `getSegProperty__9RoutePathUiR12_SegProperty`

Directly relevant: reads a `_SegProperty` out-parameter for a `RoutePath`.

## Preview (first 5 instructions at the true start)

```
0x7f6594: stwu     r1, -0x240(r1)
0x7f6598: mflr     r0
0x7f659c: stw      r14, 0x1f8(r1)
0x7f65a0: stw      r15, 0x1fc(r1)
0x7f65a4: stw      r16, 0x200(r1)
```

Not traced further yet — a concrete next step. Note the unusually
large stack frame (`0x240`) — this function likely does substantial
local work.
