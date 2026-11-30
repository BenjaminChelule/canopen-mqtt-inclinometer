# CANopen inclinometer to MQTT on a Raspberry Pi

A data pipeline that takes live pitch and roll from an industrial ifm JD2120 CANopen inclinometer and publishes them over MQTT, so any device on the network can display or log them. A Raspberry Pi with a CAN HAT runs CODESYS as the CANopen master. A structured-text program scales the raw slope values, packs them as JSON and publishes them to a Mosquitto broker on the Pi.

The project bridges three worlds: the CAN fieldbus, a PLC runtime, and IT-style publish/subscribe messaging. I built it during vacation work in the electrical department at J.A. Engineering Works (July 2026).

<p align="center">
  <a href="docs/images/bench.jpg"><img src="docs/images/bench.jpg" alt="Inclinometer wired to the Raspberry Pi and CAN HAT" width="520"></a>
</p>

## How it works

```mermaid
flowchart LR
    S["ifm JD2120<br/>±90°, 0.01° resolution"] -->|"CANopen PDOs<br/>125 kbit/s, node 10"| HAT["CAN HAT"]
    HAT -->|"SPI → SocketCAN can0"| PLC["CODESYS Control<br/>for Raspberry Pi<br/>(CANopen master)"]
    PLC -->|"MQTT, 127.0.0.1:1883<br/>every 200 ms"| B["Mosquitto 2.0.21<br/>(on the Pi)"]
    B -->|"inclinometer/angles<br/>JSON"| E["MQTT Explorer"]
    B -.->|"planned"| G["Python GUI / 3D model"]
    DEV["CODESYS IDE<br/>(Windows PC)"] -.->|"download, debug"| PLC
```

- **Sensor.** The JD2120 is a two-axis MEMS inclinometer (accelerometer plus gyroscope) using CANopen DS301 with the DSP-410 inclinometer profile. It keeps its factory settings: 125 kbit/s, node ID 10.
- **Bus.** CAN H and CAN L run over M12 connectors to the HAT, terminated with 120 Ω at both ends. The sensor has its own 9–30 V industrial supply.
- **Master.** In the CODESYS device tree, a CANopen Manager reads the sensor's EDS file. The transmit PDOs map the longitudinal and lateral slopes to `%IW0` and `%IW1`.
- **Publish.** A structured-text program (IEC 61131-3) scales the raw signed 16-bit values (0.01° per digit) to degrees and builds `{"pitch": …, "roll": …}`. The CODESYS MQTT Client SL library publishes it to `inclinometer/angles` every 200 ms.
- **Subscribe.** Any MQTT client on the network can subscribe without changing the acquisition side.

<a href="docs/images/architecture.png"><img src="docs/images/architecture.png" alt="System architecture with the protocol used on each link" width="760"></a>

## Design choices

| Decision | Why |
|---|---|
| CODESYS as the CANopen master | Handles the object dictionary, NMT and PDO mapping from the EDS file, so no CANopen stack had to be written. |
| Keep the factory settings | 125 kbit/s and node 10 work out of the box and are easy to reproduce. |
| Publish/subscribe with MQTT | Separates acquisition from display. The acquisition side is now finished, and dashboards, loggers or 3D views are added purely as subscribers. |
| Broker on the Pi, publishing over loopback | One self-contained box. No sensor traffic leaves the Pi unless a client subscribes. |
| JSON messages | Human-readable in MQTT Explorer and easy to parse in any language. |
| ARP-based discovery of the Pi | CODESYS identifies the runtime by its gateway address, not its IP. A broadcast ping followed by `arp -a` finds the Pi's IP address. |

<a href="docs/images/codesys.png"><img src="docs/images/codesys.png" alt="CODESYS CANopen configuration and I/O mapping" width="760"></a>

## Findings

| Item | Result |
|---|---|
| CANopen communication | Sensor configured from its EDS file and read cyclically by CODESYS |
| End-to-end pipeline | `inclinometer/angles` appeared in MQTT Explorer as soon as the PLC program was downloaded |
| Response | Tilting the sensor changed pitch and roll in real time |
| Publish interval | 200 ms in the PLC program |
| Python GUI | Not built yet. MQTT Explorer was used to view the data |

<a href="docs/images/mqtt-explorer.png"><img src="docs/images/mqtt-explorer.png" alt="Live JSON on inclinometer/angles in MQTT Explorer" width="410"></a>

### Debugging lessons

- `wsTopicName` and `mqttClient` are `VAR_IN_OUT` and must be passed on every call, and the topic must be declared as `WSTRING(1024)`.
- `MQTTPublish` fires on a rising edge of `xExecute`, so it is called with FALSE and then TRUE once per timer tick.
- If `pbPayload` is missing, the publish block sends whatever is in memory. This showed up as unreadable characters in the subscriber.

### Limits of these results

- Tested on the bench, not on a machine.
- Angle accuracy was not checked against a reference such as a digital level.
- The broker runs without authentication or TLS. That's fine on a closed bench network but not for deployment.

## Recommendations

1. Build a Python desktop GUI (paho-mqtt) with live gauges and a rolling plot.
2. Add a 3D view that mirrors the sensor's orientation, plus a browser version using MQTT over WebSockets.
3. Turn on Mosquitto authentication and TLS before connecting it to a site network.
4. Check accuracy against a calibrated digital level across the ±90° range.
5. Log readings with timestamps for trend analysis, and add tilt-alarm thresholds on their own topic.

## Repository layout

<!-- TODO: adjust to match your actual folders -->

| Path | Holds |
|---|---|
| `codesys/` | CODESYS project export, including `PLC_PRG` (structured text) |
| `mosquitto/` | Broker configuration |
| `report/` | LaTeX project report with TikZ CAN and MQTT diagrams |
| `docs/` | draw.io system schematic and images |

## Try it without hardware

```bash
# Start a broker and publish a fake reading
mosquitto -v &
mosquitto_pub -t inclinometer/angles -m '{"pitch": 1.54, "roll": -0.69}'

# Subscribe from another terminal
mosquitto_sub -t inclinometer/angles -v
```

## Licence

Code is released under the MIT licence. See [LICENSE](LICENSE).
