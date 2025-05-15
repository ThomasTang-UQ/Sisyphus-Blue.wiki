# 📡 Wireless Communication & Protocols

This page outlines the wireless architecture, communication protocols, and message formats used in **Sisyphus-Blue**.

---

## 🌐 Network Architecture Overview

Sisyphus-Blue uses a **multi-node wireless network** in a star topology:

- **Accelerometer Node** acts as a BLE peripheral, exposing a custom GATT service. The base node connects as a central client and subscribes to motion event notifications.
- **Camera Node** captures and transmits visual confirmation data using Wi-Fi or BLE to the base node.
- The **Base Node** fuses the two data streams, determines if a fall occurred, and publishes alerts to an MQTT broker.

This setup allows **low-power motion sensing** and **event-driven vision processing**, while maintaining reliable real-time detection and alert capabilities.


---

## 📶 Communication Protocols Used

| Layer        | Protocol   | Source → Target          | Purpose                                  |
|--------------|------------|--------------------------|------------------------------------------|
| Physical     | BLE        | Accel Node → Base Node   | Motion event data via BLE GATT notification model |
| Transport    | Wi-Fi/BLE  | Camera Node → Base Node  | Visual fall confirmation or status       |
| Application  | MQTT       | Base Node → Dashboard    | Publish alerts and system logs           |
| Format       | JSON       | All                      | Encoded messages                         |

---

## 📤 BLE Notification Packet Format (Accelerometer Node)

### BLE Characteristic Format:

```json
{
  "did": 1,
  "fall_flag": true,
  "peak_accel": 2.87,
  "timestamp": 1715691017
}
```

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
```mermaid
graph TD
  A["Accelerometer Node (BLE Peripheral)"] -->|GATT Notification<br>Fall Event Data| B["Base Node"]
  C["Camera Node (Wi-Fi)"] -->|JSON Message<br>Vision Result| B
  B -->|MQTT Publish<br>sisyphus/fall_alerts/<did>| D["Dashboard / Logger"]
  D -->|MQTT Subscribe| B
```



---

## 🔐 Security (Optional)

> BLE data is local and unencrypted.

> Wi-Fi messages may be authenticated using shared token or local network ACLs.

> MQTT may use username/password or TLS if connected to public broker.

