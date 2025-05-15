This page outlines the hardware and software architecture of **Sisyphus-Blue**, a multimodal fall detection system that combines an accelerometer-based motion detection device, a camera-based vision node, and a centralized base node that performs fusion and decision logic.

---

## 🧱 Hardware Architecture

### 🔹 System Overview

The system consists of three primary components:

1. **Accelerometer Node**  
   - Detects motion anomalies (e.g., sudden acceleration)
   - Sends event data via BLE connection to the base node

2. **Camera Node**  
   - Captures visual context following a suspected fall
   - Sends either classification results or image data to the base node over Wi-Fi

3. **Base Node**  
   - Receives both data streams  
   - Executes data fusion algorithms to confirm a fall event  
   - Triggers alerts and publishes data to MQTT broker

---

## 🔧 Hardware Block Diagram

![4011 project](https://github.com/user-attachments/assets/40c03303-17b4-466c-84a0-c643cb18f394)


> 📌 _You can create a block diagram using draw.io, Lucidchart, or even PowerPoint/Google Slides. Export as PNG and upload to the wiki or link from your repo._

---

### 📋 Hardware Connections Summary

| Device         | Component                     | Interface      | Details                                                              |
|----------------|-------------------------------|----------------|----------------------------------------------------------------------|
| **Accel Node** | Accelerometer (e.g. MPU6050)  | I2C            | Connects to MCU; INT pin triggers on fall-like motion               |
|                | BLE module (onboard/SoC)      | UART / native  | Sends BLE notification via GATT characteristic to base node                                |
|                | MCU (e.g. STM32 / ESP32)      | N/A            | Hosts Zephyr-based firmware for sampling and BLE transmission       |
| **Camera Node**| Camera (e.g. ESP32-CAM)       | CSI / internal | Captures image frames; runs classifier or sends to base node        |
|                | Wi-Fi module (onboard)        | 802.11         | Sends JSON fall confirmation to base node                           |
| **Base Node**  | BLE Radio (e.g. USB Dongle)   | USB / UART     | Receives BLE packets from accel node                                |
|                | Wi-Fi (onboard / USB)         | 802.11         | Receives camera node's JSON messages                                |
|                | MCU or SBC (Jetson, Pi)       | All            | Runs fusion algorithm, handles GPIO + MQTT                          |
|                | Buzzer / LED (actuator)       | GPIO           | Alerts triggered via GPIO output                                    |
| **Dashboard**  | PC / Web Client               | Wi-Fi / ETH    | Subscribes to MQTT for real-time fall alerts                        |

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
