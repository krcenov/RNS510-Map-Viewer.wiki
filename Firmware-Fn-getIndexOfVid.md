# `getIndexOfVid` — `RoutePath::getIndexOfVid`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x88a840` (VA `0xf7118534`)
- **True prologue start**: `0x88a660` (VA `0xf7118354`) — found by
  scanning backward for the nearest real `stwu`/`mflr` prologue
- **Status**: 🟡 Found, reachable (8.96MB, under the confirmed 9MB
  boundary), not yet traced
- **Full mangled name**: `getIndexOfVid__9RoutePathPUlUlQ29RoutePath27ROUTE_PATH_SEARCH_DIRECTIONUiUiUiUi`

Directly relevant: "Vid" is this project's own `vnodeID` terminology.

## Preview (first 5 instructions at the true start)

```
0x88a660: stwu     r1, -0xe0(r1)
0x88a664: mflr     r0
0x88a668: stmw     r29, 0xd4(r1)
0x88a66c: stw      r0, 0xe4(r1)
0x88a670: cmpwi    r4, 0
```

Not traced further yet — a concrete next step.
