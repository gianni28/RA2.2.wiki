# Liquid Tank Level Monitoring – Combinational Logic (Ladder)
**Course:** Industrial Automation | **Student:** [Tu nombre]  
**Date:** April 2026 | **University:** Universidad de La Sabana

---

## Table of Contents
1. [Problem Statement](#1-problem-statement)
2. [System Description](#2-system-description)
3. [Truth Table & Logic Design](#3-truth-table--logic-design)
4. [Ladder Logic Design (CODESYS)](#4-ladder-logic-design-codesys)
5. [HMI Design (CODESYS)](#5-hmi-design-codesys)
6. [CODESYS Simulation & Validation](#6-codesys-simulation--validation)
7. [Hardware Circuit Schematic](#7-hardware-circuit-schematic)
8. [OpenPLC Implementation](#8-openplc-implementation)
9. [Hardware Validation](#9-hardware-validation)
10. [Conclusions](#10-conclusions)
11. [References](#11-references)

---

## 1. Problem Statement
How can industrial automation be utilized to automate the monitoring of chemical liquid tank levels, thereby reducing both energy consumption and liquid waste?

---

## 2. System Description
The system monitors the level of a chemical liquid tank using three binary sensors and five indicator lights.

**Inputs (Sensors):**
| Variable | Description |
|----------|-------------|
| B1 | Tank empty sensor (bottom) |
| B2 | Minimum fill level sensor (middle) |
| B3 | Overflow sensor (top) |

**Outputs (Indicators):**
| Variable | Description |
|----------|-------------|
| H1 | Fill level correct |
| H2 | Fill level too low |
| H3 | Fill level too high |
| H4 | Tank empty |
| H5 | Error – faulty sensor signal |

> ⚠️ **Note:** If a signal combination is physically impossible due to a faulty sensor, H5 turns ON. The case where all three sensors read 0 (tank empty) is **not** considered an error.

---

## 3. Truth Table & Logic Design

### Truth Table
| B3 | B2 | B1 | State | H1 | H2 | H3 | H4 | H5 |
|----|----|----|-------|----|----|----|----|-----|
| 0 | 0 | 0 | Tank empty | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | Fill too low | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | Fill correct | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | Overflow | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | ❌ Impossible | 0 | 0 | 0 | 0 | 1 |

### Boolean Equations
H4 = /B3 · /B2 · /B1
H2 = /B3 · /B2 · B1
H1 = /B3 · B2 · B1
H3 = B3 · B2 · B1
H5 = (B3·/B2) + (B2·/B1) + (B3·/B1)

---

## 4. Ladder Logic Design (CODESYS)
> 🔧 *Section in progress – screenshots will be added after CODESYS implementation.*

---

## 5. HMI Design (CODESYS)
> 🔧 *Section in progress – HMI screenshots will be added after implementation.*

---

## 6. CODESYS Simulation & Validation
> 🔧 *Section in progress – simulation results will be documented here.*

---

## 7. Hardware Circuit Schematic
> 🔧 *Section in progress – circuit diagram will be added after hardware assembly.*

**Components used:**
| Component | Quantity | Purpose |
|-----------|----------|---------|
| Arduino UNO R3 (compatible) | 1 | OpenPLC runtime execution |
| Pushbutton switches | 3 | Simulate sensors B1, B2, B3 |
| LEDs (red, green, yellow) | 5 | Indicators H1 to H5 |
| Resistors 220Ω | 5 | Current limiting for LEDs |
| Resistors 10kΩ | 3 | Pull-down for inputs |
| Breadboard 400pts | 1 | Circuit assembly |
| Jumper wires | 20 | Connections |

---

## 8. OpenPLC Implementation
> 🔧 *Section in progress – OpenPLC setup and ladder program will be documented here.*

---

## 9. Hardware Validation
> 🔧 *Section in progress – test results and photos will be added after hardware testing.*

---

## 10. Conclusions
> 🔧 *Section in progress – conclusions will be written after full implementation.*

---

## 11. References
> 🔧 *References will be completed in IEEE format.*