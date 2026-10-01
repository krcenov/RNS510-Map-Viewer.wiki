# `mv_convert_slot_nr`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x791580` (VA `0xf701f274`)
- **True prologue start**: `0x7914d0` (VA `0xf701f1c4`)
- **Real, confirmed end**: a clean, visible `blr` at `0x7919f4` — this
  function does NOT show the "no locally-visible `blr`" anomaly seen
  elsewhere on this wiki. Real total size: **`0x528` (1,320) bytes**,
  file range `0x7914d0`-`0x7919f8` (the next function's own prologue
  starts immediately at `0x7919f8`, with no gap).
- **Status**: 🟡* Partially traced — real disassembly and call-target
  evidence exist for the whole function, but it is NOT a simple leaf
  helper (despite its name) and a full line-by-line transcription of
  all ~330 instructions wouldn't be proportionate; the real call
  targets below are the valuable part.
- **Full mangled name**: `mv_convert_slot_nr__FPi` (global function,
  `int*` argument)

## The name undersells it — this is not just slot-number conversion

Despite living in the maneuver-generator (`mv_*`) internals and taking
a single `int*`, this function is a substantial, branchy routine (one
backward loop, ~15 real calls, several bounds/validity checks) that
touches at least 4 real, previously-uncatalogued subsystems. Only the
very first and one later call actually do what the name suggests —
most of the body is handling something else entirely.

## Real, confirmed call targets (via `lis`/`addi` pairs resolving to
named symbol-table entries — see [Firmware Reversing](Firmware-Reversing),
"The load base")

| Target | What it suggests |
|---|---|
| `setJunctionId__16CfcTypeNavDBInfoi` (called twice — once near the top, once inside a conditional branch) | The one part that matches the function's own name: converts a raw slot number into a junction ID and stores it via `CfcTypeNavDBInfo::setJunctionId(int)` |
| `IsValid__10EHTreeNodel` | Validates an `EHTreeNode` (the same "expanded highway" tree class already known from [`getNodeVidArmMP0`](Firmware-Fn-getNodeVidArmMP0)/[`getIndexOfVid`](Firmware-Fn-getIndexOfVid)) before using it |
| `parseMessage__13CArr_AdasMainRC9msgheader` (called 3 times) | **A previously-unknown real class, `CArr_AdasMain`** — "Adas" strongly implies Advanced Driver Assistance System. Called repeatedly with a message header, i.e. this function is (partly) an ADAS message-parsing/dispatch loop, not pure maneuver math |
| `writeProtocolHeader__19CfcNetMemoryChannel` | Writes a real network/IPC protocol header onto a "net memory channel" — a real inter-subsystem transport this project hadn't catalogued before, plausibly how the native nav engine talks to the ADAS subsystem above |
| `close__21CfcIoFileOutputStream` | Closes a real file output stream — some real result/log is written to a file as part of this routine |
| `__vd__20CfcNetAbstractSocketPv` | Destructor of a real `CfcNetAbstractSocket` class — confirms the "net memory channel" above rides over a real abstract-socket class, not raw IPC |
| `__vd__29CfcTypeNavMediaUpdateProgressPvUi` | Destructor of a real `CfcTypeNavMediaUpdateProgress` class — a real, separate "map/media update progress" tracking object, unrelated to maneuvers, touched somewhere in this same routine |
| `getOffroadDistanceFromRouteToDestination__25CfcTypeRoadClassStatistic` | A real, directly nav-relevant function: computes the off-road distance from the current route to the destination, scoped to a `RoadClassStatistic` object |
| `setParameter__Q24edal17CSqlExecStatementlRC9CfcEntity` | Possible SQL-statement parameter binding (the `edal`/EDB SQL layer already known from [Firmware Reversing](Firmware-Reversing)) — **flagged with lower confidence**: this symbol resolves at file offset `0xa41608` (~10.25MB), just past the confirmed-reliable <9MB window for this load base, so treat as plausible, not certain |

Several short, paired "undecodable" 4-byte words appear right after
`mtlr` in a few of these call sequences (e.g. right before the 2nd and
3rd `parseMessage` calls) — the same `<data>`-not-a-real-instruction
shape already documented on [`filterToggleSeg`](Firmware-Fn-filterToggleSeg),
not re-investigated here.

## Net read

`mv_convert_slot_nr` is a real maneuver-generator entry point that, in
addition to its namesake slot-to-junction-ID conversion, also handles
(or at least touches) ADAS message dispatch, a network-socket-backed
IPC channel, file-output logging, and road-class/off-road-distance
statistics — likely a shared "do bookkeeping for this maneuver slot"
routine rather than pure arithmetic. The real `CArr_AdasMain` /
`CfcNetMemoryChannel` / `CfcNetAbstractSocket` names are new,
previously-uncatalogued subsystems worth searching for elsewhere in
future sessions.

## Callees

Listed above; not individually traced beyond their names.
