# RTOS-Based Multi-Sensor Sampling with Asynchronous Logger (LPC1768)

A deterministic, real-time embedded monitoring system built on an **ARM Cortex-M3 (`LPC1768`)** microcontroller running **Keil RTX RTOS**. Independent periodic tasks sample **ultrasonic distance (HC-SR04)**, **gas concentration (MQ-2)**, and **temperature (DHT11)** sensors and push readings through an **RTOS message queue** to a **mutex-protected asynchronous LCD logger** — preventing missed samples under load.

- **Course:** Operating Systems & Embedded Systems Design (`23EECC304`, Team 13)
- **Institution:** Department of ECE, KLE Technological University, Hubballi
- **Documents:** [Report (PDF)](./docs/RTOS_Multi_Sensor_Report.pdf) · [Report (DOCX)](./docs/RTOS_Multi_Sensor_Report.docx) · [Presentation (PPTX)](./docs/RTOS_Multi_Sensor_PPT.pptx) · [Poster (PPTX)](./docs/RTOS_Multi_Sensor_Poster.pptx)
- **Demo Video:** [rtos-multi-sensor-demo.mp4](./videos/rtos-multi-sensor-demo.mp4)

---

## System Architecture & Task Flowchart
| RTOS Task Flowchart | Hardware Interfacing Diagram |
| --- | --- |
| ![RTOS Task Flowchart](./images/fig_03.png) | ![LPC1768 Interfacing Diagram](./images/fig_10.png) |

### Key RTOS Design Choices
- **Independent Periodic Sensor Tasks:** Managed by RTOS timers for deterministic sampling at distinct intervals.
- **Message Queue (Asynchronous IPC):** Decouples sensor acquisition from display/logging so slow output updates never block sensor tasks.
- **Mutex Synchronization:** Protects the shared **16×2 LCD** from race conditions and garbled writes across concurrent tasks.

## Peripherals & Pin Mapping
| Peripheral | Specs | LPC1768 Pin(s) |
| --- | --- | --- |
| **LPC1768 MCU** | ARM Cortex-M3, 3.3 V, up to 100 MHz, 12-bit ADC, Keil RTX | Core controller |
| **Ultrasonic Sensor (HC-SR04)** | 5 V, 40 kHz, 2–400 cm range | `TRIG → P0.0`, `ECHO → P0.1` |
| **Gas Sensor (MQ-2 Analog)** | 5 V, Smoke/LPG, 0–3.3 V output | `AD0.0 → P0.23` (12-bit, `0–4095`) |
| **Temperature Sensor (DHT11)** | 3.3–5 V, 0–50 °C, 40-bit digital frame | `DATA → P0.16` |
| **16×2 LCD Display (4-bit mode)** | 5 V, asynchronous status logger | `RS→P3.25`, `RW→P3.26`, `E→P4.28`, `D4–D7→P1.20–P1.23` |

## Memory & Timing Analysis
| Memory Region | Usage |
| --- | --- |
| Code Memory (Flash) | 6,500 bytes |
| RO-Data (Flash) | 276 bytes |
| **Total Flash Used** | **6,776 bytes** |
| RW-Data (RAM) | 40 bytes |
| ZI-Data (Stack + Heap) | 7,704 bytes |
| **Total RAM Used** | **7,744 bytes** |

| RTOS Task | Periodic Delay | Execution Overhead | Total Cycle Time |
| --- | --- | --- | --- |
| Ultrasonic Task | 500 ms (`10 ms × 50`) | ~20 ms + <1 ms LCD | **≈ 521 ms** |
| Gas Task (MQ-2 ADC) | 1,000 ms (`10 ms × 100`) | <1 ms ADC + <1 ms LCD | **≈ 1,002 ms** |
| Temperature Task (DHT11) | 3,000 ms (`10 ms × 300`) | ~25 ms + <1 ms LCD | **≈ 3,026 ms** |

*(Worst-case execution delay ≈ 3,026 ms.)*

## Prototype & Calculations
| Implemented Hardware Prototype | Keil µVision Build & Debug |
| --- | --- |
| ![Hardware Prototype](./images/fig_11.jpg) | ![Keil IDE Build](./images/fig_12.png) |

| Ultrasonic Timing Calculation | ADC Conversion Formula |
| --- | --- |
| ![Ultrasonic Calculation](./images/fig_05.png) | ![ADC Calculation](./images/fig_07.png) |

## Demo Video
[Watch `videos/rtos-multi-sensor-demo.mp4`](./videos/rtos-multi-sensor-demo.mp4)

## Repository Structure
```text
├── docs/
│   ├── RTOS_Multi_Sensor_Report.pdf
│   ├── RTOS_Multi_Sensor_Report.docx
│   ├── RTOS_Multi_Sensor_PPT.pptx
│   └── RTOS_Multi_Sensor_Poster.pptx
├── images/
│   └── ... (flowcharts, pinouts, schematics, calculations & prototype photos)
├── videos/
│   └── rtos-multi-sensor-demo.mp4
└── README.md
```

## Team Members (Team 13, Div C)
| Name | SRN | Roll No |
| --- | --- | --- |
| Nandan Shirur | 01FE23BEC119 | 325 |
| Utkaarsh Gupta | 01FE23BEC121 | 327 |
| Gouri V Kunchanur | 01FE23BEC128 | 334 |
| R Prerana | 01FE23BEC157 | 363 |
