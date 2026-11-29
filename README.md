# CrashLink

A crash alert that still gets out when there is no cell signal.

<p align="center">
<img src="assets/images/architecture_v1.png" width="900">
</p>

## The problem

Most of the highway stretches where crashes turn fatal are also the stretches
with one bar of signal or none at all. An airbag-triggered call to emergency
services is only useful if the phone, or the car, can actually reach a tower.
When it cannot, nobody finds out until somebody drives past.

CrashLink adds a second path. If the vehicle can reach LTE, it uses LTE. If it
cannot, it drops to a long-range 'sub-GHz' radio link and hops the alert through
cheap relay boxes until it reaches a gateway that *does* have signal. The
gateway puts it back on the cellular network.

The whole point is that the relays are dumb and cheap, so you can afford to put
them along the roads that need them.

## Three roles, two boards

| Role | What it does | Board |
|---|---|---|
| Vehicle node | Watches the IMU, holds a GPS fix, fires the alert over LTE or LoRa | PCB1 |
| Relay node | Listens, de-duplicates, retransmits. No cellular, no GPS | PCB2 |
| Gateway node | Receives over LoRa, forwards over LTE. Sited where signal exists | PCB1 |

The vehicle and gateway roles run the same hardware. They need the same parts
(modem, radio, SIM) and splitting them into two layouts meant paying for a third
PCB fabrication run and a third enclosure for no benefit. They are told apart in
firmware by the node ID. The gateway simply never uses its IMU or GPS.

## How an alert travels

1. The vehicle node decides a crash happened and builds a `CrashPacket`:
   magic bytes, source ID, last hop, type, sequence number, latitude, longitude,
   sensor flags.
2. It checks for cellular. With a usable connection it sends over LTE and stops
   there.
3. Without one, it transmits the packet over LoRa.
4. Any relay in range checks the magic bytes, rejects anything that is not from
   a vehicle node, drops packets it has already seen (a 32-entry ring of
   source + sequence), stamps itself as last hop and retransmits.
5. A gateway accepts packets whose last hop was a vehicle or a relay, and pushes
   the alert out over its own LTE link.

Vehicle nodes also send a heartbeat every five seconds, which is how you can
tell a quiet relay from a dead one.

## Repository layout

```
firmware/
  common/CrashLinkProtocol.h   packet struct, node IDs, radio setup
  VehicleNode/                 crash detection + transmit
  RelayNode/                   receive, de-dup, forward
  GatewayNode/                 receive, hand off to cellular
hardware/
  pcb/                         current EasyEDA Pro projects, renders, schematic PDFs
  case/                        Fusion 360 exports (STEP, USDZ)
docs/
  architecture.md              how the three roles fit together
  BOM_Board1_PCB1_*.xlsx       manufacturing BOM, vehicle/gateway board
  BOM_Board2_PCB2_*.xlsx       manufacturing BOM, relay board
  bom.csv                      older project-level shopping list
archives/                      superseded v1 PCBs and CAD
assets/images/Journal/         screenshots from the build log
JOURNAL.md                     day-by-day record of the whole build
```

## Hardware

### PCB1, vehicle and gateway

Built around an ESP32-WROOM-32E-N8 module rather than a dev board. The first
revision used a Waveshare ESP32-S3 board at around $11 a unit, which dominated
the per-node cost for no good reason. Dropping to the bare module meant
redesigning the power, USB and strapping circuitry from the ESP32-DevKitC v4
reference design, but it took most of the cost out of the board.

On it:

- **SIMCom A7670C-LANS** LTE Cat-1 modem with a pi matching network and a
  push-push SIM socket
- **u-blox MAX-M10S** GNSS receiver. Replaced the NEO-6M of the first revision;
  it has an integrated LNA and SAW filter, so it behaves with a passive antenna
- **RFM95W-915S2** sub-GHz radio for the relay link
- **TDK InvenSense MPU-6050** accelerometer and gyro for crash detection
- **TI TPS63001** buck-boost, so a single Li-ion cell works from full charge
  down to flat
- **CP2102N** USB-to-UART with a USB-C connector for programming
- Three U.FL connectors (LTE, GNSS, LoRa), a buzzer, three indicator LEDs,
  four tactile switches and a screw terminal for the battery

### PCB2, relay

The same ESP32 module, the same radio, the same power stage, and nothing else.
No modem, no SIM, no GPS, no IMU, no buzzer. That is deliberate: a relay only
has to hear a packet and say it again, and the cheaper it is the more of them
you can hang along a road. 47 placements against 105 on PCB1.

