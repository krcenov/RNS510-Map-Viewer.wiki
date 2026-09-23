# `getSegProperty` — `RoutePath::getSegProperty`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x7f6bac` (VA `0xf70848a0`)
- **True prologue start**: `0x7f6594` (VA `0xf7084288`)
- **Status**: 🟡* Partially traced — this function is genuinely much
  larger than every other function on this wiki (real `blr` return
  points confirmed at `0x7f6f30` and `0x7f7378`, meaning it spans at
  least ~3,556 bytes / ~890 instructions); a full line-by-line
  transcription would be excessive, so only the confirmed structural
  findings are documented below, not every instruction
- **Full mangled name**: `getSegProperty__9RoutePathUiR12_SegProperty`

## Confirmed structure

Real `stwu r1,-0x240(r1)` prologue (a 576-byte stack frame — by far the
largest of any function traced on this wiki, consistent with real,
substantial local work) saving `r14`-`r31`. Early body:

```
0x7f6594: stwu     r1, -0x240(r1)
0x7f6598: mflr     r0
0x7f659c: stw      r14, 0x1f8(r1)
...                                          ; r14-r31 saved, standard
0x7f65e4: stw      r0, 0x244(r1)
0x7f65e8: stw      r4, 0x1e4(r1)             ; save arg2
0x7f65ec: lis      r9, -0x91c
0x7f65f0: addi     r31, r9, -0x4ec8
0x7f65f4: stw      r3, 0x1e0(r1)             ; save arg1 (this)
0x7f65f8: lis      r4, -0x874
0x7f65fc: mtlr     r31
0x7f6600: addi     r4, r4, 0x5d14
0x7f6604: addi     r3, r1, 0x10
0x7f6608: mr       r24, r5
0x7f660c: mr       r21, r6
0x7f6610: lis      r30, -0x86d
0x7f6614: blrl                              ; virtual call #1 (constructor-shaped)
0x7f6618: lis      r4, -0x874
0x7f661c: mtlr     r31
0x7f6620: addi     r4, r4, 0x5d10
0x7f6624: addi     r3, r1, 0x20
0x7f6628: li       r8, 0
0x7f662c: stw      r8, 0x1e8(r1)             ; loop counter init
0x7f6630: blrl                              ; virtual call #2 (2nd constructor)
```

From there the function does REAL, substantial iteration: `0x1e8(r1)`
is used as a loop counter, incremented (`addi r8,r8,1` around `0x7f689c`)
and compared against the saved `arg2` (`0x1e4(r1)`) — a genuine
`for (i = 0; i < arg2; i++)` shape. Inside the loop: multiple more
virtual calls, a real linked-list/array traversal (`lwz r9,0xc(r9)` /
`srwi ...,2` — dividing a byte count by 4, a classic "count of 4-byte
elements" idiom), and — most notably — several **branchless boolean-
negation idioms** (`nor`/`addic ...,-1`/`subfe` sequences, e.g. around
`0x7f6a48`-`0x7f6a84` and `0x7f6b10`-`0x7f6b20`) used repeatedly to
test computed flags before conditionally constructing more sub-objects
on the stack (`addi r29,r1,0xf0` etc, each followed by its own
`mtlr`+`blrl`).

## Analysis

This reads as a genuine **segment-property enumerator**: given a
`RoutePath` and some count/index range (`arg2`), it loops, and for each
iteration constructs one or more temporary property/result objects via
virtual calls, testing several boolean conditions along the way
(possibly per-property availability flags) before populating the
output `_SegProperty` reference. This is consistent with the function's
own name and is real, substantial, purposeful code — but tracing the
EXACT meaning of each branch and sub-object would need the same kind of
deep, dedicated pass the 4 fully-traced functions on this wiki got, and
wasn't done here given the size.

## Callees

Not traced. Given the function's own size, its virtual-call targets are
a much bigger undertaking than the other pages' callees — a real,
scoped-out next step rather than a quick follow-up.
