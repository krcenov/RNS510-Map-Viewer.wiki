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
CodingTest.out` before these become callable. **Its real `.symtab`
lists 102 entries; 27 of them are GLOBAL `FUNC` symbols — i.e. 27 real,
shell-callable functions, not the 7 this project had individually
examined before.** Dumped directly from the ELF (`struct.unpack`
against `.symtab`/`.strtab`, no tooling beyond Python's own `struct`),
grouped by the real source file each belongs to (`CodingTest.c`/
`RegTest.c`/`ConfigFblockTest.c`, per the object's own `STT_FILE`
symbols). See [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding)
for the full disassembly evidence on the 9 already fully traced
(marked 🟢 below); the other 18 are real, confirmed-present, and
individually named here for the first time, but not yet disassembled.

**`CodingTest.c`** (the `SetCoding`/`TestCoding` family):

| Command | Size | Status | What it does |
|---|---|---|---|
| `SetCoding` | 620B | 🟢 | `SetCoding(reg, value, offset, width)` — patches the UDS "long coding" byte array via `ReadEcuData`/`WriteEcuData` (register `0x400` → real ECU id `0x3400`) |
| `TestCoding` | 472B | 🟢 | Reads back and checks the coding byte array (the function this project's own first capstone test targeted) |
| `SetCodingHex` | 900B | ⚪ | A hex-string variant of `SetCoding`, mirroring the `SetRegData`/`SetRegDataHex` pairing below |
| `SetDetail` | 280B | ⚪ | Real, paired with `TestDetail`; role not individually disassembled |
| `TestDetail` | 692B | ⚪ | Real, paired with `SetDetail` |
| `SetBrifHex` | 716B | ⚪ | Real; "Brif" not expanded/confirmed |
| `SyncSave` | 216B | ⚪ | Real |
| `TestDoSync` / `TestRegSync` | 92B / 100B | ⚪ | Real, sync-related pair |
| `TestSDCRegister` | 280B | ⚪ | Real; the only GLOBAL symbol in a small `TestSDC*` family (`TestSDCStartUp`/`RunUp`/`ShutDown`/`RunDown` are real but file-LOCAL, not shell-callable) |
| `test_notify` / `test_notify1` | 88B each | ⚪ | Real, generic test notification callbacks |
| `ResetEcu` | 324B | 🟢 | **Disassembled.** Takes 1 argument; only `0x63` (99) and `0xa0` (160) are valid — any other value just `printf`s a message and returns. For a valid value, resolves a function pointer from a real local vtable (`pFunc[]`, indexed 0 or 1), lazily registering it via `svcb_addServiceListener(&sServiceReg[idx*12])` the first time, then calls through it with a real argument tuple `(struct_ptr, 1, 0, 0, 0)`. Which real ECU action `0x63` vs. `0xa0` triggers is not named in this object — only that these are the 2 real, valid reset modes |

**`RegTest.c`** (the `SetRegData`/`pReg` family — see
[HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding) for the
full `pReg` vtable layout):

| Command | Size | Status | What it does |
|---|---|---|---|
| `SetRegData` | 872B | 🟢 | `SetRegData(reg, value, ?, width, extra)` — same shape as `SetCoding` via the `pReg` vtable |
| `SetRegDataHex` | 1152B | 🟢 | Same, value as a hex string |
| `SetRegDataStr` | 668B | 🟢 | Variable-length write: `strlen()`s and `memcpy`s the string directly, bounds-checked against `0xfe` |
| `ReadRegData` | 448B | 🟢 | Pure read half, no write-back |
| `DeleteRegData` | 252B | 🟢 | Requires `pReg`'s `accKey` already non-zero |
| `SaveRegData` | 280B | 🟢 | 9-arg real signature; no `.WSH` script examined calls it |
| `RegTestDoSync` / `TestRegistrySync` | 108B / 248B | ⚪ | Real, sync-related pair, parallel to `CodingTest.c`'s own `TestDoSync`/`TestRegSync` |

**`ConfigFblockTest.c`** (a real, separate MOST-bus config/
authentication family — ties directly to `GATEWAY.FLI`'s own
`CodingShadow_*`/`CONFIG_FKTID_*` protocol on
[Theft Protection and the CAN Gateway](Theft-Protection-and-the-CAN-Gateway)):

| Command | Size | Status | What it does |
|---|---|---|---|
| `configLogin` | 244B | 🟢 | **Disassembled — the real implementation behind `CONFIG_FKTID_AUTHENTICATE`.** Takes 1 argument (a string pointer), computes its length, and builds a real fixed-format record on the stack: the string pointer/length, a real global (`m_wHostDeviceId`), 4 literal constant bytes (`0xf0`, `0x50`, `0x01`, and a `0x0a02` field), and the real ADDRESS of `configTestShadowSink` (a callback pointer) — then transmits it with `cc_tla_most_send()`. This is a genuine, confirmed MOST-bus "login"/authenticate message, not a local-only function |
| `configRegister` | 312B | ⚪ | Real, name suggests a registration step alongside `configLogin` |
| `configTestShadowSink` | 1264B | ⚪ | Real; its own address is embedded in `configLogin`'s outgoing message as a callback — almost certainly the real local receiver for the gateway's own `CodingShadow_Received_*` replies |
| `configTestReadReg` | 356B | ⚪ | Real |
| `configSetRegHex` | 1072B | ⚪ | Real |
| `ConfigTestShadowInit` | 140B | ⚪ | Real, plausibly one-time setup for `configTestShadowSink` |

**A real, previously-undocumented external function family this
object depends on** (not defined here — `shndx=0`/`UNDEF`, meaning
they must already exist in the live VxWorks image for `CTEST.OUT` to
link against): `CodingApi_GetCodingData`, `CodingApi_GetCodingDetail`,
`CodingApi_SetCodingData`, `CodingApi_SetCodingDetail`,
`CodingApi_RegisterNotification`, `CodingApi_RegisterNotificationDetail`
— real names, not yet tied to any specific caller in this object (none
of the 9 disassembled functions above call them directly; plausibly
used by one of the 18 ⚪ functions). Also real and already expected:
`ReadEcuData`/`WriteEcuData`, `cc_tla_most_addSink`/`cc_tla_most_send`/
`cc_tla_most_getLocalDeviceId`, the `bootMgrNotify*`/
`bootMgrAddShutdownConsumer` lifecycle family, `svcb_addServiceListener`,
plus real logging infra (`LOG_PRINT`, `ErrorLog_SetError`,
`_DebugList`) not previously named individually.

**Status legend**: 🟢 fully disassembled, real confirmed behavior; ⚪
real and confirmed present (name, real size, real source file) but not
yet disassembled.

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