Schematics: [PCB1](hardware/pcb/SCH_Node1,3.pdf) and [PCB2](hardware/pcb/SCH_RNode.pdf).

### PCB views

**PCB1 (vehicle / gateway)**

| Top | Bottom |
|---|---|
| ![](hardware/pcb/2D_Node1,3_Top.png) | ![](hardware/pcb/2D_Node1,3_Bottom.png) |

<p align="center">
<img src="hardware/pcb/3D_Node1,3.png" width="700">
</p>

**PCB2 (relay)**

| Top | Bottom |
|---|---|
| ![](hardware/pcb/2D_RNode_Top.png) | ![](hardware/pcb/2D_RNode_Bottom.png) |

<p align="center">
<img src="hardware/pcb/3D_RNode.png" width="700">
</p>

### Enclosures

Designed in Fusion 360 around the board outlines, with a battery cover, a SIM
cover on the vehicle case, and separate top and bottom button pieces (the first
button design was a single part with a narrow waist, which could not physically
be fitted through its own hole).

| Vehicle | Relay |
|---|---|
| ![](assets/images/vehicle_node3.png) | ![](assets/images/relay_node0.png) |

STEP and USDZ exports are in `hardware/case/`.

## Firmware

Arduino sketches targeting the ESP32. They need `SPI` and the
[arduino-LoRa](https://github.com/sandeepmistry/arduino-LoRa) library.

```
firmware/common/CrashLinkProtocol.h   shared by all three
firmware/VehicleNode/VehicleNode.ino
firmware/RelayNode/RelayNode.ino
firmware/GatewayNode/GatewayNode.ino
```

`CrashLinkProtocol.h` holds the packet struct, the node IDs, the radio pin map
and `initCrashLinkRadio()`, which brings the radio up at SF9, 125 kHz bandwidth,
4/5 coding rate, sync word `0x12`. The pin map matches the PCB and is at the top
of the header if you are breadboarding against something else.

To exercise the chain on bench hardware, flash all three, open a serial monitor
on the vehicle node at 115200, and press `C`. That builds a crash packet and
transmits it. `R` clears the buzzer. The relay should print `RX` and
`Packet forwarded`; the gateway should print `CRASH ALERT RECEIVED`.

## Where this actually stands

Honest status, because the firmware looks more finished than it is.

**Done:** both PCB layouts, routed and with the RF sections matched; schematics
reviewed against the datasheets and against forum feedback; vehicle and relay
enclosures modelled; a LoRa packet format that survives a three-hop bench test.

**Not done:**

- **Crash detection is not implemented.** The MPU-6050 is on the board and in
  the BOM, but `VehicleNode.ino` fires an alert when you type `C` on the serial
  port. Nothing reads the IMU.
- **GPS is not implemented.** `latitude` and `longitude` are hardcoded to `0.0`
  and `sensorFlags` is always `0`. The MAX-M10S is not talked to.
- **LTE is not implemented, anywhere.** `GatewayNode.ino` opens a UART for the
  A7670 and then prints `Cellular notification not yet implemented.` The
  vehicle node has no cellular path at all, so the "try LTE first, fall back to
  LoRa" logic described above is design intent, not running code.
- **The radio frequency does not match the hardware.** `CL_LORA_FREQ` is set to
  `433E6`, but the part in both BOMs is an RFM95W-915S2, which is a 915 MHz
  module. One of the two has to change, and the answer depends on where this is
  deployed: 915 MHz is not licence-exempt in India, where the sub-GHz ISM
  allocation is 865 to 867 MHz. Settle this before ordering boards.
- **No boards have been fabricated.** As of the last journal entry nothing has
  been sent out. Gerbers for the current revision are not exported either;
  `hardware/pcb/` has the EasyEDA projects and renders, and the only gerbers in
  the repo are for the superseded v1 boards under `archives/`.
- **No gateway enclosure for the current board.** `hardware/case/` has vehicle
  and relay only. The v1 gateway case in `archives/cad/` was drawn around the
  old PCB outline.
- **The packet has no integrity or authenticity check.** `CrashPacket` goes out
  as raw struct bytes with no CRC and no signature, so anything on the right
  frequency and sync word can inject an alert. Fine for a bench test, not fine
  for anything real.
- **`docs/testing.md` is empty** and `docs/bom.csv` is out of date.

## Build log

`JOURNAL.md` has the day-by-day record from 4 June onward, including the
mistakes: the SIM socket missing from the first layout, the decoupling caps that
were not there, the GPS antenna connector that was not there, the MPU-6050
pull-ups that were not there, and the three separate times the schematic was
declared final. There are timelapses linked from most entries.

## License

MIT. See [LICENSE](LICENSE).
