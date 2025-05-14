# 📡 Wireless Communication & Protocols

This page outlines the wireless architecture, communication protocols, and message formats used in **Sisyphus-Blue**.

---

## 🌐 Network Architecture Overview

Sisyphus-Blue uses a **multi-node wireless network** in a star topology:

- **Accelerometer Node** detects motion events and transmits structured BLE advertisement packets.
- **Camera Node** captures and transmits visual confirmation data using Wi-Fi or BLE to the base node.
- The **Base Node** fuses the two data streams, determines if a fall occurred, and publishes alerts to an MQTT broker.

This setup allows **low-power motion sensing** and **event-driven vision processing**, while maintaining reliable real-time detection and alert capabilities.


---

## 📶 Communication Protocols Used

| Layer        | Protocol   | Source → Target          | Purpose                                  |
|--------------|------------|--------------------------|------------------------------------------|
| Physical     | BLE        | Accel Node → Base Node   | Motion event data via BLE advertisements |
| Transport    | Wi-Fi/BLE  | Camera Node → Base Node  | Visual fall confirmation or status       |
| Application  | MQTT       | Base Node → Dashboard    | Publish alerts and system logs           |
| Format       | JSON       | All                      | Encoded messages                         |

---

## 📤 BLE Advertisement Packet Format (Accelerometer Node)

### BLE Payload Format:

| Byte(s)   | Field       | Description                         |
|-----------|-------------|-------------------------------------|
| 0-1       | Device ID   | Unique sensor identifier            |
| 2         | Event Flag  | 0 = normal, 1 = fall-like motion    |
| 3-6       | ____        | _________                           |
| 7-10      | Reserved    | Future data extension               |

---

### 📸 Wi-Fi Message Format (Camera Node)

The camera node sends detection results **only after motion is detected**, to minimise bandwidth usage. Images or classification results are sent to the base node via Wi-Fi (HTTP POST or raw socket).

### JSON Payload (example):
```json
{
  "did": 2,
  "timestamp": "2025-05-14 14:35:12",
  "fall_detected": true,
  "confidence": 0.92
}
```

---

## 📡 MQTT Message Structure

- **Broker URL:** `mqtt://192.168.1.100:1883` *(or cloud address)*
- **Topic:** `sisyphus/fall_detection/<device_id>`
- **Payload:**
```json
{
  "source": "fusion",
  "timestamp": "2025-05-14 14:35:13",
  "fall_event": true,
  "from": ["accel", "camera"],
  "confidence": 0.91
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

## 🔐 Security (Optional)

> BLE data is local and unencrypted.

> Wi-Fi messages may be authenticated using shared token or local network ACLs.

> MQTT may use username/password or TLS if connected to public broker.

