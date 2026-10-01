# `calculateManeuvers` — `ManeuverGeneratorManager::calculateManeuvers`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x5b9bc0` (VA `0xf6e478b4`)
- **True prologue start**: `0x5b9970` (VA `0xf6e47664`)
- **Status**: 🟡* Partially traced — real call-target evidence
  confirmed for the first ~800 bytes of a clearly much larger
  function (`0x310`-byte stack frame alone; internal backward branch
  targets like `0x5ba600`/`0x5ba5d0` confirm the real body runs well
  past 2KB) — a full line-by-line trace wasn't pursued, see
  [Firmware Reversing](Firmware-Reversing).
- **Full mangled name**: `calculateManeuvers__24ManeuverGeneratorManagerP19CfcJourneyInterfaceP17CfcRouteInterfaceP19CfcTypeRouteSectionP9RoutePathP10CfcTypeJobP13RouteManeuver`

The real entry point for the maneuver-generator subsystem (the `mv_*`
functions elsewhere on this wiki are its internals).

## Real, confirmed structure

A `0x310` (784)-byte stack frame — a genuinely large function, matching
its role as the top-level entry point for the whole subsystem. The
traced portion is a real loop over fixed-size, `0x34` (52)-byte route-
section entries (`mulli r11, r11, 0x34`), bounds-checked per iteration
against a count read from the route-section array header, consistent
with "for each section of the route, build its maneuver(s)".

## Real, confirmed call targets

| Target | What it suggests |
|---|---|
| `getTypeDescriptor__C28CfcTypeDestinationDescriptor` | Real accessor on a `CfcTypeDestinationDescriptor` — queries the real type/kind of the route's destination early in the loop |
| `clone__C20CfcMsgGenericMessage` | Clones a real, generic internal message object (`CfcMsgGenericMessage`) — this function builds its output as messages, not just a maneuver data structure directly |
| `__nw__27CfcSvcMessageHandlerFactoryUi` | Operator `new` for a real `CfcSvcMessageHandlerFactory` — confirms a real internal service/message-handler-factory pattern backs maneuver generation, i.e. maneuvers are produced and likely dispatched through the same generic messaging layer (`CfcMsgGenericMessage`/`JR_Client` family) documented elsewhere on this wiki, not computed and returned as a plain struct |

## Net read

Confirms this is the real top-level function that walks the route's
section list and, per section, resolves a destination-type descriptor,
clones a generic message, and builds it via a message-handler factory
— i.e. maneuver generation in this codebase is implemented as message
production/dispatch through the same generic `Cfc*`/`JR_*` messaging
infrastructure used elsewhere (gateway/MOST messaging, journey/route
clients), not a standalone geometry-only algorithm. The individual
`mv_*` helper functions elsewhere on this wiki are very likely called
from deeper inside this same loop, not yet confirmed by direct call-
site evidence.
