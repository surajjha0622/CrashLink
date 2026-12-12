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
  pcb/                         current EasyEDA Pro projects, renders, schematic PDFs,Gerbers
  case/                        Fusion 360 exports (STEP, USDZ)
docs/
  architecture.md              how the three roles fit together
  BOM_Board1_PCB1_*.xlsx       manufacturing BOM, vehicle/gateway board
  BOM_Board2_PCB2_*.xlsx       manufacturing BOM, relay board
  bom.csv                      Current Simplified shopping list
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

## Bill of Materials

| Component | Qty | Estimated Cost (USD) | Link/Notes |
|---|---:|---:|---|
| ESP32-WROOM-32E-N8 Module | 3 | $12.00 | https://robu.in/product/espressif-esp32-wroom-32e-n8-modules/ |
| RFM95W LoRa | 3 | $23.00 | https://empere.in/product/low-power-transceiver-module-rfm95w-868s2/?stkn=4ac27c757459&variant=36985&gad_source=4&gad_campaignid=23924561674&gbraid=0AAAAACFZ1xMSVVsqrzIvv3DcevHHyWveg&gclid=CjwKCAiAuOnYBhA1EiwAH9Hv_Onz9egp34Ph6pFdnlrscd1Csqtw6LIcKhx4f8GBToSzxCmEEyRLTRoCrUkQAvD_BwE |
| A7670C-LANS LTE | 2 | $14.00 | LCSC |
| MAX-M10s GPS | 1 | $12.00 | LCSC |
| MPU6050 | 1 | $4.00 | From IMU Module Based on MPU6050 |
| LoRa Antenna | 3 | $4.00 | Robu.in |
| LTE Antenna | 2 | $5.00 | Robu.in |
| GPS Antenna | 1 | $2.00 | Robu.in |
| U.FL's and U.FL to SMA connectors | 6 | $10.00 |  |
| 18650 Li-ion Battery | 3 | $20.00 | https://robu.in/product/samsung-18650-30q-li-ion-battery/ |
| 18650 Battery Connector/Holder | 3 | $3.00 | Robu.in |
| Passives(Resistor,Caps,Diodes,Led's etc.) |  | $3.00 | Robu.in,LCSC |
| Other PCB Components(USB-C,buck, Logic level Shifter etc.) |  | $10.00 | LCSC,Robu.in |
| PCB1 | 5 | $15.00 |  |
| PCB2 | 5 | $10.00 |  |
| PCB Cleaning Supplies(ESD Brush,99% IPA) | 1 | $5.00 | Robu.in/Amazon |
| 3D Printed Enclosure | 3 | $20.00 |  |
| M3 Screws, Brass Inserts |  | $3.00 | Onlyscrews.in |
| Screw Terminals | 3 | $1.00 | Robu.in |
| Soldering Station | 1 | $50.00 | https://robu.in/product/1-month-warranty-1259/ |
| SMD Solder Paste | 1 | $9.00 | Robu.in |
| Flux | 1 | $5.00 | Robu.in |
| Fume Extractor | 1 | $21.00 | https://robu.in/product/493-esd-smoke-absorber-fume-extractor-16w/ |
| Total | = | $261.00 |  |


## License

MIT. See [LICENSE](LICENSE).
