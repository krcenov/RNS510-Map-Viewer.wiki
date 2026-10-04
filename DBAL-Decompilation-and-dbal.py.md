# `DBAL.OUT` Full Decompilation and `research/dbal.py`

A still later session installed a real decompiler (Ghidra, NSA's free/
open-source tool — OpenJDK 21 + Ghidra 12.1.4, both installed locally)
and ran it headless against `dbal/V010_015/DBAL.OUT`, producing a
complete, single-file decompilation: **1,915 functions, 0 failures**,
~2.6MB of C-like pseudocode. This is a different, smaller-scale effort
than the existing Hex-Rays/capstone work on the main firmware image
(`FHDD6.FLI`, see [Firmware Reversing](Firmware-Reversing)) — `DBAL.OUT`
is a much smaller, unlinked object file with no disassembly wall, so a
full automated decompile was straightforward once a decompiler existed
to run.

Not committed to the repo (the Ghidra install + decompiled output are
570MB+; `tools/` is gitignored). Reproducible: `tools/ghidra_scripts/
DecompileAll.java` (a GhidraScript using `DecompInterface`) run via
`analyzeHeadless` with `-processor PowerPC:BE:32:default` against any
`dbal/V0NN_0MM/DBAL.OUT`.

## Spot-checked against this project's own earlier manual disassembly — exact match

Before trusting the decompiler's output, `db_get_minor_road_list_offset`'s
decompiled C was compared against this project's own earlier, independent,
by-hand `capstone` disassembly of the same function (see
[`eeu.iof`](eeu-iof-Parallel-Road-Array)'s own page) — identical logic,
confirming the decompiler is trustworthy for this binary.

## The generic field-reader is now DEFINITIVELY confirmed external to `DBAL.OUT`

Both [`eeu.iof`](eeu-iof-Parallel-Road-Array)'s `unpack_intersection_
offset_rec` and [`eeu.rd`](eeu-rd-Road-Routing-Graph)'s own `read_
current_record_from_database` decompile cleanly to real C — EXCEPT every
single field extraction in both goes through calls like
`(**(code **)(*(int *)(countryID_o + 0xc) + 0x164))(...)`, an indirect
call through an object whose own code Ghidra reports as "Unable to
disassemble EXTERNAL block location" — i.e., genuinely not present
anywhere in `DBAL.OUT`. This upgrades this project's earlier "not yet
traced" framing (on both those files' own wiki pages) to a proven,
permanent limit: the exact bit-level unpacking of `eeu.rd`/`eeu.iof`'s
own raw bytes cannot be recovered from `DBAL.OUT` by any amount of
further static analysis — this project's own independent crack (via
`eeu.mod`'s binary field descriptors + real-data validation) remains the
only source of ground truth for those byte offsets.

## `research/dbal.py` — a faithful Python port of what IS resolvable

Given the above, `dbal.py` doesn't (and can't) port "the extraction" —
instead it ports the real logic DBAL.OUT applies on TOP of already-
extracted fields, confirmed fully self-contained (no external calls):

- **`FeaCoordReceiverInternal`** — [`eeuz.fea`](eeuz-fea-Place-Name-Gazetteer)'s
  real point-chain decoder (`get_coordinates()`) and its real Douglas-
  Peucker-style line-simplification pass (`thinout()`/
  `_thinout_recursive()`), ported instruction-by-instruction. The core
  delta-accumulation loop was validated against a synthetic chain
  (`(5,3),(2,-1),(4,0)` → correctly cumulative-sums to `(5,3),(7,2),
  (11,2)`, with the real `(0,0)`-after-first-point terminator rule also
  confirmed). The thinning path's real per-level distance-table
  constants were NOT successfully extracted from the binary (a quick
  attempt landed on an address that reads as all-zero, almost certainly
  a wrong file-offset mapping, not a real value) — documented as
  unresolved in the code rather than silently guessed.
- **`apply_rd_record_transform()`** — the real `rdtype & 0x7fff` masking
  and `maxLong = minLong + deltaLong` / `maxLat = minLat + deltaLat`
  conversion `read_current_record_from_database` performs.
- **`gate_minor_road_list_offset()`/`gate_minor_road_count()`** —
  `eeu.iof`'s real validity-gating decision logic (`type` must be exactly
  `0` for `offset` to be valid; `type==1` means the on-disk `count` is
  provisional), already documented on `eeu.iof`'s own page from the
  earlier `capstone`-only session, now re-confirmed against the
  decompiled C.
- **`decode_roadinfo_byte()`** — NOT a DBAL.OUT port (that extraction is
  external, see above) — this project's own already-validated bit
  layout, centralized here as the one place every caller reads it from.

## Wired into the live tool

`rns510_core.RoadRecord` now exposes `max_lon`/`max_lat`, computed via
`dbal.apply_rd_record_transform()` (previously only `delta_lon`/
`delta_lat` were exposed). `road_naming.RdCache`'s `highway`/
`highway_names()` now goes through `dbal.decode_roadinfo_byte()` instead
of inline bit math. Verified end-to-end against the real ISO: identical
results to the pre-refactor values (578,946/8,809,081 highway records,
42,505 distinct names) — confirming the refactor changed provenance, not
behavior.

## Reader code

`research/dbal.py` — see its own module docstring for the full honesty
accounting of what's a faithful port vs. this project's own independent
crack. `tools/ghidra_scripts/DecompileAll.java` (not committed) for
reproducing the decompilation itself.
