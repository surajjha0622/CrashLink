# CrashLink

A crash alert that still gets out when there is no cell signal.

## Objective

To Build and test a device around its reliability in sending crash alerts when there is no cellular signal.
1. The device should be able to detect a crash using an IMU and GPS.
2. The device should be able to send an alert over LTE if there is a cellular signal.
3. The device should be able to send an alert over LoRa if there is no cellular signal.
4. Testing the device in real-world scenarios to ensure that it can reliably send crash alerts when there is no cellular signal.
5. Scalability: The device should be able to work in a network of multiple devices,with the ability to relay messages between devices to ensure that alerts can be sent even if some devices are out of range.

## Motive behind the CrashLink

In India, there are 1.5 lakh road accidents every year, and 50% of them happen in rural areas where there is no cellular signal. 
The current crash alert systems rely on cellular networks to send alerts, which means that if there is no cellular signal, the alert will not be sent. 
This can lead to delays in emergency response and can result in fatalities. If there is a reliable alert system that can ensure the alert reaches the 
competent authority in time, more lives can be saved. 


## How it works

Flow of information from the vehicle to the competent authority/Emergency services is as follows:

<p align="center">
<img src="assets/images/architecture_v1.png" width="900">
</p>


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

### Final Assembly

**Vehicle / Gateway Node**

<p align="center">
<img src="hardware/case/Vehicle,Gateway%20Node/Vehicle,Gateway_Node_Assembly.png" width="700" alt="Vehicle and Gateway Node Assembly">
</p>

**Relay Node**

<p align="center">
<img src="hardware/case/Relay%20Node/Relay_Node_Assembly.png" width="700" alt="Relay Node Assembly">
</p>

## Bill of Materials

| Component | Qty | Estimated Cost (USD) | Notes |
|---|---:|---:|---|
| ESP32-WROOM-32E-N8 Module | 3 | $12.00 |  |
| RFM95W LoRa | 3 | $23.00 |  |
| A7670C-LANS LTE | 2 | $14.00 | LCSC |
| MAX-M10s GPS | 1 | $12.00 | LCSC |
| MPU6050 | 1 | $4.00 | From IMU Module Based on MPU6050 |
| LoRa Antenna | 3 | $4.00 | Robu.in |
| LTE Antenna | 2 | $5.00 | Robu.in |
| GPS Antenna | 1 | $2.00 | Robu.in |
| U.FL's and U.FL to SMA connectors | 6 | $10.00 |  |
| 18650 Li-ion Battery | 3 | $20.00 |  |
| 18650 Battery Connector/Holder | 3 | $3.00 | Robu.in |
| Passives(Resistor,Caps,Diodes,Led's etc.) |  | $3.00 | Robu.in,LCSC |
| Other PCB Components(USB-C,buck, Logic level Shifter etc.) |  | $10.00 | LCSC,Robu.in |
| PCB1 | 5 | $15.00 |  |
| PCB2 | 5 | $10.00 |  |
| PCB Cleaning Supplies(ESD Brush,99% IPA) | 1 | $5.00 | Robu.in/Amazon |
| 3D Printed Enclosure | 3 | $20.00 |  |
| M3 Screws, Brass Inserts |  | $3.00 | Onlyscrews.in |
| Screw Terminals | 3 | $1.00 | Robu.in |
| Soldering Station | 1 | $50.00 |  |
| SMD Solder Paste | 1 | $9.00 | Robu.in |
| Flux | 1 | $5.00 | Robu.in |
| Fume Extractor | 1 | $21.00 | If needed |
| Total | = | $261.00 |  |


## License

MIT. See [LICENSE](LICENSE).
