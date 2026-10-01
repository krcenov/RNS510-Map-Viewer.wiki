# `0x78834c` — unnamed

Part of [Firmware Reversing](Firmware-Reversing).

- **File offset**: `0x78834c` (VA `0xf7016040`)
- **Status**: 🟡* Partially traced — clean prologue-to-`blr` (1,636
  bytes, `0x78834c`-`0x7889b0`; the next real prologue starts
  immediately at `0x7889b4`, no gap), but a large, heavily-branching
  body with the usual interstitial `<data>` word-pairs — a full
  line-by-line reconstruction wasn't pursued.
- **Real name source**: not found in the symbol table under any name
  searched so far — found immediately after
  [`DumpNavGraph`](Firmware-Fn-DumpNavGraph) while mining the new
  `AdasTools`/`CArr_AdasMain` class family, see
  [Firmware Reversing](Firmware-Reversing).

## Real, confirmed call targets

| Target | What it suggests |
|---|---|
| `PSD_getAdasSpeedLimit__FUl20ADAS_SPEED_DIRECTION` | A real, global "PSD" function — plausibly Posted-Speed-Display — reading an ADAS speed limit for a given direction. Ties this function directly to speed-limit-sign data, presumably from a camera-based ADAS module talking to the head unit over MOST |
| `__vd__18TIMEx_FlowExplorerPvUi` (called twice) | Same real `TIMEx_FlowExplorer` destructor seen on [`DumpNavGraph`](Firmware-Fn-DumpNavGraph) — another confirmed real link to the TMC pipeline |
| `handlePosCoord__19CArr_NavigationMainPcRlT2Ri` | Same real position-coordinate handler seen on `DumpNavGraph` |
| `readDouble__20CfcIoBinaryUcs2CodecR13CfcUtilBuffer` | Same real double-decoder seen on `DumpNavGraph` |
| `__vd__19CfcNetMemoryChannelPv` / `_vt$25CfcNetServerMemoryChannel` | A real **server**-side variant of the `CfcNetMemoryChannel` class already confirmed on [`mv_convert_slot_nr`](Firmware-Fn-mv-convert-slot-nr) — this function is a network message handler, not a pure calculation |
| `__as__23CfcTypeObjectDescriptorRC23CfcTypeObjectDescriptor` | Real assignment operator on a `CfcTypeObjectDescriptor` — object-descriptor bookkeeping as part of message handling |
| `setJunctionId__16CfcTypeNavDBInfoi` | Same shared primitive seen repeatedly on [`mv_convert_slot_nr`](Firmware-Fn-mv-convert-slot-nr)/[`mv_lefthand_traffic`](Firmware-Fn-mv-lefthand-traffic) — consistently paired at its call sites with a `(small int, larger int)` literal pair (`0x76,0x33b` here), the same shape seen at every other call site of this function across this wiki. Plausibly a `(file-id, line)`-tagged diagnostic/log call scheduled adjacent to it by the compiler, not necessarily an argument to `setJunctionId` itself — not confirmed either way, noted so a future session doesn't have to rediscover the pattern |

## Net read

A real MOST-bus message handler for ADAS speed-limit-sign data,
rate-limited the same way as `DumpNavGraph` (same `+0x4c54` global
counter family, same `0xa`-ish small-threshold shape), that reads a
posted speed limit, touches the TMC (`TIMEx_FlowExplorer`) and
navigation-position (`CArr_NavigationMain`) pipelines, and communicates
over a server-side memory channel (`CfcNetServerMemoryChannel`) —
consistent with this being the real handler that receives a detected
speed-limit sign from an external ADAS camera module and folds it into
the head unit's own navigation/TMC state.
