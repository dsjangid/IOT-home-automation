# 🚀 AeroSmart - ESP32 IoT Home Automation System

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-IoT-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/MQTT-Real--Time-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Arduino-C++-00979D?style=for-the-badge&logo=arduino">
  <img src="https://img.shields.io/badge/JavaScript-Dashboard-F7DF1E?style=for-the-badge&logo=javascript">
  <img src="https://img.shields.io/badge/Python-Simulator-3776AB?style=for-the-badge&logo=python">
</p>

AeroSmart is a complete **IoT Home Automation System** built using **ESP32**, **MQTT**, **Arduino**, **JavaScript**, and **Python**. It provides real-time remote appliance control through a modern responsive dashboard while supporting both physical hardware and virtual simulation using **Wokwi**.

Designed as a modular, scalable, and beginner-friendly IoT project for learning embedded systems, MQTT communication, and web-based device control.

---

# 📸 Project Preview

> Replace these with your screenshots.

| Dashboard | Wokwi Circuit |
|-----------|---------------|
| ![](screenshots/dashboard.png) | ![](screenshots/wokwi.png) |

| Mobile View | Architecture |
|-------------|--------------|
| ![](screenshots/mobile.png) | ![](screenshots/architecture.png) |

---

# ✨ Features

- ESP32-based Home Automation
- MQTT Communication Protocol
- Real-Time Device Control
- Dynamic Relay Configuration
- Responsive Mobile Dashboard
- Glassmorphism UI
- Automatic Device Discovery
- Live Device Status Monitoring
- Activity Logs
- Python Device Simulator
- Hardware-Free Testing
- Wokwi Simulation Support
- Easy Configuration
- Modular Architecture

---

# 🛠 Tech Stack

### Embedded

- ESP32
- Arduino IDE
- C++

### Communication

- MQTT
- HiveMQ Public Broker

### Frontend

- HTML5
- CSS3
- JavaScript
- MQTT.js

### Simulation

- Wokwi
- Python

---

# 🏗 System Architecture

```
               Mobile Dashboard
          (HTML • CSS • JavaScript)
                     │
                     │ MQTT over WebSockets
                     ▼
              HiveMQ MQTT Broker
                     │
                     │ MQTT
                     ▼
                  ESP32 Board
                     │
              GPIO Control Pins
                     ▼
               Relay Modules
                     │
                     ▼
              Home Appliances
```

---

# 📁 Project Structure

```
AeroSmart-IoT-Home-Automation
│
├── dashboard
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── esp32_firmware
│   ├── esp32_firmware.ino
│   ├── config.h
│   ├── diagram.json
│   └── libraries.txt
│
├── simulator
│   └── mock_esp32.py
│
├── screenshots
│
└── README.md
```

---

# ⚡ Hardware Used

- ESP32 DevKit V1
- Relay Module
- LEDs
- Resistors
- WiFi Network

---

# 🔌 GPIO Connections

| Appliance | GPIO |
|-----------|------|
| Living Room Light | GPIO 12 |
| Ceiling Fan | GPIO 13 |
| Bedroom AC | GPIO 14 |
| Status LED | GPIO 2 |

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/yourusername/AeroSmart-IoT-Home-Automation.git
```

---

## ESP32 Firmware

Open

```
esp32_firmware.ino
```

Install libraries

- PubSubClient
- ArduinoJson

Update WiFi credentials inside

```
config.h
```

Upload the code to ESP32.

---

## Dashboard

Simply open

```
index.html
```

Configure

- MQTT Broker
- Topic
- Username (optional)
- Password (optional)

The dashboard will automatically discover available relay channels.

---

## Python Simulator

Run

```bash
python mock_esp32.py
```

The simulator publishes:

- Device Status
- Relay Configuration
- Relay States

and responds to dashboard commands exactly like a real ESP32.

---

## Wokwi Simulation

The project supports complete browser simulation.

1. Open Wokwi
2. Import

- diagram.json
- config.h
- libraries.txt
- esp32_firmware.ino

3. Start Simulation

No hardware required.

---

# 📡 MQTT Topics

## Status

```
home/aerosmart_meydivyansh/status
```

## Configuration

```
home/aerosmart_meydivyansh/config
```

## Control

```
home/aerosmart_meydivyansh/control/<relay_id>
```

## Relay State

```
home/aerosmart_meydivyansh/status/<relay_id>/state
```

---

# 🎯 Future Improvements

- Voice Assistant Integration
- Home Assistant Support
- OTA Firmware Updates
- Firebase Backend
- User Authentication
- Room-Based Organization
- Scheduling
- Energy Monitoring
- Power Consumption Analytics
- Temperature & Humidity Sensors
- Mobile Application
- Dark & Light Themes

---

# 📚 What I Learned

During this project I gained hands-on experience with:

- Embedded Systems Programming
- ESP32 Development
- MQTT Protocol
- Real-Time Communication
- IoT Architecture
- Web Dashboard Development
- JavaScript MQTT Clients
- Hardware Simulation
- Python Automation
- Project Documentation

---

# 🤝 Contributing

Contributions, suggestions, and improvements are always welcome.

Feel free to fork this repository and create a pull request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Divyansh Jangid**

Electronics & Communication Engineering Student

Interested in

- Embedded Systems
- IoT
- Automotive Electronics
- Firmware Development

⭐ If you found this project useful, consider giving it a star!
