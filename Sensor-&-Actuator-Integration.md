# 🔧 Sensor & Actuator Integration

This page details how each sensor and actuator in the **Sisyphus-Blue** system is integrated, configured, and used within the real-time fall detection pipeline.

---

## 📱 Accelerometer Node

### 🔹 Sensor: Onboard Accelerometer (e.g., MPU6050 or LSM6DSOX)

| Feature       | Value                     |
|---------------|---------------------------|
| Interface     | I2C                       |
| Sampling Rate | 100 Hz                    |
| Trigger Mode  | Interrupt on motion       |
| Range         | ±4g                       |
| MCU           | STM32 or ESP32            |

### 🔧 Integration Details:
- Initialised via Zephyr’s I2C interface using the sensor API
- Configured to trigger interrupts on acceleration threshold crossing (e.g., > 2.5g)
- ISR queues the motion event and peak value to BLE transmit buffer
- BLE advert carries encoded acceleration metadata to the base node

---

## 📷 Camera Node

### 🔹 Sensor: Embedded Camera (e.g., ESP32-CAM or Jetson Nano camera)

| Feature        | Value                     |
|----------------|---------------------------|
| Interface      | Wi-Fi or CSI (MIPI)       |
| Resolution     | QVGA / 640×480            |
| Capture Mode   | On motion request         |
| Inference Type | Lightweight fall classifier (CNN) |

### 🔧 Integration Details:
- Image captured only upon signal from accelerometer node or on periodic idle detection
- Model runs onboard or transmits image to base node over Wi-Fi
- Classification result (`fall_detected`, `confidence`) sent via JSON

> ⚠️ *For performance reasons, vision classification is deferred until needed.*

---

## 🧠 Base Node

### 🔹 Fusion Logic

- Receives BLE packets from accelerometer node
- Receives visual confirmation JSON from camera node
- Maintains a queue of temporal events for fusion
- Decides whether to trigger a fall alert if:
  - Acceleration + visual fall overlap within defined time window
  - Or visual classifier independently reaches high confidence

---

## 📢 Actuators

### 🔹 Buzzer / LED (Fall Alert Device)

| Feature     | Value           |
|-------------|-----------------|
| Interface   | GPIO / PWM      |
| Location    | Base node / Remote |
| Trigger     | On fall detection |

### 🔧 Integration Details:
- Controlled via a GPIO pin on the base node
- Activated for 2–5 seconds upon confirmed fall event
- Optional future integration with SMS/email over cloud MQTT

---

## 📂 Summary Table

| Device         | Sensor Type     | Interface | Trigger Method   | Action                               |
|----------------|------------------|-----------|------------------|--------------------------------------|
| Accel Node     | Accelerometer    | I2C       | Motion interrupt | Sends BLE advertisement              |
| Camera Node    | Camera + Classifier | Wi-Fi | Event-driven     | Sends JSON classification result     |
| Base Node      | N/A (fusion logic) | BLE/WiFi | Fusion algorithm | Sends MQTT + triggers actuator       |
| Actuator       | Buzzer/LED       | GPIO      | GPIO toggle      | Audible/visual alert                 |

---