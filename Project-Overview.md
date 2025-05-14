# 📘 Project Overview

## 🔖 Project Long Title: **Zephyr-Based Fall Detection Using Camera and IMU with MQTT and TensorRT**

## 🏷️ Project Short Title: `Sisyphus-Blue`

---

## 🧠 Project Scenario & Description

Sisyphus-Blue is an embedded system designed to detect falls in real time using a combination of accelerometer data and onboard image processing. The system deploys multiple wireless nodes to track an individual’s movement across a room and confirm suspected falls with vision data. Upon confirmed detection, it triggers an alert system via an actuator such as a buzzer or message over MQTT.

The goal is to deliver an accurate, low-latency monitoring system suitable for elderly care or assisted living environments, minimising false positives and maximising actionable insights.

---

## 🎯 Deliverables & Key Performance Indicators (KPIs)

> To be done

| Deliverable                            | KPI / Success Metric                                              |
|----------------------------------------|-------------------------------------------------------------------|
| ____________________________________   | _____________________________________________________             |
| Vision-based fall confirmation         | True positive rate > 90% with < 5% false positives                |
| Wireless alert and response system     | End-to-end latency < 500 ms from fall detection to actuator alert |
| Web/PC Dashboard for monitoring        | Refresh rate ≥ 1Hz with clear timestamped alerts                  |
| Data logging to filesystem             | Minimum 48 hours of storage with timestamped JSON entries         |

---

## 🧭 System Diagram Overview

🖼️ *[Insert system-level block diagram in the `System Architecture` page.]*

---

## 🧬 DIKW Pyramid Abstraction

This project integrates with the DIKW (Data, Information, Knowledge, Wisdom) abstraction as follows:

> To be done

- **Data**: Raw acceleration values from wearable devices, grayscale video frames from camera
- **Information**: Tagged location estimates and motion patterns with timestamps
- **Knowledge**: Detection of anomalous motion consistent with a fall event
- **Wisdom**: Decision to trigger an alert (or not) based on combined sensor evidence

This layered abstraction ensures meaningful insights are generated from low-level sensor data, enabling informed responses.

