# `registerBlocking` — `CArr_DYNA_Main::registerBlocking`

Part of [Firmware Reversing](Firmware-Reversing).

- **Naive symbol-table address**: `0x639898` (VA `0xf6ec758c`) — lands
  304 bytes into the function's real body (mid a floating-point
  distance computation)
- **True prologue start**: `0x639768` (VA `0xf6ec745c`)
- **Status**: 🟡* Partially traced — fully bounded (clean `blr` at
  `0x639f88`, matching its own `0x460`-byte frame exactly; size
  `0x820` / 2,080 bytes — a genuinely large function), real call
  targets resolved throughout, but not transcribed line-by-line given
  the size. Contains one more confirmed instance of the central
  "undecodable data" anomaly (`0x639908`-`0x63990c`) mid-body.
- **Full mangled name**: `registerBlocking__14CArr_DYNA_MainUi`
  (confirmed by argument shape: `r3`=`this`, `r4`=a `Ui` checked
  against a global flag early on)

Found via a real, confirmed call site on a function named
`mr_veh_pos` in the symbol catalog — itself not yet separately traced
(its own boundary search found a real prologue only 1,812 bytes before
its naive address, too large a gap to chase down this session).

## Real, confirmed structure

A huge `0x460` (1,120)-byte stack frame, saving 3 floating-point
registers (`f29`-`f31`) alongside the usual GPRs — real, explicit
double-precision floating-point math throughout (`lfd`/`stfd`/`fsub`/
`fmadd`/`fctiwz`), including the classic PowerPC "magic constant"
int-to-double conversion trick (`lis r26, 0x4330`) — consistent with
real geographic distance/coordinate calculations. This is the first
function on this wiki with explicit FPU instructions, confirming the
real MPC5200/e300 core here has working hardware floating point.

## Real, confirmed call targets

| Target | What it suggests |
|---|---|
| `Draw__17ElectronicHorizonRC8MapPoint` | **A real, previously-uncatalogued class: `ElectronicHorizon`** — a genuine, well-known real-world ADAS term (predictive "road ahead" data feeding adaptive cruise control, predictive shifting, curve-speed warnings, etc. on real vehicles). Only this one method found in the reachable range; the rest of the class is presumably beyond the 9MB wall |
| `__34CfcMdlAspModelObjectChangedMessage` (constructor) | Same real message-construction call seen on [`mr_veh_pos`](Firmware-Reversing) |
| `cleanupMemory__9MapLoader` | Real memory cleanup on a `MapLoader` class — ties dynamic road-blocking registration to map-tile loading lifecycle |
| **`sqlite3_version`** | **Direct confirmation this codebase links real, actual SQLite** — not just a SQL-like custom layer. Calls the genuine SQLite C library's own version-string accessor. Matches (and now directly confirms) the EDB/SQL layer already documented on [Firmware Reversing](Firmware-Reversing) (`vdo.nav.api.edb.*`, `MDEDMDatabase`) |
| `createLocation__19LocationManagerImplP17CfcTypeCoordinate` | Real coordinate-based location creation on `LocationManagerImpl` |
| `__vn__11MapJobQueueUi` | Operator `new` for a real, previously-uncatalogued `MapJobQueue` class |

## Net read

`CArr_DYNA_Main::registerBlocking` is a real, substantial function that
registers a dynamic road-blocking entry: computes a real geographic
distance (floating point), queries/updates a real SQLite-backed
database, creates a location via the coordinate system, queues a map
job, and notifies via the generic `CfcMdlAsp*` messaging layer already
seen elsewhere — touching the `MapLoader`/`MapJobQueue` tile-loading
pipeline, the location manager, and genuine SQLite together in one
function. The `ElectronicHorizon` class name is a significant new
lead: a real, named, well-understood real-world ADAS concept this
project hadn't found any trace of before this session.
