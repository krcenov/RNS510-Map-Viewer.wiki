# `RoutePath_readNodeMP0` — `RoutePath::readNodeMP0` (2nd overload)

Part of [Firmware Reversing](Firmware-Reversing).

- **Symbol-table address**: `0xbdac88` (12.44MB)
- **Status**: 🔴 Found, unreachable
- **Full mangled name**: `RoutePath_readNodeMP0__FP9RoutePathUiP5VNoded`

A second, distinct symbol-table record for a `readNodeMP0`-family
function on `RoutePath` (different mangling from
[`readNodeMP0`](Firmware-Fn-readNodeMP0) — this one takes an extra
`double` argument per its own mangled signature, `...P5VNoded`).

## Why it's unreachable

Same confirmed 9MB boundary as every other 🔴 function on this wiki —
see [Firmware Reversing](Firmware-Reversing). Not individually
re-verified with its own ±200,000-byte search (only
[`readNodeMP0`](Firmware-Fn-readNodeMP0) and
[`getNodeVidArmMP0`](Firmware-Fn-getNodeVidArmMP0)'s callees got that
specific check), but its magnitude alone (12.44MB) places it well past
the boundary.
