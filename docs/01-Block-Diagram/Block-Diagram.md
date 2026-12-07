---
title: Individual Block Diagram
---

# Individual Block Diagram

## Overview

The individual block diagram documents the final design of the Liquid Amount Sensing subsystem for Fill-A-Bot. The subsystem uses an external 1 kg load cell to measure the combined weight of the container and liquid.

The load cell produces a small differential analog voltage through its A+ and A− signal connections. Because this signal is only in the millivolt range, an MCP6004 analog amplifier increases the signal before it is measured by the PIC18F57Q43 Curiosity Nano.

The final analog signal path is:

**1 kg Load Cell → Load-Cell Connector → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43**

The PIC18F57Q43 processes the measurement and communicates with the Fill-A-Bot main controller using four direct digital signals. C1 and C0 are command inputs from the main controller, while S1 and S0 are status outputs from the Liquid Amount Sensing subsystem.

The subsystem also includes 5 V power regulation, a tare/zero pushbutton, status LED, team connector, GPIO expansion, and test points.

## Individual Block Diagram

![Fill-A-Bot Liquid Amount Sensing Individual Block Diagram](Reynolds_EGR304_Subsystem_Block_Diagram.png)

**Figure 1:** Final individual block diagram for the Fill-A-Bot Liquid Amount Sensing subsystem.

A PDF version of the final block diagram is available below:

[Download the Individual Block Diagram PDF](Reynolds_EGR304_Subsystem_Block_Diagram.pdf)

## Power

The subsystem accepts a 9–12 V DC input. The input passes through a 500 mA fuse and fuse holder before reaching the 5 V linear voltage regulator.

The regulator converts the input voltage to a regulated +5 V supply used by the subsystem.

The simplified power path is:

**9–12 V Input → 500 mA Fuse → 5 V Regulator → Regulated +5 V**

The regulated 5 V supply is used to power the load cell, MCP6004 analog amplifier circuitry, PIC18F57Q43 Curiosity Nano, and supporting circuitry.

This power section allows the Liquid Amount Sensing subsystem to operate from the Fill-A-Bot power source while providing the regulated voltage required by the sensing and processing electronics.

## Liquid Amount Sensing

The subsystem uses an external 1 kg load cell manufactured by Soldered Electronics.

The load cell uses four electrical connections:

- **E+** — Positive bridge excitation
- **E−** — Negative bridge excitation
- **A+** — Positive differential measurement signal
- **A−** — Negative differential measurement signal

E+ is supplied with +5 V and E− is connected to ground.

A+ and A− provide the differential analog signal produced by the load cell. This signal changes as force is applied to the load cell.

The load cell connects to the subsystem through an On Shore Technology OSTVN04A150 4-position connector.

The load cell provides the physical measurement required by the subsystem. This allows the Fill-A-Bot to determine when the desired amount of liquid has been dispensed.

## MCP6004 Analog Amplifier

The A+ and A− signals from the load cell are connected to an MCP6004 analog amplifier circuit.

Because the raw load-cell signal is only in the millivolt range, it must be amplified before being measured by the PIC18F57Q43 ADC.

The amplifier uses two stages.

The first-stage gain is approximately:

**Stage 1 Gain = 20.1 V/V**

The second-stage gain is approximately:

**Stage 2 Gain = 19 V/V**

The total gain is:

**Total Gain ≈ 20.1 × 19**

**Total Gain ≈ 382 V/V**

The final second-stage gain uses:

- **R9 = 1 kΩ**
- **R10 = 18 kΩ**

The amplified output is labeled **Load_Cell**.

The analog measurement path is:

**A+ / A− → MCP6004 → Load_Cell → RB0 / ANB0**

The MCP6004 allows the very small load-cell signal to be increased to a voltage range that can be measured more reliably by the microcontroller.

## PIC18F57Q43 Measurement

The amplified Load_Cell signal is connected to **RB0 / ANB0** on the PIC18F57Q43 Curiosity Nano.

RB0 is configured as an analog input and is read using the PIC18F57Q43 ADC.

The microcontroller can establish a zero reference and compare later ADC measurements against that reference to detect changes in load.

This allows the subsystem software to determine when weight has been added and ultimately determine when the requested liquid amount has been reached.

## Team Communication

The Liquid Amount Sensing subsystem communicates with the Fill-A-Bot main controller using four direct digital HIGH/LOW signals.

Two signals, C1 and C0, are inputs from the main controller. Two signals, S1 and S0, are outputs from the Liquid Amount Sensing subsystem.

The 8-position team connector uses the following connections:

