# Smart Inventory Counting System (SICS)

An industrial-grade, weight-based automated inventory counting and management system designed for high-accuracy small-part counting, real-time stock tracking, and automated reporting.

---

## 📌 Overview

Manual counting of small mechanical and electronic components in manufacturing and warehouse environments is time-consuming and prone to human error. **SICS** solves this by integrating precision load cells, custom-designed PCBs, deterministic bare-metal C firmware, and a high-level touchscreen HMI into a standalone, cost-optimized hardware unit.

### Key Features
* **High-Precision Counting:** Real-time weight acquisition using 1 kg and 5 kg load cells (YZC-131) paired with 24-bit HX711 ADCs and digital noise filtering.
* **Custom Hardware (Rev 1.0 → Rev 2.0):** Evolved from a modular prototype (Rev 1.0) into a single-board, commercial-ready PCB (Rev 2.0) optimized for SMT mass production.
* **Deterministic Firmware:** Low-level bare-metal C firmware ensuring fast sampling, stable serial framing, and minimal memory footprint.
* **Standalone HMI & Local Storage:** Touchscreen interface with local SQLite database, microSD CSV logging, automated PDF/CSV report generation, and cloud/server synchronization.
<img width="885" height="726" alt="Screenshot 2026-09-06 114540" src="https://github.com/user-attachments/assets/559f232d-c1b6-4332-b349-706b025d22b9" />


---

## 🏗️ System Architecture & Hardware Revisions

### Revision 1.0 (Functional Prototype)
* **Architecture:** Raspberry Pi 4 (High-level UI & Database) + Arduino Nano (Sensor Acquisition) via UART.
* **Enclosure:** Custom 2 mm SUS304 stainless steel housing with EMI/RFI grounding considerations and 7-inch touchscreen LCD.
* **Power:** Dual-cell Li-ion battery pack with 5V Type-C UPS module and voltage-divider battery level sensing.
<img width="752" height="632" alt="REV1 0" src="https://github.com/user-attachments/assets/a2daa4b3-451c-4908-8d4f-c8e0d5c5b5db" />


### Revision 2.0 (Commercial-Grade Board — *In Development*)
* **Architecture:** Consolidated onto a single custom PCB centered around **ESP32-S3-WROOM-1** (and STM32F103C8Tx coprocessing) to significantly reduce BOM cost for commercial deployment.
* **PCB Design (KiCad):**
  * Isolated analog and digital ground planes (`AGND` / `DGND`) to minimize switching ripple on HX711 sensor lines.
  * Integrated battery charging and power management (`MCP73871`, `DW01A`, `MT3608`, `TLV62569`).
  * Onboard microSD card slot for offline CSV data logging and direct touchscreen interface (`J5`).
  * Designed for DFM (Design for Manufacturing) with complete **Gerber, BOM, and CPL** packages for JLCPCB SMT assembly.
  <img width="1656" height="872" alt="SICS_PCB" src="https://github.com/user-attachments/assets/ec1d2ff7-9684-4589-aa07-7a04907928c2" />
  <img width="1231" height="862" alt="image" src="https://github.com/user-attachments/assets/6d9d68ba-68b3-4e9e-826c-dc01f43b284c" />



---

## 🛠️ Tech Stack

* **Hardware & PCB Design:** KiCad, EasyEDA, JLCPCB SMT Assembly (LCSC Components)
* **Embedded Firmware:** Bare-Metal C, STM32 / ESP32-S3, UART (9-byte custom serial framing),GPIO, Timers/Interrupts
* **High-Level Software:** Python 3.13, SQLite, Nuitka (Standalone Executable Compilation)
* **Mechanical & Enclosure:** SolidWorks, 3D Printing (Bambu Lab), Sheet Metal Fabrication (SUS304)

---

## 📂 Repository Structure

```text
SICS/
├── hardware/               # KiCad schematics, PCB layouts, and fabrication files (Gerber, BOM, CPL)
│   ├── rev1_prototype/     # Rev 1.0 EasyEDA/KiCad files
│   └── rev2_commercial/    # Rev 2.0 ESP32-S3 commercial board files
├── firmware/               # Bare-metal C source code for STM32 / ESP32-S3
│   ├── src/                # Main loop, HX711 driver, digital filter, UART framing
│   └── inc/                # Register definitions and header files
├── software/               # High-level Python HMI, SQLite database handler, and report generator
└── docs/                   # System block diagrams, wiring schematics, and test results
