# 🚦 Smart Traffic Light Control System
<p align="center">
  <img src="https://img.shields.io/badge/Microcontroller-ATmega32-blue?style=for-the-badge&logo=microchip" />
  <img src="https://img.shields.io/badge/Language-Embedded%20C-red?style=for-the-badge&logo=c" />
  <img src="https://img.shields.io/badge/Simulation-Proteus-green?style=for-the-badge" />
</p>

---

## 📝 Overview
This project is a sophisticated **4-way Traffic Management System**. It's not just about LEDs; it integrates environmental intelligence and hardware optimization to create a reliable urban solution.

### ✨ Key Visual Features
* **Real-time Monitoring:** Temperature & Humidity displayed via DHT11.
* **Optimized Wiring:** Using **I2C** and **BCD Decoders** for a clean circuit.
* **Safety First:** Dynamic alerts on LCD based on weather conditions.

---

## 🛠️ System Architecture

### 🏗️ Hardware Connections
| Component | Interface | Description |
| :--- | :---: | :--- |
| **7-Segment** | BCD (7447) | Saves 6 pins per display |
| **LCD 16x2** | I2C (PCF8574) | Uses only 2 pins (SDA/SCL) |
| **DHT11** | Digital Pin | High precision climate sensing |

### 📟 Logic Flow
```mermaid
graph TD
    A[Start System] --> B{Read DHT11}
    B --> C[Update LCD Screen]
    C --> D[Run Traffic Cycle]
    D --> E[Check Timer]
    E -->|Counting| D
    E -->|Done| B
