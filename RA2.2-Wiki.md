# Liquid Tank Level Monitoring – Combinational Logic (Ladder)
**Course:** Automation and Process Control | **Student:** Giovanni Andrea Raffa Fiorello  
**Date:** April 2026 | **University:** Universidad de La Sabana

---

## Table of Contents
1. [Problem Statement](#1-problem-statement)
2. [System Description](#2-system-description)
3. [Truth Table and Logic Design](#3-truth-table-and-logic-design)
4. [Ladder Design in CODESYS](#4-ladder-design-in-codesys)
5. [HMI Design in CODESYS](#5-hmi-design-in-codesys)
6. [Simulation and Validation in CODESYS](#6-simulation-and-validation-in-codesys)
7. [Hardware Circuit Schematic](#7-hardware-circuit-schematic)
8. [OpenPLC Implementation](#8-openplc-implementation)
9. [Hardware Validation](#9-hardware-validation)
10. [Conclusions](#10-conclusions)
11. [References](#11-references)

---

## 1. Problem Statement

How can industrial automation be utilized to monitor the levels of a chemical liquid tank, thereby reducing energy consumption and liquid waste?

In the chemical industry, manual monitoring of tank levels is costly, imprecise, and prone to human error. Automation through Ladder logic implemented on a PLC allows real-time detection of the tank's state (empty, low level, correct level, overflow, or sensor fault), activating the corresponding alert signals without continuous human intervention.

---

## 2. System Description

The system monitors the level of a chemical liquid tank using three binary sensors and five light indicators. The sensors are physically positioned at different heights of the tank, which imposes a physical constraint: if the upper sensor detects liquid, the lower ones must also detect it. Any combination that violates this physical constraint is considered a sensor error.

**Inputs (Sensors):**
| Variable | Description |
|----------|-------------|
| B1 | Minimum fill level sensor (bottom) |
| B2 | Correct level sensor (middle) |
| B3 | Overflow sensor (top) |

**Outputs (Indicators):**
| Variable | Description |
|----------|-------------|
| H1 | Fill level correct |
| H2 | Fill level too low |
| H3 | Fill level too high |
| H4 | Tank empty |
| H5 | Error – faulty sensor signal |

> ⚠️ **Note:** If a signal combination is physically impossible due to a faulty sensor, H5 is activated. The case where all three sensors read 0 (tank empty) is **not** considered an error.

---

## 3. Truth Table and Logic Design

### Truth Table
| B3 | B2 | B1 | State | H1 | H2 | H3 | H4 | H5 |
|----|----|----|-------|----|----|----|----|-----|
| 0 | 0 | 0 | Tank empty | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | Level too low | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | Level correct | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | Overflow | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |

Of the 8 possible combinations with 3 bits, only 4 are physically valid. The other 4 indicate sensor failure and activate H5.

### Boolean Equations
* **H4** = /B3 · /B2 · /B1 → Tank empty: no sensor active
* **H2** = /B3 · /B2 · B1 → Only bottom sensor active
* **H1** = /B3 · B2 · B1 → Bottom and middle sensors active
* **H3** = B3 · B2 · B1 → All three sensors active
* **H5** = (B3·/B2) + (B2·/B1) + (B3·/B1) → Physically impossible combination

---

## 4. Ladder Design in CODESYS

The Ladder program was developed in CODESYS using global variables declared in the GVL (Global Variable List). Five networks (rungs) were implemented, one for each system output.

**Global variables (GVL):**
```pascal
VAR_GLOBAL
    B1 : BOOL; (* Minimum fill level sensor - bottom *)
    B2 : BOOL; (* Correct level sensor - middle *)
    B3 : BOOL; (* Overflow sensor - top *)
    H1 : BOOL; (* Level correct *)
    H2 : BOOL; (* Level too low *)
    H3 : BOOL; (* Level too high *)
    H4 : BOOL; (* Tank empty *)
    H5 : BOOL; (* Error - faulty sensor *)
END_VAR
```

**Rung description:**

| Rung | Logic | Output |
|------|-------|--------|
| 1 | /B1 · /B2 · /B3 | H4 – Tank empty |
| 2 | B1 · /B2 · /B3 | H2 – Level too low |
| 3 | B1 · B2 · /B3 | H1 – Level correct |
| 4 | B1 · B2 · B3 | H3 – Overflow |
| 5 | (B3·/B2) + (B2·/B1) + (B3·/B1) | H5 – Error |

>  **<img width="773" height="615" alt="image" src="https://github.com/user-attachments/assets/373717a5-9465-412d-a7d4-d60c59f35a9a" />**
>  **<img width="832" height="358" alt="image" src="https://github.com/user-attachments/assets/21eed340-4c49-45f9-a05a-1db5ca96c8ee" />**
>  **<img width="560" height="223" alt="image" src="https://github.com/user-attachments/assets/bbfd36ca-8606-4354-9189-709416f63a80" />**

---

## 5. HMI Design in CODESYS

The HMI was designed in CODESYS Visualization and includes the following elements:

- **3 interactive switches** linked to variables B1, B2 and B3, allowing simulation of sensor states during simulation
- **5 indicator lamps** linked to H1, H2, H3, H4 and H5, with differentiated colors for each state
- **Descriptive text labels** for each element

**Lamp colors:**
| Lamp | Color | State |
|------|-------|-------|
| H1 | Green | Level correct |
| H2 | Yellow | Level too low |
| H3 | Red | Overflow |
| H4 | Gray | Tank empty |
| H5 | Red | Sensor error |

> **<img width="698" height="390" alt="image" src="https://github.com/user-attachments/assets/b7818a99-87d0-4ef2-89c8-d23ad4346221" />**

> **<img width="661" height="399" alt="image" src="https://github.com/user-attachments/assets/8336bafa-977e-4926-a392-f90c09bffca0" />**

---

## 6. Simulation and Validation in CODESYS

The simulation was performed using the virtual simulator **CODESYS Control Win V3**, without the need for physical hardware. All 8 possible sensor combinations were tested:

| Test | B3 | B2 | B1 | Expected result | Obtained result |
|------|----|----|----|--------------------|----------------|
| 1 | 0 | 0 | 0 | H4 = TRUE | ✅ Correct |
| 2 | 0 | 0 | 1 | H2 = TRUE | ✅ Correct |
| 3 | 0 | 1 | 1 | H1 = TRUE | ✅ Correct |
| 4 | 1 | 1 | 1 | H3 = TRUE | ✅ Correct |
| 5 | 0 | 1 | 0 | H5 = TRUE | ✅ Correct |
| 6 | 1 | 0 | 0 | H5 = TRUE | ✅ Correct |
| 7 | 1 | 1 | 0 | H5 = TRUE | ✅ Correct |
| 8 | 1 | 0 | 1 | H5 = TRUE | ✅ Correct |

> **<img width="631" height="352" alt="image" src="https://github.com/user-attachments/assets/01392bd1-e013-430c-8b28-c16c421b12fb" />**
> **<img width="615" height="345" alt="image" src="https://github.com/user-attachments/assets/6ea6114e-0b88-4a6a-a4ec-80286715d0ad" />**

---

## 7. Hardware Circuit Schematic

The circuit was assembled on a 400-point breadboard connected to a compatible Arduino UNO R3 (CH340 chipset). The pushbuttons simulate the tank sensors and the LEDs simulate the light indicators.

**Pin mapping:**

| Variable | Type | Arduino Pin | OpenPLC Address |
|----------|------|-------------|-----------------|
| B1 | Input (pushbutton) | Pin 2 | %IX0.0 |
| B2 | Input (pushbutton) | Pin 3 | %IX0.1 |
| B3 | Input (pushbutton) | Pin 4 | %IX0.2 |
| H1 | Output (green LED) | Pin 8 | %QX0.0 |
| H2 | Output (yellow LED) | Pin 9 | %QX0.1 |
| H3 | Output (red LED) | Pin 10 | %QX0.2 |
| H4 | Output (white LED) | Pin 11 | %QX0.3 |
| H5 | Output (red LED) | Pin 12 | %QX0.4 |

**Components used:**
| Component | Quantity | Function |
|-----------|----------|---------|
| Arduino UNO R3 (compatible CH340) | 1 | OpenPLC runtime execution |
| Pushbuttons | 3 | Simulate sensors B1, B2, B3 |
| LEDs (red, green, yellow, white) | 5 | Indicators H1 to H5 |
| 220Ω resistors | 5 | Current limiting for LEDs |
| 10kΩ resistors | 3 | Pull-down for inputs |
| 400-point breadboard | 1 | Circuit assembly |
| Male-to-male jumper wires | 20 | Connections |
| USB type A-B cable | 1 | Programming and power supply |

> **![WhatsApp Image 2026-04-09 at 20 27 57](https://github.com/user-attachments/assets/f291647e-7fab-49e4-8953-bd758a0ef1dc)**
> **![WhatsApp Image 2026-04-09 at 20 27 58](https://github.com/user-attachments/assets/6c1ed77d-3bdd-4911-ae44-888bc0f55f8f)**
> **![WhatsApp Image 2026-04-09 at 20 27 58 (1)](https://github.com/user-attachments/assets/b8f095d4-4834-427c-9b75-75af19a1ff3e)**



---

## 8. OpenPLC Implementation

The Ladder program was replicated in **OpenPLC Editor v4** and compiled for the **Arduino UNO R3** board. The generated firmware was uploaded directly to the Arduino via serial port COM3.

**Variables declared in OpenPLC:**

| Variable | Class | Type | Address |
|----------|-------|------|---------|
| B1 | Input | BOOL | %IX0.0 |
| B2 | Input | BOOL | %IX0.1 |
| B3 | Input | BOOL | %IX0.2 |
| H1 | Output | BOOL | %QX0.0 |
| H2 | Output | BOOL | %QX0.1 |
| H3 | Output | BOOL | %QX0.2 |
| H4 | Output | BOOL | %QX0.3 |
| H5 | Output | BOOL | %QX0.4 |

**Upload process:**
1. The Ladder was designed in OpenPLC Editor replicating the CODESYS logic
2. **Arduino UNO** was selected as the target device
3. Port **COM3** was selected
4. Successfully compiled and uploaded — the sketch uses only 2468 bytes (7%) of the Arduino's memory

> **<img width="1057" height="332" alt="image" src="https://github.com/user-attachments/assets/faa79bc1-8b86-4cf3-a6fe-6d58e00cab34" />**

> **<img width="1260" height="386" alt="image" src="https://github.com/user-attachments/assets/1543e957-69a4-4c66-95fb-c4401627116e" />**

> **<img width="1248" height="374" alt="image" src="https://github.com/user-attachments/assets/cf33779a-c9ce-44d6-a90b-e299423f4fe3" />**

> **<img width="1248" height="321" alt="image" src="https://github.com/user-attachments/assets/dba6ce2f-1978-4338-8ee4-a6661d06a292" />**

---

## 9. Hardware Validation

With the firmware loaded on the Arduino, the 4 valid combinations were tested by pressing the physical pushbuttons:

| Test | Active pushbuttons | LED on | Result |
|------|-------------------|--------|--------|
| Tank empty | None | H4 | ✅ Correct |
| Level too low | B1 | H2 | ✅ Correct |
| Level correct | B1 + B2 | H1 | ✅ Correct |
| Overflow | B1 + B2 + B3 | H3 | ✅ Correct |

> 🎥 **[RA2.2 Tanque Ladder](https://youtu.be/-0VYJbcyack)**

---

## 10. Conclusions

- Combinational Ladder logic enables clear and efficient implementation of industrial tank level monitoring, directly translating Boolean equations into contact and coil networks.

- CODESYS proved to be a powerful tool for PLC program design and simulation, allowing verification of the logic's correct operation before implementing it on real hardware.

- OpenPLC enabled validation of the solution on real hardware with an Arduino UNO, demonstrating that open-source tools are a viable and cost-effective alternative to traditional industrial PLCs.

- Sensor error detection through the H5 signal is a practical example of how automation systems can include safety and diagnostic mechanisms, improving process reliability.

- The project successfully integrated the complete development cycle: logic design → simulation → hardware implementation → validation.

---

## 11. References

[1] OpenPLC Project, "OpenPLC Runtime," *openplcproject.com*, 2024. [Online]. Available: https://openplcproject.com

[2] CODESYS GmbH, "CODESYS Development System," *codesys.com*, 2024. [Online]. Available: https://www.codesys.com

[3] Arduino, "Arduino UNO Rev3 Datasheet," *arduino.cc*, 2024. [Online]. Available: https://store.arduino.cc/products/arduino-uno-rev3

[4] K. Stouffer, J. Falco, and K. Scarfone, "Guide to Industrial Control Systems (ICS) Security," *NIST Special Publication 800-82*, National Institute of Standards and Technology, 2023. [Online]. Available: https://doi.org/10.6028/NIST.SP.800-82r3

[5] M. P. Groover, *Automation, Production Systems, and Computer-Integrated Manufacturing*, 4th ed. Pearson, 2022.

---

> **AI Usage Disclosure:** During the development of this project, AI assistance was used as a support tool for documentation structuring, troubleshooting, and technical guidance.