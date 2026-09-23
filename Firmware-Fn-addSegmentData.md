# `addSegmentData` — `DYNA_SegmentList::addSegmentData`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x798990` (VA `0xf7026684`)
- **True prologue start**: `0x798970` (VA `0xf7026664`)
- **Status**: 🟡 Found, reachable (7.97MB), not yet traced
- **Full mangled name**: `addSegmentData__16DYNA_SegmentListP8_tmc_segUsiP4vsegRUi`

Takes a `_tmc_seg` and a `vseg` — directly relevant to this project's
own TMC/segment work.

## Preview (first 5 instructions at the true start)

```
0x798970: stwu     r1, -0x30(r1)
0x798974: mflr     r0
0x798978: stw      r24, 0x10(r1)
0x79897c: stw      r25, 0x14(r1)
0x798980: stw      r26, 0x18(r1)
```

Not traced further yet — a concrete next step.