| **Connector Pin** | **Signal** | **PIC Pin** | **Direction** | **Purpose** |
| --- | --- | --- | --- | --- |
| Pin 1 | C1 | RA3 | Input | Weight-command bit 1 |
| Pin 2 | C0 | RA4 | Input | Weight-command bit 0 |
| Pin 3 | S1 | RE2 | Output | Weight-status bit 1 |
| Pin 4 | S0 | RC7 | Output | Weight-status bit 0 |
| Pin 5 | NC | — | — | Unused |
| Pin 6 | NC | — | — | Unused |
| Pin 7 | NC | — | — | Unused |
| Pin 8 | GND | GND | — | Common ground |

The common ground allows the connected subsystem boards to use the same digital voltage reference.

### Weight Command

C1 and C0 allow the main controller to select one of four weight targets.

| **C1 C0** | **Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

C1 and C0 connect to PIC pins RA3 and RA4.

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

### Weight Status

S1 and S0 allow the Liquid Amount Sensing subsystem to report its current measurement status to the main controller.

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

S1 and S0 are generated by PIC pins RE2 and RC7.

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

During hardware testing, the status outputs were used to verify communication behavior. A below-target condition produces **01**, while a detected target condition produces **10**.

These status signals allow the main controller to respond to the load measurement and change the state of the Fill-A-Bot system when the requested amount has been reached.

## Tare / Zero Input

A momentary pushbutton is connected to PIC pin **RA0** and is used as the TARE/ZERO input.

The circuit uses a 10 kΩ pull-up resistor. When the button is not pressed, the input is held HIGH. When the button is pressed, RA0 is pulled to ground and becomes LOW.

The software can use the current ADC measurement as the new zero reference when the button is pressed.

This allows the weight of an empty container to be removed from subsequent liquid measurements.

## Status LED

A green status LED is controlled by PIC pin **RC1** through a 1.2 kΩ current-limiting resistor.

The LED provides a visual indication of subsystem operation and is useful during hardware and software verification.

During load-cell testing, the LED was used to indicate when the measured ADC value crossed the programmed threshold.

## GPIO Expansion

A 6-pin expansion header provides four additional general-purpose I/O connections labeled GPIO1 through GPIO4.

The header also provides +5 V and GND for testing, debugging, or future expansion.

## Debugging and Test Points

Five test points are included on the subsystem PCB.

These test points provide convenient measurement locations for power, ground, analog signals, and other important subsystem signals.

The test points were used during hardware verification to check the regulated power supply and verify that the analog load-cell signal changed when force was applied.

The tare/zero pushbutton, status LED, GPIO expansion header, and test points provide additional methods for verifying subsystem operation without changing the normal signal path.

## How the Subsystem Supports Fill-A-Bot

Each major block contributes directly to the operation of the Fill-A-Bot system.

The **load cell** converts the weight of the container and liquid into an electrical signal.

The **MCP6004 amplifier** increases the small load-cell signal to a level that can be measured by the microcontroller.

The **PIC18F57Q43** reads the amplified signal, performs the measurement logic, monitors the tare/zero input, and controls the status outputs.

The **C1/C0 command inputs** allow the main controller to tell the Liquid Amount Sensing subsystem which target amount is requested.

The **S1/S0 status outputs** allow the Liquid Amount Sensing subsystem to tell the main controller whether the requested amount has been reached.

The **tare/zero button** allows the empty container weight to be removed from the measurement.

The **status LED and test points** provide visual and electrical verification of subsystem operation.

Together, these blocks allow the Liquid Amount Sensing subsystem to provide the measurement feedback needed for Fill-A-Bot to determine when the desired amount of liquid has been dispensed.

## Design Summary

The final Liquid Amount Sensing subsystem uses a 1 kg load cell, MCP6004 analog amplifier, and PIC18F57Q43 Curiosity Nano.

The final measurement path is:

**External 1 kg Load Cell → Load-Cell Connector → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43**

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

The power path is:

**9–12 V Input → 500 mA Fuse → 5 V Regulator → Regulated +5 V**

The MCP6004 provides approximately **382 V/V total analog gain** using a first-stage gain of approximately 20.1 V/V and a second-stage gain of 19 V/V.

This architecture allows the subsystem to measure changes in liquid weight and communicate the resulting status to the Fill-A-Bot main controller.

## Source Files

The final block diagram files are available below:

- [Download the Individual Block Diagram PDF](Reynolds_EGR304_Subsystem_Block_Diagram.pdf)
- [Download the Individual Block Diagram PNG](Reynolds_EGR304_Subsystem_Block_Diagram.png)
- [Download the Editable Block Diagram Source](Reynolds_EGR304_Subsystem_Block_Diagram_Source.zip)
