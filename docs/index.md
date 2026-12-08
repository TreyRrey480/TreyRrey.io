---
title: Welcome
tags:
  - EGR304
  - Liquid Amount Sensing
---

<center>
<font size="6">Troy Reynolds Datasheet</font><br>
as part of<br>
<font size="8">Fill-A-Bot</font><br>
for<br>
<font size="5">Team 201</font><br>

**Individual Subsystem: Liquid Amount Sensing**
</center>

## Introduction

This datasheet documents the design, construction, programming, and verification of my individual Liquid Amount Sensing subsystem for the Fill-A-Bot project.

The subsystem is responsible for measuring the amount of liquid dispensed using an **Adafruit Industries 4540 1 kg load cell**.

The load cell produces a small differential analog voltage that is amplified by an MCP6004 operational amplifier circuit before being measured by the internal ADC of the PIC18F57Q43 Curiosity Nano.

The PIC18F57Q43 processes the amplified load-cell signal and provides the digital command and status interface required for communication with the Fill-A-Bot main controller.

## Project Summary

The Fill-A-Bot is a team embedded-systems project consisting of multiple subsystems that work together to control and monitor the dispensing of liquid.

My portion of the project is the **Liquid Amount Sensing subsystem**. Its purpose is to detect changes in liquid weight so that the Fill-A-Bot can determine when the requested amount of liquid has been dispensed.

The final subsystem is based around:

- Adafruit Industries 4540 1 kg load cell
- MCP6004-I/P quad operational amplifier
- PIC18F57Q43 Curiosity Nano
- L78M05CV 5 V regulator
- Tare/zero pushbutton
- Status LED
- Team communication interface
- GPIO expansion header
- Hardware test points

The load cell is excited using the regulated 5 V supply and produces a small differential voltage.

The MCP6004 amplifier increases this signal before it reaches the PIC18F57Q43 ADC.

The final measurement path is:

**Adafruit Industries 4540 1 kg Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

## Analog Amplifier

The final MCP6004 amplifier uses two stages.

The first-stage gain is approximately:

**G1 = 20.1 V/V**

The final second-stage resistor values are:

**R9 = 1 kΩ**

**R10 = 18 kΩ**

The second-stage gain is:

**G2 = 1 + (18 kΩ / 1 kΩ)**

**G2 = 19 V/V**

Therefore, the final total analog gain is approximately:

**G_TOTAL = 20.1 × 19**

**G_TOTAL ≈ 382 V/V**

The amplified output is labeled **Load_Cell** and connects to **RB0 / ANB0** on the PIC18F57Q43.

## My Contribution

My individual contribution included the design, construction, programming, and verification of the Liquid Amount Sensing subsystem.

This work included:

- Selecting the sensing and interface components
- Designing the MCP6004 load-cell amplifier
- Designing the subsystem schematic
- Designing and routing the PCB
- Implementing the regulated 5 V power system
- Installing and soldering the PCB components
- Interfacing the amplified signal with the PIC18F57Q43 ADC
- Programming the PIC18F57Q43 using MPLAB X and MCC
- Implementing the team communication interface
- Implementing tare/zero control
- Testing the power and analog signal paths
- Verifying the status outputs and local status LED
- Documenting the completed hardware and design files

## Microcontroller Interface

The important final PIC18F57Q43 connections are:

| **Function** | **PIC Pin** | **Direction** |
| --- | --- | --- |
| Load-cell ADC | RB0 / ANB0 | Analog input |
| Tare/Zero | RA0 | Digital input |
| C1 | RA3 | Input from main controller |
| C0 | RA4 | Input from main controller |
| S1 | RE2 | Output to main controller |
| S0 | RC7 | Output to main controller |
| Status LED | RC1 | Digital output |

## Team Communication

Communication between the Liquid Amount Sensing subsystem and the Fill-A-Bot main controller uses four direct digital signals.

**C1** and **C0** are command inputs from the main controller.

**S1** and **S0** are status outputs from the Liquid Amount Sensing subsystem.

The command interface is:

| **C1 C0** | **Requested Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

The status interface is:

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

The overall communication path is:

**Main Controller → C1/C0 → PIC18F57Q43 → S1/S0 → Main Controller**

## Final Hardware

The final subsystem was constructed on a two-layer PCB designed in KiCad.

The completed PCB includes:

- Load-cell interface
- MCP6004 analog amplifier
- PIC18F57Q43 Curiosity Nano
- Regulated 5 V power supply
- 500 mA input fuse
- Team communication connector
- Tare/zero pushbutton
- Status LED
- GPIO expansion
- Multiple hardware test points

The final PCB Design Rules Check reported:

- **0 violations**
- **0 unconnected items**
- **0 schematic parity errors**

The completed hardware successfully demonstrated the load-cell signal path from the external sensor through the analog amplifier and into the PIC18F57Q43.

## Datasheet Sections

The following sections document the development and verification of the Liquid Amount Sensing subsystem:

- [Block Diagram](01-Block-Diagram/Block-Diagram.md)
- [Component Selection](02-Component-Selection/Component-Selection.md)
- [Bill of Materials](03-BOM/BOM.md)
- [Schematic](04-Schematic/schematic.md)
- [Power Budget](05-Power-Budget/Power-Budget.md)
- [PCB Design](06-PCB/pcb.md)
- [Microcontroller Code](07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](08-Hardware-V2/hardware-v2.md)
- [Resources](09-Resources/resources.md)

## Final Subsystem Summary

The final Liquid Amount Sensing subsystem converts the small differential signal produced by the Adafruit 4540 load cell into a measurable analog voltage using the MCP6004 amplifier.

The amplified signal is measured through **RB0 / ANB0** by the PIC18F57Q43.

The microcontroller processes the measurement and communicates the resulting load status to the Fill-A-Bot main controller using the **C1/C0** command inputs and **S1/S0** status outputs.

The final subsystem signal path is:

**Adafruit 4540 Load Cell → MCP6004 → Load_Cell → RB0 / ANB0 → PIC18F57Q43 → S1/S0 → Main Controller**

The final hardware uses **R10 = 18 kΩ** and has an analog gain of approximately **382 V/V**.
