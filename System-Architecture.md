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
  subgraph Accelerometer Node
    A1[Startup & Init I2C + BLE]
    A2[Wait for Motion Interrupt]
    A3[Read Accel Data]
    A4[Notify Base via BLE GATT]
    A1 --> A2 --> A3 --> A4
  end

  subgraph Camera Node
    C1[Startup & Wi-Fi Connect]
    C2[Idle or Triggered by Base]
    C3[Capture Frame]
    C4[Run Fall Classifier]
    C5[Send Result to Base (JSON)]
    C1 --> C2 --> C3 --> C4 --> C5
  end

  subgraph Base Node
    B1[BLE GATT Connect to Accel Node]
    B2[Receive Motion Notification]
    B3[Wait for Vision Data]
    B4[Fusion Logic: Confirm Fall]
    B5[Trigger Actuator]
    B6[Publish to MQTT Broker]
    B1 --> B2 --> B3 --> B4 --> B5 --> B6
  end

  A4 --> B2
  C5 --> B3
graph TD
  subgraph Accelerometer Node
    A1[Startup & Init I2C + BLE]
    A2[Wait for Motion Interrupt]
    A3[Read Accel Data]
    A4[Notify Base via BLE GATT]
    A1 --> A2 --> A3 --> A4
  end

  subgraph Camera Node
    C1[Startup & Wi-Fi Connect]
    C2[Idle or Triggered by Base]
    C3[Capture Frame]
    C4[Run Fall Classifier]
    C5[Send Result to Base (JSON)]
    C1 --> C2 --> C3 --> C4 --> C5
  end

  subgraph Base Node
    B1[BLE GATT Connect to Accel Node]
    B2[Receive Motion Notification]
    B3[Wait for Vision Data]
    B4[Fusion Logic: Confirm Fall]
    B5[Trigger Actuator]
    B6[Publish to MQTT Broker]
    B1 --> B2 --> B3 --> B4 --> B5 --> B6
  end

  A4 --> B2
  C5 --> B3
```


---

## 📡 Communication Architecture

See: [Wireless Communication & Protocols ➜](Wireless-Communication-&-Protocols)

---

> 📝 Diagrams are critical for this section. Add PNGs with proper labels to visually show node interactions and flows.
