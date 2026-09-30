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
(`maps-tool 2.0.2`, GPL/Apache-2.0 Java GUI, not written by this
project) handles that. Decompiled and tested headlessly, directly
against `CD_8555.ISO`: **works unpatched**, despite this disc (V17,
2019) being newer than anything in the tool's own documentation (which
only lists up to V12/2014) — that's a stale help file, not an actual
code restriction. The only real validation gate is a region-code check
(`EEU`/`EU`/`AUNZ`/`NA`), which this disc passes. It builds a
`MAPS`/`MAPSDVD` folder structure via a straight recursive byte-copy
from the ISO (a few hardcoded filename-typo fixes for old disc
versions, none triggering here), plus a **static, version-independent**
`sd_to_hdd_fw.iso` bootstrap disc bundled inside the tool itself — it
doesn't need to be rebuilt per map version.

**Real-world procedure** (from the tool's own `help.html`): prepare an
8GB+ FAT32 SD card with `MAPS`/`MAPSDVD`/`test.mp3`, burn
`sd_to_hdd_fw.iso` to a blank DVD+R (slow speed, Track-at-Once), then
on the unit: insert the SD card (confirm `test.mp3` plays), enter
Software Upgrade Mode (**SETUP + EJECT + MIC/INFO** buttons together),
insert the firmware DVD, confirm the prompt, wait ~30 min while it
copies SD → internal HDD.

This project's own tools stop at producing an edited ISO — run
`maps-tool` separately to prepare the actual SD card. See the
[Road Editor Tool](Road-Editor-Tool) page for what's solid vs.
experimental about the edits themselves.
