# PLC-SCADA Tank Level Control System

This project was completed as the final end-to-end demonstration of an industrial automation internship. It combines **physical PLC hardware, I/O wiring, ladder-logic control, analog signal handling, and a Wonderware InTouch SCADA interface** for a simulated tank-level process.

The system was implemented on a **Schneider Modicon M340 PLC** using **Unity Pro** and monitored through **Wonderware InTouch 2014 R1**.

## System overview

The demo represents a tank reservoir with:

- an inlet valve
- an outlet valve
- an outlet pump
- high- and low-level safety switches
- an analog level transmitter
- an analog temperature transmitter
- SCADA monitoring and manual/automatic commands

Because this was a laboratory demonstration, the field instruments were simulated using manual switches and adjustable **4–20 mA current sources**.

---

## Hardware

### Schneider Modicon M340 PLC

![Schneider Modicon M340 PLC](docs/figures/modicon_m340_hardware.png)

The PLC rack used:

- Schneider Modicon M340
- BMX P34 2020 CPU
- CPS 3500 power supply
- digital input card
- digital output card
- analog input card

### Unity Pro hardware configuration

![Unity Pro hardware configuration](docs/figures/unity_pro_hardware_configuration.png)

The physical PLC rack configuration was reproduced in Unity Pro before the I/O variables and addresses were configured.

---

## I/O and memory mapping

The project used an internal memory layer between the physical I/O, ladder logic, and SCADA.

```text
Physical input
     |
     v
PLC input address
     |
     v
Internal memory
     |
     +------> Ladder logic
     |
     +------> SCADA
     |
     v
PLC output address
     |
     v
Physical output
```

Digital variables were mapped to individual memory bits, while analog values occupied memory words. The level and temperature signals were represented as integer values and scaled for SCADA display.

---

## Physical wiring

![PLC physical wiring](docs/figures/plc_physical_wiring.png)

The digital I/O was wired through an I/O terminal block using a 24 V supply. Relays represented the pump and two valves. Adjustable analog current sources represented the level and temperature transmitters.

---

## Automatic control logic

The control logic uses separate activation and reset thresholds to create hysteresis.

### Tank filling

- level below **50%** → filling state is activated
- filling continues until level exceeds **80%**
- high-level switch must confirm a safe condition
- automatic inlet command must be enabled
- inlet valve then opens

### Tank emptying

- level above **35%** → pump state is activated
- pump continues until level drops below **25%**
- low-level switch must confirm sufficient liquid remains
- automatic pump command must be enabled
- after pump-run feedback is confirmed, the outlet valve opens

### Ladder logic — Part 1

![Ladder logic part 1](docs/figures/ladder_logic_part1.png)

### Ladder logic — Part 2

The second rung resets the `FWD` state when the tank level falls below the **25% reset threshold** (`2500` in the raw PLC scale), completing the 35%/25% pump hysteresis logic.

![Ladder logic part 2](docs/figures/ladder_logic_part2.png)

---

## SCADA interface

The SCADA screen was created in **Wonderware InTouch 2014 R1**.

### SCADA configuration

![Wonderware SCADA configuration](docs/figures/wonderware_scada_configuration.png)

The interface provides:

- live tank-level visualization
- temperature display
- pump and valve status
- color-based ON/OFF indication
- manual/automatic control commands
- real-time communication with PLC memory addresses

For the analog values, the raw PLC range was mapped to engineering units:

- tank level: **0–100%**
- temperature: **0–200 °C**

---

## Testing

The complete hardware, ladder logic, and SCADA system was tested at three simulated tank levels.

### Case 1 — 19% tank level

At approximately **19%**:

- the inlet valve opens to fill the tank
- the pump remains off because the level is below the low-level operating region
- the outlet valve remains closed

![SCADA Case 1](docs/figures/scada_case1_testing.png)

### Case 2 — 37% tank level

At approximately **37%**:

- the inlet valve remains open
- the low- and high-level safety conditions are satisfied
- the pump turns on
- the outlet valve opens after pump-run feedback is confirmed

![SCADA Case 2](docs/figures/scada_case2_testing.png)

### Case 3 — 94% tank level

At approximately **94%**:

- the high-level condition stops filling
- the inlet valve closes
- the pump and outlet valve remain active to lower the tank level

![SCADA Case 3](docs/figures/scada_case3_testing.png)

---

## Ladder logic during online testing

The ladder program was observed online during testing to verify that internal states and outputs changed consistently with the SCADA process values.

### Online ladder — Part 1

![Online ladder logic part 1](docs/figures/ladder_online_part1.png)

### Online ladder — Part 2

![Online ladder logic part 2](docs/figures/ladder_online_part2.png)

---

## Engineering skills demonstrated

- Schneider Modicon M340 PLC configuration
- Unity Pro
- PLC ladder logic
- digital and analog I/O
- 4–20 mA signal handling
- I/O addressing and memory mapping
- relay interfacing
- industrial wiring
- interlocks and safety logic
- hysteresis-based process control
- Wonderware InTouch SCADA
- PLC-SCADA communication
- hardware/software integration and testing

## Repository note

This repository is intentionally curated as a portfolio project. It contains selected implementation and testing evidence rather than the complete internship report or proprietary project files.
