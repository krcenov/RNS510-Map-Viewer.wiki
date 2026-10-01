# The `rns510_dtv-master` Serial Protocol

A real, complete, custom ASCII-framed protocol used by a 3rd-party DVB-T
set-top-box retrofit (`BASE/Other/rns510_dtv-master`, a real, buildable
Qt/C++ embedded-Linux application) to talk to the RNS510 head unit over
a plain RS232 link. Despite the app's own class names
(`QCanInterface`/`QMostInterface`), **this is NOT the BAP/MOST-bus
protocol** documented on
[HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding) — a
completely separate, much simpler, real wire format, confirmed by
reading the app's own source
(`src/QT/QMostInterface/QMostInterface.cpp`, author `michalm`/
`Michał Motyl`).

**Status**: transport framing and checksum fully confirmed from real
code. Every command byte actually observed in use across the whole
application is listed below, verbatim. Fields marked uncertain are
exactly that — not guessed further.

## Transport

- Plain RS232 serial, opened as a Qt `SerialPort`: **`/dev/ttyS1`,
  115200 baud, 8 data bits, 1 stop bit, no parity, no flow control**
  (`QCanInterface::init_can_uart()`).
- 115200 baud matches the already-documented `TpPvVerifyPin` VxWorks
  shell console and the `rns_code_finders` tool's own port speed —
  plausibly a platform-wide standard rate for this whole product
  family, though `/dev/ttyS1` here is a genuinely separate physical
  link, not confirmed to be the same UART as either of those.

## Frame format

```
STX (0x02)  <payload>  ETB (0x17)  <2 ASCII hex CRC digits>  ETX (0x03)
```

**Payload byte encoding is mixed, not plain hex ASCII**: each payload
byte `b` is encoded as a single ASCII hex digit (`sprintf("%x", b)`,
one output byte) if `b < 16`; otherwise the raw byte value is written
through unchanged. This means a byte ≥16 appears as one literal byte
in the frame, while a byte <16 appears as its ASCII hex-digit
character — the receiver's own `AsciiToChar[]` lookup table reverses
only the hex-digit half of this (`0-9`/`A-F`/`a-f` → 0-15), while any
byte it doesn't recognize as a hex-digit character passes through
`check_cmd_from_can()`'s own parsing path for raw bytes.

**Checksum**: a real 2's-complement sum over every payload byte
between `STX` and `ETB` (summing whatever raw byte values were
actually transmitted, post-encoding): `crc = (sum XOR 0xFF) + 1`,
rendered as 2 ASCII hex digits (high nibble, then low nibble).

**Fixed ACK frame**, sent in response to any valid received frame:

```
STX (0x02)  0x06  ETB (0x17)  0x46  0x41  ETX (0x03)
```

(`0x46 0x41` = ASCII `"FA"` — plausibly an actual literal
acknowledgement word, not decoded further.)

## Outbound commands (box → head unit)

Every real call site in the whole application that constructs an
outbound frame. First 2 payload bytes are a real command-group/command
pair in every case observed:

| Bytes | Real sender | Payload shape | Meaning |
|---|---|---|---|
| `0x00 0x09` | `getDeviceStatus()` | no further payload | Query device/link status; box waits for the fixed ACK frame |
| `0x00 0x01` | `sendServiceList()` / `sendCustomList()` | `+ (idx+1) as 2 nibble bytes + (count) as 2 nibble bytes + 0x00 0x04 0x05 0x06 0x08 0x09 + up to 24 (service list) or 10 (custom list) ASCII chars of the item name | Send one channel/service-list entry, 1-indexed, with the list's total count; repeated once per entry. The `0x00 0x04 0x05 0x06 0x08 0x09` run between the index/count fields and the name string is real and constant in every call observed, but its own field-by-field meaning (vs. being one opaque fixed header) is **not individually decoded** |
| `0x00 0x02` | `set_pos_on_can()` | `+ (pos+1) as 2 nibble bytes + up to 32 ASCII chars of an info string` | Announce the currently-selected channel position (1-indexed), with optional free-text info (e.g. current programme title) |

Every send is followed by `wait4ack()` (a 2-second window, `20 ×
100ms` polls) looking for the fixed ACK frame above; a missing ACK is
logged as a real warning but not otherwise retried beyond the caller's
own loop.

## Inbound commands (head unit → box)

Decoded from 3 separate real `onCanRecieve(QByteArray *data)` handlers
(`QMostTvList.cpp`, `QTvList.cpp`, `QMostMediaPlayer.cpp`) — **the same
leading byte can mean a different real action depending on which UI
screen/mode is currently active**, a real, deliberate context-
dependent command multiplexing scheme, not 3 independent protocols.
`data->at(0)` is always the command byte; `data->at(1)`, where used, is
a real sub-parameter.

| Byte | TV-channel-list context | Media-player context | Service-browser context |
|---|---|---|---|
| `0x80` | — | — | Move selection down ("left wheel") |
| `0x81` | Debounced channel change (new index in byte 1, 1.2s settle timer) | — | Move selection up |
| `0x82` | TV on/off (`bool` in byte 1) | Quit back to TV | Confirm/OK |
| `0x83` | — | — | Show INFO, or start auto-scan if no saved channels yet |
| `0x84` | — | — | A specific menu action (internal code `0x56`, not independently named) |
| `0x85` | — | "Back to current track" (seen only in a commented-out, disabled handler) | Refresh/reset display timer |
| `0x86` | — | Next track (commented-out handler; byte 1 >0 implies fast-forward) | — |
| `0x87` | — | Previous track (commented-out handler) | — |
| `0x88` | EPG open, only if byte 1 `==0x02` | — | Refresh/reset display timer |
| `0x89` | Remote-control relay (see below) | Remote-control relay (UP/DOWN/OK subset only) | — |
| `0x8b` | TV on/off, inverted polarity from `0x82` | — | — |

**`0x89`'s own byte-1 sub-codes** (the real remote-control/menu-
navigation relay — confirmed identical across both contexts that use
it):

| Byte 1 | Action |
|---|---|
| `0x00` | Close menu (only if a menu is already open) |
| `0x01` | Open menu |
| `0x03` | UP |
| `0x04` | DOWN |
| `0x05` | EXIT (suppressed if already at the root menu) |
| `0x06` | OK |

## Reproducing this work

```python
def encode_payload(data: bytes) -> bytes:
    out = bytearray()
    for b in data:
        out += f"{b:x}".encode() if b < 16 else bytes([b])
    return bytes(out)

def checksum(data: bytes) -> str:
    s = sum(data) & 0xFF
    crc = ((s ^ 0xFF) + 1) & 0xFF
    return f"{crc:02x}"

def build_frame(payload: bytes) -> bytes:
    enc = encode_payload(payload)
    return b"\x02" + enc + b"\x17" + checksum(enc).encode() + b"\x03"
```

Real source: `BASE/Other/rns510_dtv-master/src/QT/QMostInterface/
QMostInterface.cpp` (transport, outbound commands) and
`onCanRecieve()` in `QMostTvList.cpp`/`QTvList.cpp`/
`QMostMediaPlayer.cpp` (inbound commands). See
[Sirius TravelLink and North America Discs](Sirius-TravelLink-and-North-America-Discs)
and [HOST BSP and Vehicle Coding](HOST-BSP-and-Vehicle-Coding) for
where this tool was first found and why its protocol was initially
(wrongly) assumed to be BAP.
