# `mv_generate_mnvr_name`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x5b54f8` (VA `0xf6e431ec`)
- **Nearest preceding prologue**: `0x5b5314` (VA `0xf6e43008`)
- **Status**: 🟡* Partially traced — same class of boundary ambiguity
  found on [`mv_check_turn`](Firmware-Fn-mv-check-turn); real code, but
  NOT confirmed to be this symbol's own complete, isolated body
- **Full mangled name**: `mv_generate_mnvr_name__FibP14Mv_Info_Struct`
  (global function, `int`, `bool`, `Mv_Info_Struct*`)

Part of the maneuver-generator (`mv_*`) internals — see
[`calculateManeuvers`](Firmware-Fn-calculateManeuvers) for the
subsystem's real entry point.

## A real boundary problem, verified against raw bytes

At `0x5b5344`/`0x5b5348`, the code does `stw r31,0(r31)` /
`stw r31,4(r31)` — using `r31` as BOTH the value stored and the target
address, before this function has loaded `r31` from any argument.
Verified directly against the raw file bytes (not a disassembly
artifact): `93 ff 00 00` / `93 ff 00 04`, exactly `stw r31,0(r31)` /
`stw r31,4(r31)`. Since `r31` is callee-saved, its value at a genuine
function ENTRY point is whatever the caller left it as — meaningless
until this function itself sets it. Using it as a valid pointer this
early means `r31` was almost certainly set up by code BEFORE this
prologue, the same "backward-scan found A prologue, not necessarily
THE right one" issue already confirmed on `mv_check_turn` — see the
general note on [Firmware Reversing](Firmware-Reversing).

## What was disassembled (real code, but see caveat above)

```
0x5b5314: stwu     r1, -0xa0(r1)
0x5b5318: mflr     r0
0x5b531c: stw      r29, 0x94(r1)
0x5b5320: stw      r30, 0x98(r1)
0x5b5324: stw      r31, 0x9c(r1)
0x5b5328: stw      r0, 0xa4(r1)
0x5b5334: mr       r29, r4                  ; arg2
0x5b5340: li       r10, 0
0x5b5344: stw      r31, 0(r31)              ; see boundary caveat above
0x5b5348: stw      r31, 4(r31)
0x5b534c: lwz      r9, 4(r29)
0x5b5350: lwz      r11, 4(r30)
0x5b5354: lwz      r0, 0(r9)
0x5b5358: stw      r10, 8(r30)
0x5b535c: cmpw     r0, r9
0x5b5360: stw      r11, 0x30(r1)
0x5b5364: stw      r0, 0x10(r1)
0x5b5368: stw      r9, 0x20(r1)
0x5b536c: beq      0x5b53bc
0x5b5370: lis      r9, -0x8f2
0x5b5374: addi     r31, r9, 0x74
0x5b5378: lwz      r9, 0x10(r1)             ; <- loop-back target
0x5b537c: addi     r3, r1, 0x40
0x5b5380: lwz      r0, 0x30(r1)
0x5b5384: mr       r4, r30
0x5b5388: addi     r6, r9, 8
0x5b538c: mtlr     r31
0x5b5390: addi     r5, r1, 0x50
0x5b5394: stw      r9, 0x78(r1)
0x5b5398: stw      r0, 0x50(r1)
0x5b539c: lwz      r0, 0(r9)
0x5b53a0: stw      r0, 0x10(r1)
0x5b53a4: stw      r9, 0x60(r1)
0x5b53a8: blrl                              ; virtual call, inside a real loop
0x5b53ac: lwz      r9, 0x10(r1)
0x5b53b0: lwz      r0, 0x20(r1)
0x5b53b4: cmpw     r9, r0
0x5b53b8: bne      0x5b5378                 ; loop -- this one stays within bounds
0x5b53bc: mr       r3, r30
0x5b53c0: lwz      r0, 0xa4(r1)
0x5b53c4: mtlr     r0
0x5b53c8: lwz      r29, 0x94(r1)
0x5b53cc: lwz      r30, 0x98(r1)
0x5b53d0: lwz      r31, 0x9c(r1)
0x5b53d4: addi     r1, r1, 0xa0
```
(reaches a real `blr` further on, at `0x5b5578`, after more virtual
calls not reproduced here for length — none of them loop backward past
the assumed start, unlike the `r31` issue at the very top.)

## Analysis

A real linked-list-style loop (`0x5b5378`-`0x5b53b8`: walk while
`lwz r9,4(r29)` chain doesn't return to its own head, calling a virtual
method each iteration) — that part is self-contained and doesn't have
the boundary problem. The genuine open question is confined to the
`r31` usage right at the top, before the loop.

## Callees

Not traced.
