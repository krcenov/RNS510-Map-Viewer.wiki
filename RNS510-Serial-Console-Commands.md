# RNS510 Serial Console: Command Reference

A consolidated reference of every real command confirmed to be
understood by the RNS510 head unit's own `APPS` processor, over its
real, physical serial debug console — the same real VxWorks `tShell`
documented on
[Theft Protection and the CAN Gateway](Theft-Protection-and-the-CAN-Gateway)
(wiring diagram, 115200 baud, `TpPvVerifyPin` confirmed live). This
page is a scannable reference; the full disassembly evidence and
narrative for each command lives on the pages linked from each
section below — this page doesn't repeat that evidence, only indexes
it.

**Why these are real shell commands, not just script syntax**: every
`WA/*.WSH` file flashed onto the unit is run via `DLSCRIPT.TXT`'s own
`RUN_SHELL_SCRIPT` command (see
[SWL Disc: Boot Chain and Build System](SWL-Disc-Boot-Chain-and-Build-System))
— i.e. these `.WSH` files are fed line-by-line into the exact same
real VxWorks target shell reachable interactively over the serial
console. Everything below is confirmed either by direct disassembly
(the `SetCoding`/`pReg` family, `CTEST.OUT`) or by real, literal usage
in an actual `.WSH` script flashed on a real disc (the shell built-ins)
or by a real community tool's own confirmed live usage
(`TpPvVerifyPin`, `version`).

## Vehicle coding / register-data functions

Implemented in `WA/CTEST.OUT`, a real, complete, standalone PowerPC
ELF object loaded into the shell via `ld < /tffs0/lib/diag/
CodingTest.out` before these become callable. Fully disassembled —
see [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding) for the
complete evidence (real `.text` offsets, the `pReg` service-vtable
layout, the `ReadEcuData`/`WriteEcuData` identifier-namespace
mechanism).

| Command | Real signature | What it does |
|---|---|---|
| `SetCoding` | `SetCoding(reg, value, offset, width)` | Patches `width` bytes at byte-offset `offset` of the real UDS "long coding" byte array (logical register `0x400` → real ECU identifier `0x3400`) via `ReadEcuData`/`WriteEcuData` |
| `SetRegData` | `SetRegData(reg, value, ?, width, extra)` | Same read→patch→write-back shape as `SetCoding`, but through the `pReg` service vtable instead of `ReadEcuData`/`WriteEcuData` directly |
| `SetRegDataHex` | `SetRegDataHex(reg, "hexstring", ?, width, extra)` | Same as `SetRegData`, value given as a hex string |
| `SetRegDataStr` | `SetRegDataStr(reg, "string", ?, ?, extra)` | A 2nd, variable-length write style: `strlen()`s the input and `memcpy`s the STRING content directly into the buffer, bounds-checked against `0xfe` — not a fixed-width integer patch |
| `ReadRegData` | `ReadRegData(reg, ...)` | Pure read half of the `pReg` channel, no patch/write-back |
| `DeleteRegData` | `DeleteRegData(reg, ...)` | Requires `pReg`'s own `accKey` to already be non-zero (acquired by a prior `Read`/`Set*` call) — errors out otherwise |
| `SaveRegData` | `SaveRegData(param1, 2, 0,0,0,0,0, accKey, param2)` | The most complex real signature in the family (9 args); same `accKey` precondition as `DeleteRegData`; no `.WSH` script examined by this project actually calls it |

**Real, confirmed register/coding-array values** (not an exhaustive
list — see [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding)
and [SWL Disc: Boot Chain and Build System](SWL-Disc-Boot-Chain-and-Build-System)
for the full evidence and every real example line found):

| Target | Meaning | Real values seen |
|---|---|---|
| `SetCoding(0x400, value, 1, 1)` | Manufacturer | `0x02`=VW, `0x05`=Skoda |
| `SetCoding(0x400, value, 2, 1)` | HDD active | 0/1 |
| `SetCoding(0x400, value, 5, 1)` | Tuner "RUDI" active | real internal tuner codename |
| `SetCoding(0x400, value, 6, 1)` | DAB active | 0/1 |
| `SetCoding(0x400, value, 7, 1)` | SDARS (Sirius) active | `0`=not active (EU), `1`=plain active, `2`=real enum value seen on NAR discs (plausibly `XM=1`/`Sirius=2`) |
| `SetCoding(0x400, value, 8, 1)` | MPEG active | 0/1 |
| `SetRegData(0xa91, 0, 0, 2, 0x8a)` | "Delete Presets" | — |
| `SetRegDataHex(0x21, "01"/"00", 0x0, 0x1, 0x1)` | Testmode active/inactive | real toggle — see the "unlock pattern" section below |
| `SetRegDataHex(0x0B3A, "012C", 0x0, 0x2, 0x89)` | Speed limit DVD/TV override | `0x012C` = 300 km/h, overrides the real factory "no video while driving" lockout |
| `SetRegDataHex(0x0a0a, "01", 0x0, 0x1, 0x1)` | "Big VW Splashscreen in NAND: Not Active" | Skoda-specific real per-brand splash-screen selector |

