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

```mermaid
graph TD
  %% Accelerometer Node
  A1["Accel Node: Init I2C & BLE"]
  A2["Accel Node: Wait for Motion"]
  A3["Accel Node: Read Accel Data"]
  A4["Accel Node: BLE Notify Base"]

  A1 --> A2 --> A3 --> A4

  %% Camera Node
  C1["Camera Node: Wi-Fi Connect"]
  C2["Camera Node: Idle / Triggered"]
  C3["Camera Node: Capture Image"]
  C4["Camera Node: Run Classifier"]
  C5["Camera Node: Send JSON to Base"]

  C1 --> C2 --> C3 --> C4 --> C5

  %% Base Node
  B1["Base Node: Connect to BLE Peripheral"]
  B2["Base Node: Receive Motion Notify"]
  B3["Base Node: Await Camera Data"]
  B4["Base Node: Run Fusion Logic"]
  B5["Base Node: Trigger Actuator"]
  B6["Base Node: Publish MQTT Message"]

  B1 --> B2 --> B3 --> B4 --> B5 --> B6

  %% Inter-node data flows
  A4 --> B2
  C5 --> B3

```


---

## 📡 Communication Architecture

See: [Wireless Communication & Protocols ➜](Wireless-Communication-&-Protocols)

---

> 📝 Diagrams are critical for this section. Add PNGs with proper labels to visually show node interactions and flows.
