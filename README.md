# W-GM Counter
**By AdNovea® © 2018**

> **Low-cost DIY Wi-Fi Geiger-Müller Counter** designed for continuous radioactivity monitoring and seamless integration with the **A-GM Ecosystem**.

![W-GM Counter device](images/W-GM_02.jpg)

---

## Overview & Ecosystem

The **W-GM Counter** is an affordable, battery-powered DIY Geiger-Müller counter built around an **ESP32 (Heltec WiFi Kit 32)** module. It measures ambient **beta, gamma, and X-ray radiation** and streams data wirelessly over Wi-Fi.

It is part of the broader **A-GM Project**, an open-source ecosystem designed for long-term, continuous radioactivity monitoring. The system pairs an open-source web application running on a local SOHO server (such as a QNAP NAS) with compatible hardware counters, including the **W-GM Counter**, **C-GM Counter**, **GQ Electronics GMC-320**, or other custom DIY Geiger-Müller counters.

> **Disclaimer:** *This project has been developed and is provided "AS IS" by AdNovea®.*

### Related Projects in the A-GM Ecosystem

| Project | Description | Link |
| :--- | :--- | :--- |
| **A-GM Manager** | Open-source web application for long-term monitoring, alerting, and local server storage of Beta/Gamma radiation data. | [SourceForge](https://sourceforge.net/projects/a-gm-manager/ "A-GM Manager SourceForge") |
| **C-GM Counter** | Connected (Ethernet/USB) Geiger-Müller hardware and firmware compatible with A-GM Manager. | [SourceForge](https://sourceforge.net/projects/c-gm-counter/ "C-GM Counter SourceForge") |
| **W-GM Counter** | Wi-Fi, battery-powered Geiger-Müller hardware and firmware compatible with A-GM Manager *(this repository)*. | [SourceForge](https://sourceforge.net/projects/w-gm-counter/ "W-GM Counter SourceForge") |

---

## Device Specifications (Preliminary)

### Radiation & Sensor Capabilities
* **Detected Radiation:** Beta, Gamma, and X-ray
* **Supported GM Tubes:** STS-5 (CTC-5) / SBM-20 *(400V operating voltage)*
* **Measurement Range:** Up to `65,535 CPM` / `425 µSv/h` *(theoretical maximum)*
* **Calibration:** Adjustable GM tube conversion factor (`CPM` to `µSv/h`) and internal High-Voltage (HV) voltmeter calibration *(via USB or A-GM Manager)*

### Display & Alerts
* **On-Screen Metrics:**
  * Current radiation level in `CPM` and `µSv/h`
  * Average and Maximum `µSv/h` since startup
  * Elapsed time since startup
  * 1-minute radiation history graph & real-time level bar graph
* **Visual & Audio Alerts:**
  * Audible buzzer click for every detected beta/gamma radiation pulse *(can be toggled On/Off)*
  * User-defined `CPM` alarm threshold with on-screen LCD warning messages and audible alarm
* **Interface Language:** English only

### Connectivity & Configuration
* **Control Interfaces:** Built-in device menu, USB serial console *(e.g., Termite)*, or Wi-Fi web interface
* **Networking:** Wi-Fi `802.11 b/g/n` with automatic IP assignment via `DHCP`
* **A-GM Manager Integration:** Connects directly to your local A-GM server for data logging and historical graphing
* **Configurable Parameters:**
  * GM tube conversion factor & HV voltmeter calibration
  * CPM alarm threshold & Buzzer state (On/Off)
  * Display screen timeout
  * Network enable/disable & A-GM server IP configuration *(via USB or A-GM Manager)*
* **Memory:** All user settings are permanently stored in non-volatile **EEPROM**

### Physical & Power Specifications

| Parameter | Specification |
| :--- | :--- |
| **Dimensions** | `100 mm (W) × 60 mm (H) × 25 mm (D)` |
| **Net Weight** | `~95 g` *(including battery)* |
| **Battery** | `3.7V LiPo` battery with integrated charging circuit |
| **External Power** | `5V DC` power pack (`~2W`) via USB |
| **Ports** | Wi-Fi `802.11 b/g/n` & Micro-USB |

---

## Hardware & Build Guide

Complete assembly instructions, wiring details, and operating guidelines are documented in the **`W-GM.pdf`** manual included in this repository.

![W-GM Counter schematics](hardware/W-GM_00.png)

![W-GM Counter assembly](images/W-GM_04.jpg)

![W-GM Counter OLED display](images/W-GM_05.jpg)

---

## Repository Files

* **`W-GM.pdf`** — Complete user manual, schematics, and step-by-step building instructions.
* **`WGM_1.x.bin`** — Pre-compiled firmware binary for the **ESP32 (Heltec WiFi Kit 32)** module.

---

## Release History

* **v1.1.0** *(2018-12-02)* — Official release for ESP32.
* **v1.0.0** *(2018-10-20)* — Initial pre-release for ESP32.
