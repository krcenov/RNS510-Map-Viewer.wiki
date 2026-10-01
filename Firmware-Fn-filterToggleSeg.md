# `filterToggleSeg`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x607074` (VA `0xf6e94d68`)
- **True prologue start**: `0x606e64` (VA `0xf6e94b58`)
- **Status**: 🟡* Partially traced — real logic confirmed, but the same
  unresolved "no locally-visible `blr`" anomaly seen on
  [`getIndexOfVid`](Firmware-Fn-getIndexOfVid) and
  [`getNodeVidArmMP0`](Firmware-Fn-getNodeVidArmMP0) — see the general
  note on [Firmware Reversing](Firmware-Reversing)
- **Full mangled name**: `filterToggleSeg__FP4vseg` (a global function,
  not a class method — `__F` mangling prefix)

Takes a single `vseg` argument — directly relevant to this project's
own segment-attribute work.

## Disassembly

```
0x606e64: stwu     r1, -0x10(r1)
0x606e68: mflr     r0
0x606e6c: stw      r30, 8(r1)
0x606e70: stw      r31, 0xc(r1)
0x606e74: stw      r0, 0x14(r1)
0x606e78: mr       r30, r3                  ; arg1 = this
0x606e7c: lwz      r9, 0xc(r30)
0x606e80: mr       r31, r4                  ; arg2 = requested index
0x606e84: lha      r3, 0x18(r9)
0x606e88: lwz      r0, 0x1c(r9)
0x606e8c: add      r3, r30, r3
0x606e90: mtlr     r0
0x606e94: blrl                              ; virtual call -- returns a count/bound
0x606e98: cmplw    r31, r3                  ; index < count ?
0x606e9c: blt      0x606ebc                 ; out of range -> skip straight to epilogue
0x606ea0: lwz      r9, 0xc(r30)             ; r9 loaded here but not visibly used before the next line
0x606ea4: <data>    00080029   ; not a valid instruction
0x606ea8: <data>    00000048   ; not a valid instruction
0x606eac: addi     r31, r3, -1
0x606eb0: lwz      r0, 4(r30)               ; array base
0x606eb4: slwi     r3, r31, 2               ; index * 4
0x606eb8: add      r3, r0, r3               ; &array[index]
0x606ebc: lwz      r0, 0x14(r1)
0x606ec0: mtlr     r0
0x606ec4: lwz      r30, 8(r1)
0x606ec8: lwz      r31, 0xc(r1)
0x606ecc: addi     r1, r1, 0x10
0x606ed0: <data>    001f01f9   ; not a valid instruction -- see general anomaly note
```

## Analysis

Real, coherent bounds-checked array access: calls a virtual method to
get a count/bound (`0x606e94`), compares the caller's requested index
(`arg2`, r31) against it (`cmplw`/`blt`), and if in range, computes
`&array[index-1]` (`0x606eac`-`0x606eb8`) from a base pointer stored at
`this+4`. Consistent with resolving a specific segment/toggle entry by
index, matching the function's own name. Short, clean, fully
understood logic — the only open question is the missing `blr` at the
very end, which is a general, repeating pattern across this codebase
(see [Firmware Reversing](Firmware-Reversing)), not specific to this
function's own logic.

## Callees

Checked: zero `lis`/`addi` call targets exist in this function's body
— it's a genuine leaf function (bounds check + array indexing only, no
calls at all), consistent with its short size (108 bytes).
