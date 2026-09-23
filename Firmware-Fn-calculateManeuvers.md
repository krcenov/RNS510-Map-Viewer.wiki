# `calculateManeuvers` — `ManeuverGeneratorManager::calculateManeuvers`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x5b9bc0` (VA `0xf6e478b4`)
- **True prologue start**: `0x5b9970` (VA `0xf6e47664`)
- **Status**: 🟡 Found, reachable (6.00MB), not yet traced
- **Full mangled name**: `calculateManeuvers__24ManeuverGeneratorManagerP19CfcJourneyInterfaceP17CfcRouteInterfaceP19CfcTypeRouteSectionP9RoutePathP10CfcTypeJobP13RouteManeuver`

The real entry point for the maneuver-generator subsystem (the `mv_*`
functions elsewhere on this wiki are its internals).

## Preview (first 5 instructions at the true start)

```
0x5b9970: stwu     r1, -0x310(r1)
0x5b9974: mflr     r0
0x5b9978: stw      r31, 0x30c(r1)
0x5b997c: stw      r0, 0x314(r1)
0x5b9980: mr       r31, r1
```

Not traced further yet — a concrete next step.
