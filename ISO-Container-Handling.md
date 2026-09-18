# ISO Container Handling

`CD_8555.ISO` is a **UDF + ISO9660 "bridge" disc** (2048-byte sectors,
standard for DVD data discs of this era).

## The broken UDF layer

The UDF layer is **broken in the original retail image** — not something
introduced by editing. The root directory's File Identifier Descriptors
fail ECMA-167 validation, though the surrounding UDF structures (anchor
volume descriptors, partition/logical volume descriptors, file set
descriptor) all parse correctly. Real hardware and Windows Explorer both
read this disc via its **ISO9660 tree**, not UDF — UDF is vestigial on
this disc family.

## Reading and writing

`rns510_iso.py` (project root):

- `open_tolerant(path)` — opens the ISO with `pycdlib`, tolerating the
  broken UDF tree via a monkeypatch that treats the first unparsable File
  Identifier Descriptor as end-of-directory padding instead of raising.
- `strip_udf(iso)` — removes UDF state before writing, producing a clean,
  standard ISO9660-only image.

Round-trip verified byte-for-byte (SHA256 match) on the 590MB
[`eeu.rd`](eeu-rd-Road-Routing-Graph) file when unmodified. Full 6.48GB
open+write takes ~11 seconds.

**No checksum, hash, or signing mechanism exists anywhere on the disc**
— the official disc-mastering script (`config/create_cd`) is just
`mkdir`/`cp` commands. The only real risk from editing is internal
data-consistency (record counts, cross-reference indices), not any
copy-protection gate.

## pycdlib gotcha

Use `update_file_contents_fp(fp, length, iso_path=...)` (pycdlib 1.20+)
to replace a file's content with a **different size** — no need for a
remove+re-add dance.

## Deploying an edited ISO

The RNS510 doesn't read a map ISO directly from an SD card — a separate,
existing, already-verified community tool
(`maps-tool 2.0.2`, GPL/Apache-2.0) handles that: it builds a
`MAPS`/`MAPSDVD` folder structure via a straight recursive byte-copy from
the ISO, plus a static bootstrap disc image bundled inside the tool
itself. This project's own tools stop at producing an edited ISO — run
`maps-tool` separately to prepare the actual SD card. See the main
README §5 for the full real-world procedure.
