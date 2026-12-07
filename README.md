
<div align="center">

# WORKVITAL

### IoT-Based Wearable Industrial Worker Safety Monitoring System

<img src="images/project-overview.jpg" width="700" alt="WORKVITAL Project Overview">

**Smart Wearable Technology for Industrial Worker Safety**

<br>

![ESP32](https://img.shields.io/badge/Controller-ESP32-blue)
![IoT](https://img.shields.io/badge/Technology-IoT-green)
![Embedded C](https://img.shields.io/badge/Language-Embedded_C-orange)
![Project](https://img.shields.io/badge/Project-Prototype-purple)

</div>

---

## 📌 1. Project Overview

WORKVITAL is an IoT-based wearable industrial worker safety monitoring system designed to improve workplace safety.

The system uses an ESP32 microcontroller and multiple sensors to monitor selected worker health parameters and environmental conditions.

When abnormal readings are detected, the system provides alerts through a vibration motor and supports remote monitoring using IoT technology.

## 🎯 2. Project Objectives

- Monitor worker heart rate.
- Estimate blood oxygen saturation (SpO2).
- Monitor temperature using a non-contact sensor.
- Monitor environmental air quality.
- Detect abnormal sensor readings.
- Provide alerts during unsafe conditions.
- Enable remote monitoring through an IoT dashboard.

## 🖼️ 3. Project Prototype

<div align="center">

<img src="images/prototype.jpg" width="650" alt="Actual WORKVITAL Prototype">

**WORKVITAL Wearable Prototype**

</div>

> Replace this image with an actual photograph of your working prototype.

## ⚙️ 4. Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| MAX30102 | Heart rate and SpO2 estimation |
| MLX90614 | Non-contact temperature measurement |
| MQ-135 | Environmental air quality sensing |
| Vibration Motor | Alert indication |

## 💻 5. Technologies Used

- Embedded C
- Arduino IDE
- ESP32
- Internet of Things (IoT)
- MQTT
- Firebase
- Flutter

## 🏗️ 6. System Architecture

<div align="center">

<img src="docs/block-diagram.png" width="650" alt="WORKVITAL System Block Diagram">

**WORKVITAL System Architecture**

</div>

### System Flow

```text
     MAX30102
         |
     MLX90614
         |
       MQ-135
         |
         v
    ESP32 Controller
         |
    Data Processing
         |
    Threshold Checking
         |
    +----+-------+
    |            |
    v            v
 Vibration     Wi-Fi
   Alert         |
                 v
             MQTT / Firebase
                 |
                 v
           Flutter Dashboard
```

## 🔄 7. Working Principle

1. Sensors collect worker health and environmental readings.
2. ESP32 receives the sensor data.
3. The controller processes the readings.
4. The system checks readings against configured thresholds.
5. A vibration alert is activated when abnormal conditions are detected.
6. Wi-Fi connectivity sends data to the monitoring platform.
7. The dashboard displays the available monitoring information.

## ✨ 8. Key Features

- Wearable worker safety monitoring.
- Heart rate monitoring.
- SpO2 estimation.
- Non-contact temperature monitoring.
- Air quality monitoring.
- Vibration-based alerts.
- IoT-based remote monitoring.
- Mobile dashboard integration.

## 📱 9. Dashboard

<div align="center">

<img src="images/dashboard.jpg" width="650" alt="WORKVITAL Monitoring Dashboard">

**WORKVITAL Monitoring Dashboard**

</div>

## 📁 10. Project Folder Structure

```text
WORKVITAL/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── project-overview.md
│   ├── block-diagram.png
│   ├── circuit-diagram.png
│   └── presentation.pdf
│
├── hardware/
│   ├── components-list.md
│   ├── connections.md
│   └── circuit-details.md
│
├── firmware/
│   └── esp32/
│       ├── WORKVITAL.ino
│       └── libraries.md
│
├── software/
│   ├── firebase/
│   ├── mqtt/
│   └── flutter/
│
├── images/
│   ├── project-overview.jpg
│   ├── prototype.jpg
│   └── dashboard.jpg
│
└── results/
    ├── testing.md
    └── future-enhancements.md
```

## 🏭 11. Applications

- Industrial worker safety monitoring.
- Workplace health monitoring.
- Environmental condition monitoring.
- Wearable IoT safety applications.
- Industrial risk awareness systems.

## 🚀 12. Future Enhancements

- AI-based abnormal condition detection.
- GPS-based worker location tracking.
- Emergency notification system.
- Improved wearable design.
- Advanced cloud-based data analytics.
- Additional environmental sensors.

## 👨‍💻 13. Team Information

| Details | Information |
|---|---|
| Project Name | WORKVITAL |
| Team Leader | Kowshick K |
| Team Member | Arunachalam A |
| Institution | Kalaignar Karunanidhi Institute of Technology |
| Location | Coimbatore, Tamil Nadu, India |
| Domain | Healthcare and Life Sciences |

## 📊 14. Project Status

**Current Status:** Prototype Development

## ⚠️ 15. Disclaimer

WORKVITAL is an educational engineering prototype. Sensor readings are intended for demonstration and monitoring purposes only. This project is not a certified medical device and should not replace professional medical equipment or industrial safety systems.

## 📜 16. License

License to be decided.

---

<div align="center">

### WORKVITAL

**Making Industrial Workplaces Safer Through IoT Technology.**

Developed as an Engineering Project.

</div>
