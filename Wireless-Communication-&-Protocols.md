# 📡 Wireless Communication & Protocols

This page outlines the wireless architecture, communication protocols, and message formats used in **Sisyphus-Blue**.

---

## 🌐 Network Architecture Overview

Sisyphus-Blue uses a **star topology** wireless network, consisting of multiple embedded **sensor nodes** communicating with a **base node**. Communication is achieved using a combination of:

- **Bluetooth Low Energy (BLE)**: For local peer-to-peer wireless communication
- **MQTT over Wi-Fi**: For higher-level communication to the web dashboard or cloud services

Each sensor node collects data and broadcasts BLE advertisements. The base node acts as a BLE observer and MQTT publisher.

---

## 📶 Communication Protocols Used

| Layer        | Protocol   | Purpose                              |
|--------------|------------|--------------------------------------|
| Physical     | BLE        | Short-range sensor → base node comm  |
| Transport    | MQTT       | Event delivery to dashboard          |
| Application  | JSON       | Message encoding format              |

---

## 📤 BLE Advertisement Packet Format (Sensor Node ➜ Base Node)

Sensor nodes send BLE advertisements using manufacturer-specific data fields containing fall status and node ID.

| Byte(s)   | Field       | Description                    |
|-----------|-------------|--------------------------------|
| 0-1       | Device ID   | Unique sensor identifier       |
| 2         | Fall Status | 0 = normal, 1 = fall detected  |
| 3-4       | ____        | _________ (optional)           |
| 5-10      | Reserved    | Future data extension          |


> 🛠️ BLE payloads are broadcast at fixed intervals (e.g., every 1 second)

---

## 🔄 Base Node Message Handling

The base node listens for BLE packets, decodes them, and forwards fall events to an MQTT broker using the following format.

---

## 📡 MQTT Message Structure

- **Broker URL:** `mqtt://192.168.1.100:1883` *(or cloud address)*
- **Topic:** `sisyphus/fall_detection/<device_id>`
- **Payload:**
```json
{
  "did": 3,
  "timestamp": "2025-05-14 14:35:07",
  "event": "fall",
  "validated": true
}
```
---

## 📈 Message Protocol Diagram
> 🖼️ [Insert a labeled message flow diagram here]

Diagram should show:

> Sensor node → BLE broadcast

> Base node → MQTT publish

> Dashboard → MQTT subscribe

Use tools like draw.io or diagrams.net.

---

## 🧪 Data Rate Considerations

> BLE advertisements are lightweight (~15–20 bytes)

> MQTT messages are sent only on fall detection events (low frequency)

> Expected traffic: < 10 messages/min per node

---

## 🔐 Security (Optional)

> BLE messages are unauthenticated (local network only)

> MQTT may use username/password or TLS if connected to public broker

