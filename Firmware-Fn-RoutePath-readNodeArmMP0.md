# `RoutePath_readNodeArmMP0` — `RoutePath::readNodeArmMP0`

Part of [Firmware Reversing](Firmware-Reversing).

- **Symbol-table address**: `0xa40744` (10.75MB)
- **Status**: 🔴 Found, unreachable
- **Full mangled name**: `RoutePath_readNodeArmMP0__FP9RoutePathUiP5VNodePi`

The "arm" counterpart to [`RoutePath_readNodeMP0`](Firmware-Fn-RoutePath-readNodeMP0)
— compare to [`getNodeVidArmMP0`](Firmware-Fn-getNodeVidArmMP0), which
IS reachable and fully traced, and whose name strongly suggests it's
part of the same real subsystem as this one.

## Why it's unreachable

Same confirmed 9MB boundary as every other 🔴 function on this wiki —
see [Firmware Reversing](Firmware-Reversing). Its magnitude (10.75MB)
places it past the boundary.