## Theft protection / PIN verification

Full evidence, the wiring diagram, and the real `ClusterID`
vehicle-pairing security design:
[Theft Protection and the CAN Gateway](Theft-Protection-and-the-CAN-Gateway).

| Command | Real signature | What it does |
|---|---|---|
| `TpPvVerifyPin` | `TpPvVerifyPin(<pin>)` | Verifies a 4-digit PIN (real confirmed keyspace: 0-1999) against a stored hash (`HWInfoGetPinHash()`/`NFGetNandFlashId()`); replies with a line containing the literal substring `"Hash valid"` or `"Hash invalid"` |

Real, named, related functions confirmed to exist (via string
evidence in `FHDD6.FLI` itself) but not confirmed as separately
callable shell commands: `HWInfoGetPinHash()`, `NFGetNandFlashId()`,
`CopyClusterIDFromNANDToNOR()`, `TpPvJapNavPresent()`,
`TpPvGetUniqueIdentifier()`.

## Real VxWorks shell built-ins

Standard WindShell syntax, confirmed by literal, real usage inside
flashed `.WSH` scripts (not this project's own invention) — cross-
checked against the BSP's own real shell help text (`"sp adr,args...
Spawn a task"`), see
[HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding).

| Command | Real example (from an actual flashed script) | What it does |
|---|---|---|
| `ld <` | `ld < /tffs0/lib/diag/CodingTest.out` | Load an object/library file, making its exported functions callable |
| `sp` | `sp xdelete, "/tffs0/FLASH"` / `sp xcopy("/sda/mapsdvd","/hdb2/dvd")` | Spawn a task calling the named function with the given arguments |
| `rmdir` | `rmdir("/tffs0/FLASH")` | Remove a directory |
| `mkdir` | `mkdir("dvd")` | Create a directory |
| `cd` | `cd("/hdb2/dvd")` | Change the shell's current directory |
| `copy` | `copy("/sda/maps/hddfiles.log", "/hdb2/hddfiles.log")` | Copy a file |
| `IL_Flush` | `IL_Flush` | Flush the InfoLog (ties to the BSP's own real `InfoLog 1/2` flash regions) |
| `dlpSetCyclicFlag` | `dlpSetCyclicFlag 1` / `dlpSetCyclicFlag 0` | Set/clear a real dirty-flash/power-loss-recovery flag, bracketing a risky flash step (`CYCFLAG1.TXT`/`CYCFLAG0.TXT`) |

**Real, confirmed VxWorks mount points**, used as arguments to the
above: `/tffs0/` (the unit's own local flash filesystem — True FFS,
`sysTffs.c`), `/hdb2/` (the internal hard disk, root of the whole
on-unit map-data tree, not just `speech/`), `/sda/` (the SD card, when
one is inserted — confirmed via the `maps-tool` SD-card install
script, [SWL Disc: Boot Chain and Build System](SWL-Disc-Boot-Chain-and-Build-System)).

## Meta / diagnostic commands

Confirmed via a real community tool's own live usage over the serial
console (`rns_code_finders`,
[Theft Protection and the CAN Gateway](Theft-Protection-and-the-CAN-Gateway)).

| Command | What it does |
|---|---|
| `version` | Returns a real VxWorks target-shell identity banner — confirmed substrings `"Made on "`, `"Kernel:"`, `"VxWorks"`, `"tShell"` (exact full banner text not captured) |
| `help` | Real WindShell command-listing request (the tool sends this, but its own response content was not captured/logged) |

**One real, unresolved command**: a community tool (`rns_code_finders`
v20's own "Stop" button) sends the literal 3-character string `"x68"`
to the console. Its real purpose was never decoded — recorded here
rather than guessed at, so a future session with real hardware access
can test it directly.

## What this page does NOT cover

- `DLSCRIPT.TXT`'s own command set (`BOOTMODE_SWL`, `RUN_SHELL_SCRIPT`,
  `FILE_UPDATE`, `LOAD_ECU_BLOCK`, etc.) — these are understood by the
  `SWL.FLI` bootstrap loader while flashing, not typed at an
  interactive shell. See
  [SWL Disc: Boot Chain and Build System](SWL-Disc-Boot-Chain-and-Build-System).
- `BLSCRIPT.CFG`'s own command set (`LOAD_FLASH_IMAGE`,
  `SET_BOOT_MODE`, `REBOOT`) — understood by the hardware bootloader,
  one stage before `SWL.FLI` even runs. Same page as above.
- The CAN-gateway (`GATEWAY.FLI`/ST10F276E) chip's own real diagnostic
  override interface (`"THP: Diag: Override CounterPINRetry"` etc.) —
  a register-override mechanism reached through an as-yet-unlocated
  indirect dispatcher on a completely different chip, not a text
  command typed over this serial link. See
  [Theft Protection and the CAN Gateway](Theft-Protection-and-the-CAN-Gateway).
- The real BAP/MOST-bus function-ID catalogs (`GET_ALL`,
  `DESTINATION_LIST`, `TUNE_UP`, etc.) — a binary CAN-bus protocol, not
  a text shell command set. See
  [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding).
