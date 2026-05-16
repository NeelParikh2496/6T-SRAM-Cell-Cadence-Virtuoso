# 6T SRAM Cell Design using Cadence Virtuoso

## Overview
This project presents the design and simulation of a 6-Transistor SRAM (6T SRAM) Cell using Cadence Virtuoso.  
The project focuses on schematic implementation and transient analysis of SRAM read and write operations.

---

## Features
- 6T SRAM Cell Schematic Design
- Read Operation Analysis
- Write '1' Operation Analysis
- Write '0' Operation Analysis
- Transient Simulation using Cadence Virtuoso

---

## Tools Used
- Cadence Virtuoso
- Spectre Simulator
- gpdk090 Technology Library

---

## 6T SRAM Architecture

The 6T SRAM cell consists of:
- Two cross-coupled CMOS inverters
- Two NMOS access transistors
- Bitlines (BL and BLbar)
- Wordline (WL)

The cross-coupled inverters store one bit of data, while the access transistors control read and write access through the bitlines.

---

## Schematic Design

![Schematic](schematic/sram6t_schematic.png)

---

## Read Operation Analysis

During the read operation:
- Both bitlines are precharged.
- Wordline (WL) is enabled.
- The bitline connected to the node storing logic '0' experiences a slight voltage drop.

### Read '0' Operation

Observed behavior:
- Q = 0
- Qbar = 1
- BL shows slight discharge
- BLbar remains high

![Read 0](simulations/read_operation.png)

### Read '1' Operation

Observed behavior:
- Q = 1
- Qbar = 0
- BL remains high
- BLbar shows slight discharge

![Read 1](simulations/read_1_operation.png)

---

## Write Operation Analysis

### Write '1' Operation

During write operation:
- BL is driven HIGH
- BLbar is driven LOW
- WL is enabled

The cell state changes from:
- Q = 0, Qbar = 1

to:
- Q = 1, Qbar = 0

![Write 1](simulations/write_1_operation.png)

---

### Write '0' Operation

During write operation:
- BL is driven LOW
- BLbar is driven HIGH
- WL is enabled

The cell state changes from:
- Q = 1, Qbar = 0

to:
- Q = 0, Qbar = 1

![Write 0](simulations/write_0_operation.png)

---

## Results
- Successful schematic implementation of 6T SRAM Cell
- Correct read functionality verified
- Successful write '1' operation
- Successful write '0' operation
- Stable SRAM cell behavior observed during simulations

---

## Future Improvements
- Layout Design
- DRC Verification
- LVS Verification
- SRAM Array Design
- Sense Amplifier Integration
- Static Noise Margin (SNM) Analysis

---

## Author
Neel
