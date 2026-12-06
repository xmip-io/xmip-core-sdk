# xmip-core-sdk

Simulators and emulators: the media a module is tested on, in process, with no
hardware and no network. Architecture decision record ADR-0061 placed a local
Automatic Certificate Management Environment (ACME) server for the identity
tests here too; none is written, because the cluster's own authority,
`xmip-core-provision-internal-ca`, answers ACME and its tests obtain
certificates from it offline
([ADR-0061](https://github.com/xmip-io/Xmip/blob/main/doc/decision/ADR-0061-a-provider-builds-against-the-sdk.md);
[built, not in the assembled service](../doc/architecture/estate-map.md#certificate-provisioning)).
Whether the SDK still holds one is the owner's to say.

A protocol is proved on the medium it rides: addresses, silence, collisions,
turnaround, lost characters. A medium belongs to no one protocol, so it lives
here rather than in any technology. Core's technologies are proved on these,
and so is a provider's. An end user may select one too, where a line is to be
simulated rather than wired.

The traits a module implements are not here. Each belongs to its capability:
a contract implements `xmip-core-contract`'s, a transport
`xmip-core-transport`'s.

## What is in it today

| Module | Simulates | Used by |
| --- | --- | --- |
| `sdk::serial` | a multi-drop serial bus: addressed devices, silence, collision, turnaround, unsolicited frames, a lost character, a break | M-Bus meters, HART field devices |
| `sdk::broadcast` | a medium every node hears: every other node gets each frame, the sender does not, a frame nobody hears is not acknowledged, frames lost on demand | Controller Area Network (CAN) protocols: can-bus, CANopen, ISO-TP, J1939, OBD-II, UDS |

Decided and not written: the air a radio protocol speaks over (ADR-0061
clause 9).

## A device on the serial bus

A device hears every frame on the bus and answers the ones addressed to it:

```rust
use std::sync::Arc;

use sdk::serial::{Bus, Device};

struct Meter;                       // impl Device for Meter { fn hear(..) }

let bus = Bus::new("rs485");
bus.attach(Arc::new(Meter));
// A master writes to the bus as it would to a port: the bus is a Line.
```

`xmip-core-transport-m-bus` and `xmip-core-transport-hart` in the estate are
complete examples, with two devices on one bus.
