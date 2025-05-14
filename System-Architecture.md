# ⚙️ System Architecture

This page outlines the hardware and software architecture for the Sisyphus-Blue project.
** To be updated **

---

## 🔧 Hardware Block Diagram

The system consists of multiple sensor nodes (e.g., fall detection units) and a base node responsible for coordination and communication. The key hardware components include:

- Accelerometer or vision sensor (e.g., thingy52, or ESP32-CAM)
- MCU (STM32 or ESP32)
- Actuator (e.g., buzzer, LED, or speaker)
- Base node (e.g., Jetson NX)
- PC/web dashboard (e.g., M5core2)

🖼️ **[Insert a labeled diagram here]**

> 📌 _You can create a block diagram using draw.io, Lucidchart, or even PowerPoint/Google Slides. Export as PNG and upload to the wiki or link from your repo._

---

### 📦 Hardware Connections Summary

| Component       | Interface         | Description                            |
|-----------------|-------------------|----------------------------------------|
| Accelerometer   | I2C               | Captures motion for fall detection     |
| BLE Radio       | UART/SPI          | Wireless communication between nodes   |
| Buzzer/LED      | GPIO/PWM          | Acts as an alert actuator              |
| Base Node       | Ethernet/WiFi     | Collects data and sends to dashboard   |
| Vision Sensor   | Camera module     | Secondary validation of fall events    |

---

## 💻 Software Architecture (Top-Level)

The software runs on both sensor nodes and the base node. Each node operates under Zephyr RTOS, supporting multithreading, interrupts, and real-time data handling.

🖼️ **[Insert a top-level flowchart here]**

---

### 🧩 Sensor Node Software Flow

1. **Sensor Initialization**
2. **Periodic Sampling or Interrupt Trigger**
3. **Preprocessing or Filtering**
4. **Fall Detection Algorithm**
5. **BLE Broadcasting or Alert Trigger**
6. **Local Logging (optional)**

---

### 🖥️ Base Node Software Flow

1. **BLE/MQTT Listener Thread**
2. **Message Parsing and Logging**
3. **Dashboard Data Forwarding**
4. **Triggering Actuator if Required**
5. **Store to Filesystem / Cloud (optional)**

---

## 📡 Communication Architecture

See: [Wireless Communication & Protocols ➜](Wireless-Communication-&-Protocols)

---

> 📝 Diagrams are critical for this section. Add PNGs with proper labels to visually show node interactions and flows.
