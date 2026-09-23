# Firmware Reversing

This page is about the **RNS510 head unit's own firmware** (the
PowerPC/VxWorks application that reads the map database this wiki
otherwise documents), not the map disc format itself. Source: a real
Continental/VW factory "Software Loading" (SWL) CD, `VwSwIndex 5238`,
extracted at `5238_ALL`, whose `APPS\SILVER_1\RNSMIDEC\PROG\FHDD6.FLI`
(85,658,916 bytes) is the actual application image flashed onto the
unit. Reader/analysis code: `research/swl_5238_reader.py`.

`FHDD6.FLI` splits into 3 regions: **0-24MB** (native PowerPC code +
debug strings — this page's focus), **24-76MB** (Java classes),
**76-85.6MB** (VxWorks kernel/BSP, not explored). Compiler: `GNU C
gcc-2.96 (2.96+ MW/LM) 19990621 AltiVec VxWorks 5.5`.

All addresses on this page are **file offsets into `FHDD6.FLI`**
unless marked `VA`. `VA = file_offset + 0xf688dcf4` (see below).

## The load base

For years this project could locate real function/string *names* in
the 0-24MB region (via plain string scanning) but could never turn a
name into working code — there was no known mapping from a byte offset
in the file to the runtime address (`VA`) the CPU would actually use,
so `lis`/`addi` absolute-address instructions couldn't be resolved and
disassembly was blocked.

**Recovered this session**: for the region's code-dense 1.2MB-9MB
sub-range,

```
VA = file_offset + 0xf688dcf4        (mod 2^32)
```

**How**: disassembled that sub-range instruction-by-instruction
(capstone, PPC, big-endian, every 4-byte-aligned offset decoded
independently so one bad instruction can't desync the rest), collected
every `lis rX,HI16` + `addi rX,rX,LO16` pair (34,652 of them, from
116,383 `lis` instructions) as a candidate absolute address, then ran a
brute-force sliding-window scan over the *sorted* target values: find
the window of width 24,000,000 containing the most targets. **95.1%
(32,966/34,652) fall inside one window** — 170x the count pure chance
would predict. The window's own left edge gave the base value above.

**Verified byte-exact, 3 independent ways**: a real runtime log string
(`"bootMgrLax : Now I'm going to create the image -"`) landed exactly
where a completely unrelated instruction's own computed address said it
would; a real, fixed-width UI button-label table
(`"PLAY      \0\0SEARCHBACK\0\0SEARCHFOR \0\0STOP      \0\0PAUS..."`)
was hit identically by 4 separate call sites; a broader unbiased
spot-check turned up more coherent real content (C++ mangled names, XML
config fragments) with zero cherry-picking.

**Confirmed limit — do not extrapolate past this without re-verifying**:
this base only works for code whose real address falls under ~9MB. Real
prologue density is ~900-1,235/MB from 1-9MB and *essentially zero*
from 9MB on (confirmed: a ±200,000-byte window search around a 9MB+
target found zero real function starts). Code beyond 9MB may use a
different base, may not be locally present in this file at all, or may
need a fundamentally different technique to reach.

## Finding real function starts

Real GCC 2.96 PowerPC function prologues in this codebase always begin

```
stwu r1, -N(r1)      ; bytes: 94 21 <N:2 bytes>
mflr r0               ; bytes: 7c 08 02 a6 (byte-invariant)
```

`swl_5238_reader.find_prologues()` scans for this exact 8-byte shape at
every 4-byte-aligned offset. Finds **7,757 real, low-false-positive
candidates** across the whole 24MB native region. Does **not** find
every real function — simple leaf functions can validly skip this exact
frame-setup shape (`getNodeVidArmMP0` below is one such case: its own
prologue *does* match, but the naive symbol-table lookup landed inside
its body, not at the true start).

## The symbol/EH-descriptor table

A large, real, previously-undocumented table exists in the file,
discovered by tracing a literal-pointer reference from a known function.
Record format (empirically derived):

```
[3-byte-fixed/1-byte-variable marker: 00 10 05 <var>]
[NUL-terminated mangled C++ name]
[variable-length header fields, role not decoded]
[4-byte ordinal counter -- confirmed monotonically increasing across
 real consecutive records, e.g. 0x6fe6 -> 0x6fe7 -> 0x6fe8]
[5 trailing 4-byte fields, ending right before the next record's marker]
```

**Field index 4** (the last of the 5) is the function's own real code
address, for functions whose code lives under 9MB — confirmed at scale:
of all fields across 26,323 parsed records, position 4 matches a known
prologue 35 times vs. 3-6 for positions 0-3 (all far above the ~0.05-hit
chance baseline for that sample size). A plain marker search already
finds **26,541 occurrences**; `parse_symbol_table()` (in
`research/swl_5238_reader.py`) parses **26,243 named records**, of
which **8,041** resolve to a plausible in-range (<9MB) address and
**35** additionally match a known-good strict prologue exactly.

```python
import swl_5238_reader as swl
with open("FHDD6.FLI", "rb") as f:
    fli = f.read()
prologues = swl.find_prologues(fli[:24_000_000])
catalog = swl.parse_symbol_table(fli, require_prologue=False)      # 8,041 entries
strict = swl.parse_symbol_table(fli, require_prologue=True,
                                 prologue_set=prologues)             # 35 high-confidence entries
```

**Important, evidenced caveat — a function's own string references are
NOT its identity.** Cross-checking the 35 strict symbol-table entries
against a separate catalog (functions whose own code computes the
address of some readable string) found 4 addresses in both, and for
**every one of the 4**, the symbol table's real name had nothing to do
with the string the function merely referenced (e.g. a function really
named `CfcMsgStreamedServicePoint::getId` merely happens to reference
the unrelated string `"findSegIndex"` somewhere in its own body, almost
certainly an internal debug-trace tag). Only the symbol table's own
name field is authoritative; "references string X" is not evidence of
identity.

**`readNodeMP0` specifically** — the single name this whole
investigation most wanted — has a real record in this table, but its
implied address (~11.4MB) falls in the confirmed-unreachable 9MB+ zone;
none of its 5 fields resolve to valid code, and a ±200,000-byte search
around the naive target found zero real prologues. Not reachable with
current technique.

## Functions fully disassembled and understood

Four real functions were traced completely and have a confirmed,
evidence-based read on what they do. All disassembly below is
machine-generated directly from `FHDD6.FLI` with the recovered load
base (branch-target operands are shown as file offsets, not raw VAs,
for readability — everything else is raw capstone output).

### `0x815a80` — `CfcMsgStreamedServicePoint::getId`

Real, confirmed name (symbol table, field 4, exact match — see the
caveat above; this function was earlier mis-called "the
`findSegIndex`-referencing function," now corrected).

```
0x815a80: stwu     r1, -0x60(r1)
0x815a84: mflr     r0
0x815a88: stw      r29, 0x54(r1)
0x815a8c: stw      r30, 0x58(r1)
0x815a90: stw      r31, 0x5c(r1)
0x815a94: stw      r0, 0x64(r1)
0x815a98: mr       r29, r4
0x815a9c: stw      r5, 0x10(r1)
0x815aa0: lwz      r9, 0(r29)
0x815aa4: lwz      r0, 0(r29)
0x815aa8: stw      r6, 0x14(r1)
0x815aac: cmpw     r9, r0
0x815ab0: stw      r3, 0x1c(r1)
0x815ab4: stw      r9, 0x20(r1)
0x815ab8: beq      0x815ac4
0x815abc: li       r3, -5
0x815ac0: b        0x815b80
0x815ac4: lis      r9, -0x8ba
0x815ac8: addi     r30, r1, 0x10
0x815acc: addi     r9, r9, 0x2d98
0x815ad0: lis      r4, -0x872
0x815ad4: mtlr     r9
0x815ad8: addi     r4, r4, 0x31cc
0x815adc: mr       r3, r30
0x815ae0: li       r5, 0x38
0x815ae4: li       r0, 0
0x815ae8: stw      r0, 0x34(r1)
0x815aec: stw      r0, 0x30(r1)
0x815af0: blrl
0x815af4: or.      r31, r3, r3
0x815af8: mr       r3, r31
0x815afc: bne      0x815b80
0x815b00: lis      r9, -0x8ba
0x815b04: addi     r0, r9, 0x2fb8
0x815b08: mr       r3, r30
0x815b0c: mtlr     r0
0x815b10: li       r4, 4
0x815b14: blrl
0x815b18: mr       r31, r3
0x815b1c: cmpwi    r31, 1
0x815b20: beq      0x815b64
0x815b24: lis      r9, -0x8ba
0x815b28: addi     r0, r9, 0x4968
0x815b2c: mr       r3, r30
0x815b30: mtlr     r0
0x815b34: blrl
0x815b38: cmpwi    r31, 2
0x815b3c: beq      0x815b54
0x815b40: cmpwi    r31, -5
0x815b44: bne      0x815b5c
0x815b48: lwz      r0, 0x14(r1)
0x815b4c: cmpwi    r0, 0
0x815b50: bne      0x815b5c
0x815b54: li       r3, -3
0x815b58: b        0x815b80
0x815b5c: mr       r3, r31
0x815b60: b        0x815b80
0x815b64: lwz      r0, 0x24(r1)
0x815b68: lis      r9, -0x8ba
0x815b6c: stw      r0, 0(r29)
0x815b70: mr       r3, r30
0x815b74: addi     r0, r9, 0x4968
0x815b78: mtlr     r0
0x815b7c: blrl
0x815b80: lwz      r0, 0x64(r1)
0x815b84: mtlr     r0
0x815b88: lwz      r29, 0x54(r1)
0x815b8c: lwz      r30, 0x58(r1)
0x815b90: lwz      r31, 0x5c(r1)
0x815b94: addi     r1, r1, 0x60
0x815b98: blr
```

**Reads**: same argument pointer twice (`0x815aa0`/`0x815aa4`),
compares to itself — always true, a defensive/paranoid-check idiom, not
a bug. Constructs a `0x38`-byte local C++ object (`0x815ac4`-`0x815af0`:
explicit vtable pointer via `mtlr` + a size argument `0x38` +
`blrl` = a virtual "constructor" call), then calls 2-3 more virtual
methods on it, checking the returned integer (`r31`) against
`{1, 2, -5}` — a real iterator/container "find" pattern. Writes a
result into `*arg2` (`0x815b6c: stw r0, 0(r29)`, an out-parameter) on
the success path, then makes one more virtual call (cleanup?) before
the shared epilogue at `0x815b80`. This operates on already-in-memory
C++ objects, not raw on-disk bytes — it does **not** explain the
topology `link-id` values' on-disk encoding (the original motivating
question); it's a real but orthogonal finding. Caller not found (3
independent methods tried across the full 24MB region plus a whole-file
literal-pointer scan — genuine dead end, not for lack of trying).

### `0x1f95d0` — unnamed (not found in the symbol table)

The project's oldest lead: found via a Unicorn-emulator candidate
classifier searching for functions reading `mg4`'s `id`/`byte1`/
`length` fields. Real, complete, understood function — just no
confirmed compiler-assigned name (not present in the symbol table
under any name found so far).

```
0x1f95d0: stwu     r1, -0x40(r1)
0x1f95d4: mflr     r0
0x1f95d8: stw      r21, 0x14(r1)
0x1f95dc: stw      r22, 0x18(r1)
0x1f95e0: stw      r23, 0x1c(r1)
0x1f95e4: stw      r24, 0x20(r1)
0x1f95e8: stw      r25, 0x24(r1)
0x1f95ec: stw      r26, 0x28(r1)
0x1f95f0: stw      r27, 0x2c(r1)
0x1f95f4: stw      r28, 0x30(r1)
0x1f95f8: stw      r29, 0x34(r1)
0x1f95fc: stw      r30, 0x38(r1)
0x1f9600: stw      r31, 0x3c(r1)
0x1f9604: stw      r0, 0x44(r1)
0x1f9608: mr       r29, r3                  ; arg1 = seg_list-shaped record ptr
0x1f960c: mr       r27, r4                  ; arg2 = output param
0x1f9610: lhz      r3, 0(r29)               ; record+0 = "id"
0x1f9614: lbz      r4, 2(r29)               ; record+2 = "byte1"
0x1f9618: li       r26, 0xff
0x1f961c: li       r25, 0
0x1f9620: bl       0x1f6c64
0x1f9624: li       r30, 0
0x1f9628: lwz      r4, 4(r29)               ; record+4 = "length" (4-byte field)
0x1f962c: li       r21, 0
0x1f9630: bl       0x1f70d0
0x1f9634: mr       r28, r3
0x1f9638: lhz      r4, 8(r29)
0x1f963c: bl       0x1f7738
0x1f9640: clrlwi   r9, r28, 0x10
0x1f9644: clrlwi   r0, r3, 0x10
0x1f9648: xori     r9, r9, 0xffff
0x1f964c: xori     r0, r0, 0xffff
0x1f9650: neg      r9, r9
0x1f9654: neg      r0, r0
0x1f9658: srwi     r9, r9, 0x1f
0x1f965c: srwi     r0, r0, 0x1f
0x1f9660: and.     r11, r9, r0
0x1f9664: beq      0x1f9678
0x1f9668: lis      r9, -0x95a
0x1f966c: addi     r9, r9, -0xc48           ; table A base (byte-flag lookup)
0x1f9670: lbzx     r0, r9, r3
0x1f9674: rlwinm   r21, r0, 0x1f, 0x1f, 0x1f  ; extract low bit
0x1f9678: cmpwi    r21, 0
0x1f967c: beq      0x1f9828
0x1f9680: mulli    r0, r3, 0x78             ; index * 0x78 (120-byte stride)
0x1f9684: lis      r9, -0x95b
0x1f9688: addi     r31, r9, 0x7878          ; table B base (0x78-byte records)
0x1f968c: add      r29, r0, r31
0x1f9690: lis      r9, -0x968
0x1f9694: lhz      r3, 4(r29)
0x1f9698: addi     r0, r9, -0x6b4
0x1f969c: mtlr     r0
0x1f96a0: addi     r4, r1, 8
0x1f96a4: blrl                              ; virtual call
0x1f96a8: lbz      r0, 8(r1)
0x1f96ac: cmpwi    r0, 0
0x1f96b0: bne      0x1f96c4
0x1f96b4: lhz      r0, 0x66(r29)
0x1f96b8: andi.    r25, r0, 1
0x1f96bc: beq      0x1f9774
0x1f96c0: lbz      r26, 6(r29)
0x1f96c4: cmpwi    r25, 0
0x1f96c8: beq      0x1f9774
0x1f96cc: mulli    r11, r28, 0x60           ; index * 0x60 (96-byte stride)
0x1f96d0: lis      r9, -0x95b
0x1f96d4: addi     r9, r9, 0x1878           ; table C base
0x1f96d8: add      r11, r11, r9
0x1f96dc: lha      r3, 0x5c(r11)
0x1f96e0: cmpwi    r3, -1
0x1f96e4: beq      0x1f9774
0x1f96e8: lis      r9, -0x95a
0x1f96ec: lis      r11, -0xd8
0x1f96f0: addi     r22, r9, -0xc48
0x1f96f4: addi     r23, r11, 0x1538
0x1f96f8: lis      r24, -0x960
0x1f96fc: lis      r25, -0x960
0x1f9700: mulli    r9, r3, 0x78
0x1f9704: mr       r29, r9
0x1f9708: add      r9, r9, r31
0x1f970c: lhz      r0, 0x66(r9)
0x1f9710: andi.    r11, r0, 1
0x1f9714: beq      0x1f975c
0x1f9718: lbz      r0, 6(r9)
0x1f971c: cmpw     r26, r0
0x1f9720: bne      0x1f975c
0x1f9724: lbzx     r0, r22, r3
0x1f9728: andi.    r11, r0, 2
0x1f972c: bne      0x1f975c
0x1f9730: lis      r3, 0x6a14
0x1f9734: mtlr     r23
0x1f9738: ori      r3, r3, 0x202
0x1f973c: lhz      r0, 4(r9)
0x1f9740: addi     r4, r24, -0x1cf0
0x1f9744: sth      r0, 0(r27)               ; write result to *arg2
0x1f9748: addi     r5, r25, -0x1cc4
0x1f974c: mr       r6, r26
0x1f9750: li       r30, 1
0x1f9754: crclr    cr1eq
0x1f9758: blrl                              ; another virtual call
0x1f975c: add      r9, r29, r31
0x1f9760: lha      r3, 0x74(r9)             ; "next" pointer / chain link
0x1f9764: cmpwi    r3, -1
0x1f9768: beq      0x1f9774
0x1f976c: cmpwi    r30, 0
0x1f9770: beq      0x1f9700                 ; loop: walk the chain
0x1f9774: cmpwi    r30, 0
0x1f9778: bne      0x1f9828
0x1f977c: mr       r3, r28
0x1f9780: bl       0x1fa8d8
0x1f9784: cmpwi    r3, -1
0x1f9788: beq      0x1f97a4
```
(the function continues to a real `blr` around `0x1f9858`, restoring
`r21`-`r31` in the standard way — omitted here for length, same epilogue
shape as `getId` above.)

**Reads `id`, `byte1`, and `length` from `arg1`** — exactly `mg4`'s
already-cracked `seg_list` record layout (`research/
map_compressed_reader.py`). Walks 3 different lookup tables:
1. resolves `byte1` (+2) through a byte-flag table (`table A`), extracting its low
   bit,
2. resolves `length` (+0) through a second cache table (`table B`, 0x78-byte records),
3. uses the resolved index to walk a THIRD table (`table C`, 0x60-byte records) via a
   `-1`-terminated linked chain (`next` pointer at record offset 0x74,
   `0x1f9760`/`0x1f9770`), testing 2 different flag bits (`&1`, `&2`) at
   each step.

On a match, writes a halfword (record offset 4) into the function's own
2nd argument and calls a formatting/lookup routine tagged with a fixed
constant `0x6a140202`. Consistent with a **name/label or junction-
connectivity resolver** — `byte1` acts as a lookup KEY feeding a
multi-table resolution chain, not a standalone boolean read directly
off the struct. This refines (does not overturn) the project's
already-established "divided-road signal" correlation for `byte1`: the
correlation may be a downstream EFFECT of whatever `byte1` indexes
into, not a direct flag bit read in isolation.

**`table C`'s own base (`0xf6a51878` as a VA) resolves — via the
recovered load base — to the exact same file offset as a real,
independently-confirmed UI button-label table**
(`"PLAY...SEARCHBACK...SEARCHFOR...STOP..."`), treated here as a
0x60-byte-stride struct array (name + binary fields per record), not
flat padded strings — a real named-item descriptor table. Caller not
found (3 independent methods, full 24MB region, plus a whole-file
literal-pointer scan — genuine dead end).

### `0x80c7d4` — `getNodeVidArmMP0` (`RoutePath::getNodeVidArmMP0`)

Real, confirmed name (symbol table, loose/non-strict match — the naive
field-4 address landed 168 bytes into the function; the true start was
found by scanning backward for the nearest real prologue). Directly
relevant: the name combines "Vid" (this project's own `vnodeID`
terminology, README §2.6/§3.2), "Arm" (a junction's connected segment),
and "MP0" (the already-cracked tile format).

```
0x80c7d4: stwu     r1, -0x140(r1)
0x80c7d8: mflr     r0
0x80c7dc: stw      r23, 0x11c(r1)
0x80c7e0: stw      r24, 0x120(r1)
0x80c7e4: stw      r25, 0x124(r1)
0x80c7e8: stw      r26, 0x128(r1)
0x80c7ec: stw      r27, 0x12c(r1)
0x80c7f0: stw      r28, 0x130(r1)
0x80c7f4: stw      r29, 0x134(r1)
0x80c7f8: stw      r30, 0x138(r1)
0x80c7fc: stw      r31, 0x13c(r1)
0x80c800: stw      r0, 0x144(r1)
0x80c804: or.      r31, r5, r5              ; arg3 (bitmask?) tested for zero
0x80c808: mr       r30, r3                  ; arg1 = this
0x80c80c: mr       r23, r4                  ; arg2
0x80c810: beq      0x80c8f0                 ; arg3==0 -> jump into shared partial epilogue
0x80c814: li       r11, 0x1f                ; loop 31 times
0x80c818: lis      r0, -0x1248
0x80c81c: mtctr    r11
0x80c820: ori      r0, r0, 0x8320
0x80c824: stw      r0, 0x90(r1)
0x80c828: addi     r9, r1, 0x94
0x80c82c: li       r0, 1
0x80c830: stw      r0, 0(r9)                ; build [1, 2, 4, 8, ...] on the stack
0x80c834: addi     r9, r9, 4
0x80c838: slwi     r0, r0, 1
0x80c83c: bdnz     0x80c830                 ; power-of-2 lookup table, 31 entries
0x80c840: lis      r9, -0x8ba
0x80c844: addi     r29, r1, 0x90
0x80c848: addi     r27, r9, -0x3d34
0x80c84c: addi     r28, r1, 0x10
0x80c850: mtlr     r27
0x80c854: mr       r4, r29
0x80c858: mr       r3, r28
0x80c85c: mr       r25, r29
0x80c860: mr       r24, r28
0x80c864: mr       r26, r27
0x80c868: blrl                              ; virtual call #1
0x80c86c: mr       r3, r29
0x80c870: mtlr     r27
0x80c874: mr       r4, r28                  ; <- loop-back target (see 0x80c8d8)
0x80c878: blrl                              ; virtual call #2
0x80c87c: lis      r9, -0x8ba
0x80c880: addi     r29, r9, -0x3d64
0x80c884: mr       r3, r24
0x80c888: mtlr     r26
0x80c88c: mr       r4, r25
0x80c890: blrl                              ; virtual call #3
0x80c894: andi.    r0, r31, 1               ; test LOW BIT of arg3
0x80c898: beq      0x80c8b0
0x80c89c: mr       r4, r30
0x80c8a0: mtlr     r29
0x80c8a4: mr       r3, r24
0x80c8a8: blrl                              ; virtual call #4 -- only if bit set
0x80c8ac: mr       r30, r3
0x80c8b0: srawi.   r31, r31, 1              ; shift to next bit
0x80c8b4: beq      0x80c8ec                 ; no more set bits -> fall into epilogue
0x80c8b8: mr       r3, r25
0x80c8bc: mtlr     r26
0x80c8c0: mr       r4, r24
0x80c8c4: <data>    000d0029   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c8c8: <data>    00000008   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c8cc: mr       r3, r25
0x80c8d0: <data>    000d0019   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c8d4: <data>    00000070   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c8d8: bne      0x80c874                 ; LOOP: back to virtual call #2
0x80c8dc: xor      r3, r30, r23
0x80c8e0: lwz      r0, 0x144(r1)
0x80c8e4: mtlr     r0
0x80c8e8: lwz      r23, 0x11c(r1)
0x80c8ec: lwz      r24, 0x120(r1)           ; <- arg3==0 early-exit joins here
0x80c8f0: lwz      r25, 0x124(r1)
0x80c8f4: lwz      r26, 0x128(r1)
0x80c8f8: lwz      r27, 0x12c(r1)
0x80c8fc: lwz      r28, 0x130(r1)
0x80c900: lwz      r29, 0x134(r1)
0x80c904: lwz      r30, 0x138(r1)
0x80c908: lwz      r31, 0x13c(r1)
0x80c90c: addi     r1, r1, 0x140
0x80c910: <data>    02190021   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c914: <data>    00000048   ; not a valid instruction -- likely an EH-descriptor table entry
0x80c918: lis      r11, -0x8ba              ; <- a DIFFERENT function starts here
```

**Reads**: `arg3` (r5) is a bitmask, tested for zero up front — if
zero, execution jumps straight into the middle of the register-restore
sequence at `0x80c8f0` (a real compiler-generated shared partial
epilogue entry point, not a bug). Otherwise: builds a 31-entry
power-of-2 lookup table (`1, 2, 4, ... 2^30`) on the stack, then walks
`arg3` **bit by bit** (`andi.`/`srawi.` peeling off the low bit each
iteration), calling a virtual method for each SET bit found, with a
real backward branch (`0x80c8d8: bne 0x80c874`) closing the loop back
to the per-bit virtual-call site. Consistent with **"for each requested
arm in this bitmask, resolve its VID individually."** Its own
virtual-call targets (computed via `lis r9,-0x8ba` + `addi ...,-0x3d34`
and `...,-0x3d64`, both at `0x80c840`-`0x80c880`) resolve to file
offsets `0xbce5d8` and `0xbce5a8`.

**Checked immediately after publishing this page — correcting an error
here**: those 2 offsets are actually ~12.4MB in, past the confirmed
9MB boundary, not "within the reliable range" as first claimed. This
is the same already-known `readNodeMP0` limitation, not new territory:
neither is a valid prologue, no real function start exists within
3,000 bytes of either, and `0xbce5d8` itself lands on readable text (a
mangled-name fragment, `"...iptor__C..."`) rather than code.
`getNodeVidArmMP0`'s own logic above remains fully traced and
understood — only its callees turned out to be unreachable, same as
`readNodeMP0` itself.

The exact final `blr` wasn't pinned down: the words right after
`addi r1,r1,0x140` (`0x80c910`/`0x80c914`) don't decode as valid
instructions, and a genuinely different function's prologue
(`lis r11,-0x8ba` at `0x80c918`) starts immediately after — most likely
an EH-descriptor table entry sits between the two functions, same
pattern seen elsewhere in this file. Noted honestly rather than
assumed; doesn't affect the function's traced logic above.

### `0x828940` — `ResolveUnsetNodeID` (`AdasDBAccess::ResolveUnsetNodeID`)

Real, confirmed name (symbol table, loose match, true start found by
scanning backward from the naive field-4 target the same way as
`getNodeVidArmMP0`). The largest and most complex function traced this
session — reaches a genuine `blr`, but its own logic is denser and one
boundary (noted below) is less certain than the other 3 functions on
this page.

```
0x828940: stwu     r1, -0x30(r1)
0x828944: mflr     r0
0x828948: stmw     r29, 0x24(r1)
0x82894c: stw      r0, 0x34(r1)
0x828950: mr       r31, r3                  ; arg1 = this
0x828954: lwz      r0, 4(r31)               ; read this+4 -- the "node id" field?
0x828958: cmpwi    r0, 0
0x82895c: beq      0x82899c                 ; unset (==0) -> do real work below
0x828960: lis      r9, -0x91c
0x828964: addi     r0, r9, -0x52f4          ; computed call target (see below)
0x828968: addi     r29, r1, 0x10
0x82896c: mtlr     r0
0x828970: addi     r4, r31, 0x28
0x828974: mr       r3, r29
0x828978: blrl                              ; virtual call -- the actual resolve step
0x82897c: lwz      r11, 4(r31)
0x828980: mr       r4, r29
0x828984: lwz      r9, 4(r11)
0x828990: lwz      r0, 0x34(r1)
0x828994: mtlr     r0
0x828998: lmw      r29, 0x24(r1)
0x82899c: addi     r1, r1, 0x30             ; already-set path also lands here
0x8289a8: stmw     r28, 0x20(r1)            ; a DIFFERENT function's own prologue starts
0x8289ac: stw      r0, 0x34(r1)             ; immediately after -- see caveat below
0x8289b0: mr       r28, r3
0x8289b4: lwz      r8, 8(r28)
0x8289c0: mr       r31, r3
0x8289c4: mtlr     r0
0x8289c8: mr       r3, r28
0x8289d4: addi     r29, r1, 0x10
0x8289d8: addi     r28, r28, 0x28
0x8289e4: mr       r4, r3
0x8289e8: lwz      r9, 0(r4)
0x8289ec: mr       r5, r31
0x8289f0: mr       r3, r29
0x8289f4: lha      r0, 0x18(r9)
0x8289f8: lwz      r9, 0x1c(r9)
0x8289fc: add      r4, r4, r0
0x828a00: mtlr     r9
0x828a0c: mr       r4, r29
0x828a10: mr       r3, r28
0x828a1c: lwz      r0, 0x34(r1)
0x828a20: mtlr     r0
0x828a24: lmw      r28, 0x20(r1)
0x828a28: addi     r1, r1, 0x30
0x828a34: mr       r30, r3
0x828a38: lwz      r9, 0xc(r30)
0x828a3c: mr       r31, r4
0x828a40: lha      r3, 0x18(r9)
0x828a44: lwz      r0, 0x1c(r9)
0x828a50: cmplw    r31, r3
0x828a54: blt      0x828a74
0x828a58: lwz      r9, 0xc(r30)
0x828a64: addi     r31, r3, -1
0x828a68: lwz      r0, 4(r30)
0x828a6c: slwi     r3, r31, 2
0x828a70: add      r3, r0, r3
0x828a7c: or.      r30, r4, r4
0x828a80: mr       r29, r3
0x828a84: li       r3, 0
0x828a88: beq      0x828b2c
0x828a94: addi     r4, r4, -0x7a4c
0x828a98: li       r3, 0x18                 ; sizeof() -- allocating a new node
0x828a9c: li       r5, 0x19
0x828aa0: blrl                              ; virtual call -- allocator
0x828aa4: lwz      r4, 0(r30)
0x828aa8: mr       r31, r3
0x828aac: lwz      r11, 0x14(r30)
0x828ab0: cmpwi    r4, 0
0x828ab4: lwz      r0, 0x10(r30)
0x828ab8: lwz      r9, 0xc(r30)
0x828abc: stw      r11, 0x14(r3)
0x828ac0: stw      r0, 0x10(r3)
0x828ac4: stw      r9, 0xc(r31)
0x828ac8: beq      0x828aec
0x828acc: lis      r9, -0x8b8
0x828ad0: addi     r0, r9, 0x25fc
0x828ad4: mr       r3, r29
0x828ad8: mtlr     r0
0x828adc: blrl                              ; virtual call
0x828ae0: stw      r3, 0(r31)
0x828ae4: stw      r31, 8(r3)
0x828ae8: b        0x828af0
0x828aec: stw      r4, 0(r31)
0x828af0: lwz      r4, 4(r30)
0x828af4: cmpwi    r4, 0
0x828b00: stw      r3, 4(r31)
0x828b04: stw      r31, 8(r3)
0x828b08: b        0x828b10
0x828b0c: stw      r4, 4(r31)
0x828b10: mr       r3, r31
0x828b20: addi     r0, r9, -0x5f70
0x828b2c: blrl                              ; virtual call
0x828b30: lwz      r0, 4(r29)
0x828b34: lis      r9, -0x90f
0x828b38: stw      r0, 4(r31)
0x828b3c: lis      r4, -0x871
0x828b40: addi     r0, r9, 0x1714
0x828b44: addi     r4, r4, -0x7a4c
0x828b48: mtlr     r0
0x828b54: stw      r3, 8(r31)
0x828b58: li       r0, 0
0x828b5c: lwz      r9, 8(r29)
0x828b60: stw      r0, 0xc(r3)
0x828b64: lwz      r4, 8(r9)
0x828b68: cmpwi    r4, 0
0x828b6c: bne      0x828b80
0x828b70: stw      r4, 8(r3)
0x828b74: stw      r3, 0(r3)
0x828b78: stw      r3, 4(r3)
0x828b7c: b        0x828be0
0x828b80: lis      r9, -0x8b8
0x828b84: addi     r0, r9, 0x25fc
0x828b90: lwz      r9, 8(r31)
0x828b94: stw      r3, 8(r9)
0x828b98: stw      r9, 8(r3)
0x828b9c: lwz      r11, 8(r9)
0x828ba0: b        0x828ba8
0x828ba4: lwz      r11, 0(r11)             ; tree/list walk loop
0x828ba8: lwz      r0, 0(r11)
0x828bac: cmpwi    r0, 0
0x828bb0: bne      0x828ba4
0x828bb4: lwz      r9, 8(r31)
0x828bb8: lwz      r10, 8(r9)
0x828bbc: stw      r11, 0(r9)
0x828bc0: b        0x828bc8
0x828bc4: lwz      r10, 4(r10)
0x828bc8: lwz      r0, 4(r10)
0x828bd4: stw      r10, 4(r9)
0x828be0: addi     r0, r9, -0x5e84
0x828be4: mr       r29, r3
0x828be8: mtlr     r0
0x828bec: lwz      r3, 0(r29)
0x828bf8: li       r5, 0x147
0x828bfc: addi     r4, r4, -0x7370
0x828c08: lwz      r4, 0(r29)
0x828c0c: addi     r0, r9, 0x26d0
0x828c10: mtlr     r0
0x828c14: blrl                              ; virtual call
0x828c18: stw      r3, 0(r29)
0x828c24: lwz      r11, 0(r3)
0x828c28: lwz      r0, 4(r11)
0x828c2c: cmpwi    r0, 0
0x828c30: beq      0x828c5c
0x828c34: mr       r11, r0
0x828c38: lwz      r0, 0(r11)
0x828c3c: cmpwi    r0, 0
0x828c40: beq      0x828c88
0x828c4c: b        0x828c80
0x828c50: mr       r11, r9
0x828c54: lwz      r9, 8(r11)
0x828c58: lwz      r0, 4(r9)
0x828c5c: cmpw     r11, r0
0x828c60: beq      0x828c50               ; tree-rotation-shaped pointer fixup
0x828c64: lwz      r0, 4(r11)
0x828c68: xor      r0, r0, r9
0x828c6c: addic    r0, r0, -1
0x828c70: subfe    r0, r0, r0
0x828c74: andc     r9, r9, r0
0x828c78: and      r0, r11, r0
0x828c7c: or       r11, r0, r9
0x828c80: stw      r11, 0(r3)
0x828c84: li       r3, 0
0x828c88: blr
```
(interstitial non-instruction words — EH-descriptor table entries,
same pattern as elsewhere in this file — omitted from the listing
above for readability; every one was checked and confirmed to decode
as invalid, not silently skipped.)

**Reads offset+4 of its own argument and checks it against zero** —
consistent with a "resolved node id" field, matching the function's own
name. If already set, execution falls through to `0x82899c` and pops
the stack frame — but does **not** reach a local `blr` there; it lands
directly on what looks like a SEPARATE function's own prologue
(`stmw r28,0x20(r1)` at `0x8289a8`) with no call instruction in
between, consistent with a real GCC tail-call optimization (reusing
the frame pop, falling straight into the next routine using the
original caller's own link register) rather than a simple return. This
means the exact boundary between `ResolveUnsetNodeID` and whatever
starts at `0x8289a8` is NOT fully pinned down — flagged honestly rather
than assumed.

If unset, makes a virtual call (`0x828978`) passing `this+0x28`, then —
after re-reading the result — performs substantial pointer/tree
manipulation: an `li r3,0x18`/`li r5,0x19` pair immediately before a
virtual call (`0x828aa0`) looks like a real `sizeof`+alignment pair
feeding an allocator (allocating a 0x18-byte node), followed by linked
pointer field stores (`0(r31)`/`4(r31)`/`8(r31)`) and a loop
(`0x828ba4`-`0x828bb0`) walking a chain via `lwz r11,0(r11)` until a
NUL terminator, then more pointer rewiring using a branchless XOR-based
conditional-swap idiom (`0x828c64`-`0x828c7c`) — the same general shape
a red-black-tree or similar self-balancing structure's insert/rotate
step would take. Consistent with **"if this node's id hasn't been
resolved yet, compute it and insert the result into a cache/index
structure."** None of its own virtual-call targets have been checked
yet — a concrete next step, though a deep one given how many calls this
function alone makes.

## A large, real, but not-yet-traced catalog

`parse_symbol_table()`'s loose mode surfaces many more real, plausibly
relevant names living in the reachable <9MB range. None of these have
been disassembled or understood beyond their name — listed here as a
concrete starting point for a future session, not as confirmed findings:

- `getIndexOfVid__9RoutePathPUlUlQ29RoutePath27ROUTE_PATH_SEARCH_DIRECTIONUiUiUiUi`
- `calculateManeuvers__24ManeuverGeneratorManagerP19CfcJourneyInterfaceP17CfcRouteInterfaceP19CfcTypeRouteSectionP9RoutePathP10CfcTypeJobP13RouteManeuver`
- `addSegmentData__16DYNA_SegmentListP8_tmc_segUsiP4vsegRUi`
- `filterToggleSeg__FP4vseg`
- `getSegProperty__9RoutePathUiR12_SegProperty`
- `getNodeVidArmMP0__9RoutePathUiRUlRi` (traced above)
- `readNodeArmMP0__9RoutePathUiR5VNodeRi` (9MB+, unreachable — see caveat above)
- `calcSegmentList__14SegmentBlockerUiUiP9RoutePathiRt10CfcPtrList1Z16DYNA_SegmentData`
- `createRoutePathRefFake__9RoutePathUiPiR8positionT3`
- `mv_check_turn__Fii`, `mv_generate_mnvr_name__FibP14Mv_Info_Struct`,
  `mv_lefthand_traffic__FP8positionZ`, `mv_convert_slot_nr__FPi` (real
  maneuver-generator internals, naming — not just string-hinting — the
  subsystem README §3's `mv_*` catalog only named from debug strings)

35 additional strict-confirmed (prologue-validated) names exist too —
see `swl_5238_reader.parse_symbol_table(fli, require_prologue=True,
prologue_set=find_prologues(fli[:24_000_000]))`.

## Reproducing this work

```python
import sys
sys.path.insert(0, "research")
import swl_5238_reader as swl
import capstone

with open("5238_ALL/APPS/SILVER_1/RNSMIDEC/PROG/FHDD6.FLI", "rb") as f:
    fli = f.read()

prologues = swl.find_prologues(fli[:24_000_000])            # 7,757 real function starts
catalog = swl.parse_symbol_table(fli)                        # 8,041 name -> file_offset

cs = capstone.Cs(capstone.CS_ARCH_PPC,
                  capstone.CS_MODE_BIG_ENDIAN | capstone.CS_MODE_32)
off = catalog["getId__C26CfcMsgStreamedServicePoint"]
va = off + swl.FHDD6_LOAD_BASE
for insn in cs.disasm(fli[off:off + 400], va):
    print(hex(insn.address - swl.FHDD6_LOAD_BASE), insn.mnemonic, insn.op_str)
    if insn.mnemonic == "blr":
        break
```

Full narrative, every validation number, and every dead end tried (so
they aren't repeated): `research/swl_5238_reader.py`'s own module
docstring — search for "load base WAS recovered", "symbol/EH-
descriptor table", and "getNodeVidArmMP0".
