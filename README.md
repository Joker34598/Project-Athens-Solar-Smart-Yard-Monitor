# 🏛️ Project Athens: Solar Smart Yard Monitor

**A 100% solar-powered, weatherproof environmental monitoring station for home gardens.**

![Project Status](https://img.shields.io/badge/Status-Phase%201%3A%20Monitoring-blue)
![Power](https://img.shields.io/badge/Power-Solar%20%2F%20LiIon-green)
![Platform](https://img.shields.io/badge/Platform-Libre%20Computer-orange)

## 📖 Overview

**Project Athens** is a comprehensive engineering initiative designed to solve a common agricultural problem: the lack of precise environmental data for home growers. Rather than relying on guesswork, this system leverages industrial-grade IoT principles to log real-time metrics for high-value produce (Cantaloupe, Peppers) and ornamental plants (Angel Trumpets, Hibiscus) in a harsh Florida climate.

The creation of this system required the synthesis of multiple technical disciplines:

* **Systems Integration:** Successfully bridging 3.3V logic controllers with 5V analog sensors and independent solar power management.
* **Circuit Design & Fabrication:** Engineering a custom, floating copper bus-bar power distribution system to manage voltage stability across 15+ loads.
* **Environmental Hardening:** Designing a rugged IP65 enclosure with thermal management strategies to withstand high heat and humidity.
* **Python Programming:** Developing the software stack to interface with I2C multiplexers, analog-to-digital converters, and cloud logging APIs.

## 🌟 Key Features

* **Multi-Zone Soil Monitoring:** 10x Capacitive moisture sensors tracking varying soil conditions across the yard.
* **Full Weather Station:** Tracks ambient Temperature, Humidity, and Barometric Pressure (Internal & External).
* **Light Analysis:** Measures both Brightness (Lux) and UV Index to ensure optimal sun exposure.
* **Resource Tracking:** Monitors rain events and Rain Barrel water levels (non-contact).
* **Safety:** Internal thermal monitoring to protect the hardware from overheating.

## 🛠️ Hardware Bill of Materials

**Core System:**

* **SBC:** Libre Computer AML-S905X-CC (Le Potato)
* **Power:** Integrated 5W Solar Panel + Battery Bank (5V Micro-USB Output)
* **Enclosure:** Zulkit IP65 Waterproof Junction Box (6.7" x 4.7" x 2.2") with **Clear Cover** (Critical for light sensors).
* **Wiring:** Raspberry Pi Screw Terminal HAT + Custom Copper Bus Bar

**Sensor Network (I2C & Analog):**

* 1x **TCA9548A** I2C Multiplexer (The "Hub")
* 3x **ADS1115** Analog-to-Digital Converters (For soil sensors)
* 10x **Capacitive Soil Moisture Sensors** (Corrosion-resistant)
* 2x **BME280** (Temp/Hum/Press)
* 1x **BH1750** (Lux)
* 1x **LTR390** (UV)
* 1x **Rain Sensor Module**
* 1x **Non-Contact Liquid Level Sensor** (XKC-Y25-NPN)
* 1x **TDS Water Quality Sensor**

## 🔌 Wiring Architecture

The system uses a "Hub and Spoke" topology centered around the **TCA9548A Multiplexer**.

### Power Distribution

* **3.3V Rail:** Powers all logic chips, Multiplexer, and Sensors.
* **5V Rail:** Powers only the Non-Contact Level Sensor.
* **Bus Bar:** A custom solid-copper floating rail (using twisted/tinned wire) is used for robust power distribution inside the enclosure.

### Pinout Summary

| Component | Connection Type | Assignment |
| :--- | :--- | :--- |
| **TCA9548A** | I2C | SDA (Pin 3) / SCL (Pin 5) |
| **Level Sensor** | Digital GPIO | GPIO 17 (Pin 11) |
| **ADS1115 \#1** | I2C (Mux Port 4) | Soil Zones 1-4 |
| **ADS1115 \#2** | I2C (Mux Port 5) | Soil Zones 5-8 |
| **ADS1115 \#3** | I2C (Mux Port 6) | Soil 9-10 + Rain + TDS |

*See `/docs/wiring/master_diagram.mmd` for the complete schematic.*

## 🚀 Installation & Setup

1.  **Hardware Assembly:** Secure the HAT to the Libre Computer and mount inside the Zulkit box using M2.5 standoffs.
2.  **Light Sensor Placement:** Mount the BH1750 and LTR390 sensors at the **top of the internal stack**, facing upwards through the clear enclosure lid.
3.  **Sensor Waterproofing:** Apply acrylic conformal coating to all exposed sensor PCBs before deployment.
4.  **Software:**
    * Install Armbian or Debian on the Libre Computer.
    * Enable I2C overlays (`sudo ldto enable i2c-ao`).
    * Clone this repo: `git clone https://github.com/YOUR_USERNAME/Project-Athens.git`
    * Run setup script: `bash setup.sh`

## 🔮 Future Roadmap (Phase 2)

* Add 4-Channel Relay Module.
* Install 4x Mini Submersible Pumps (5V) in the Rain Barrel.
* Automate watering based on soil moisture thresholds.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
