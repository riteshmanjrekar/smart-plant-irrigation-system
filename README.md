# 🌱 Smart Plant Irrigation System

An IoT-based automated plant irrigation system that monitors soil moisture in real time and automatically activates a water pump when the soil is dry — controllable and monitorable remotely via the Blynk mobile app.

---

## 📌 Overview

Manual watering of plants is often inconsistent and leads to either overwatering or underwatering. This project solves that problem by automating irrigation using a soil moisture sensor and ESP8266 Wi-Fi module, with remote monitoring through the Blynk IoT platform.

---

## ⚙️ Features

- Real-time soil moisture monitoring
- Automatic water pump activation when soil is dry
- Remote monitoring via Blynk mobile app (iOS & Android)
- Wi-Fi enabled using ESP8266
- Low-cost and energy-efficient design
- Suitable for home gardens, potted plants, and small-scale farming

---

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP8266 (NodeMCU) | Wi-Fi microcontroller |
| Soil Moisture Sensor | Detects moisture level in soil |
| Mini Water Pump | Irrigates plant when soil is dry |
| Relay Module | Controls water pump switching |
| Power Supply (5V) | Powers the circuit |
| Jumper Wires | Circuit connections |
| Breadboard | Prototyping |

---

## 📱 Software & Platform

- **Arduino IDE** — Firmware development
- **Blynk IoT Platform** — Remote monitoring dashboard
- **Embedded C/C++** — Programming language

---

## 🔄 How It Works

```
Soil Moisture Sensor → ESP8266 reads analog value
        ↓
  Is soil dry? (value below threshold)
        ↓
      YES → Relay triggers → Water Pump ON
        ↓
  Moisture level restored
        ↓
  Water Pump OFF
        ↓
  Data sent to Blynk App in real time
```

---

## 📊 System Architecture

```
[Soil Moisture Sensor]
         |
         ▼
   [ESP8266 NodeMCU]  ←→  [Blynk Cloud]  ←→  [Mobile App]
         |
         ▼
   [Relay Module]
         |
         ▼
   [Water Pump]
```

---

## 💻 Code Structure

```
smart-plant-irrigation/
│
├── src/
│   └── irrigation.ino       # Main Arduino sketch
│
├── circuit/
│   └── circuit_diagram.png  # Circuit diagram (coming soon)
│
├── docs/
│   └── blynk_setup.md       # Blynk app setup guide
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Arduino IDE installed
- Blynk library installed in Arduino IDE
- ESP8266 board package installed
- Blynk mobile app (iOS / Android)

### Installation

1. **Clone this repository**
```bash
git clone https://github.com/riteshmanjrekar/smart-plant-irrigation.git
cd smart-plant-irrigation
```

2. **Configure Blynk credentials**

Open `src/irrigation.ino` and update:
```cpp
char auth[] = "YOUR_BLYNK_AUTH_TOKEN";
char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";
```

3. **Set moisture threshold**
```cpp
int threshold = 500; // Adjust based on your sensor calibration
```

4. **Upload to ESP8266**
- Select board: `NodeMCU 1.0 (ESP-12E Module)`
- Select correct COM port
- Click Upload

5. **Set up Blynk App**
- Create new project in Blynk app
- Add a Value Display widget → connect to Virtual Pin V1 (moisture value)
- Run the project

---

## 📐 Circuit Connections

| ESP8266 Pin | Connected To |
|---|---|
| A0 | Soil Moisture Sensor (AO) |
| D1 | Relay Module (IN) |
| 3.3V | Sensor VCC |
| GND | Common Ground |

> Circuit diagram will be added soon.

---

## 🔧 Calibration

The soil moisture sensor returns analog values:
- **Dry soil** → Higher value (around 800–1023)
- **Wet soil** → Lower value (around 200–400)

Adjust the `threshold` value in code based on your sensor and soil type.

---

## 📈 Future Improvements

- [ ] Add DHT11/DHT22 for temperature & humidity monitoring
- [ ] Multiple zone irrigation support
- [ ] Scheduled watering via Blynk timer
- [ ] SMS/push notification alerts
- [ ] Solar-powered version for outdoor use
- [ ] Data logging and moisture trend graphs

---

## 🎓 Learning Outcomes

- ESP8266 Wi-Fi programming
- Analog sensor interfacing
- Relay and actuator control
- IoT cloud integration with Blynk
- Real-world automation system design

---

## 👤 Author

**Ritesh Manjrekar**
- GitHub: [@riteshmanjrekar(https://github.com/riteshmanjrekar)
- LinkedIn: (www.linkedin.com/in/ritesh-manjrekar-397007417)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Built as part of my embedded systems and IoT learning journey. Feedback and contributions are welcome.
