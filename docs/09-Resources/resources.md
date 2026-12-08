---
title: Resources
---

# Resources

## Overview

This page contains the final design files and supporting resources for the Fill-A-Bot Liquid Amount Sensing subsystem.

The files below document the final hardware, PCB, power budget, block diagram, schematic, and microcontroller implementation.

## Microcontroller Code

The final firmware was developed using MPLAB X IDE and MPLAB Code Configurator (MCC) for the PIC18F57Q43 Curiosity Nano.

The complete packaged MPLAB X project is available below:

[Download the Final MPLAB X Project](../07-Microcontroller-Code/TReynolds_Liquid_Amount_Sensing.zip)

The final firmware reads the amplified load-cell signal through RB0 / ANB0 and communicates with the Fill-A-Bot main controller using C1, C0, S1, and S0.

## Schematic and ECAD Files

The final schematic is available as a high-resolution PDF:

[Download the Final Schematic PDF](../04-Schematic/Reynolds_EGR304_Subsystem_Schematic.pdf)

The complete final KiCad ECAD project is available below:

[Download the Final ECAD Project](../04-Schematic/TReynolds_Liquid_Amount_Sensing_ECAD_Final.zip)

The final measurement architecture is:

**Adafruit 4540 Load Cell → MCP6004 Analog Amplifier → RB0 / ANB0 → PIC18F57Q43**

## Power Budget

The final power budget is available in PDF and Excel formats.

[Download the Final Power Budget PDF](../05-Power-Budget/Reynolds_EGR304_Power_Budget.pdf)

[Download the Final Power Budget Excel Spreadsheet](../05-Power-Budget/Reynolds_EGR304_Power_Budget.xlsx)

The final calculated operating current is **67.96 mA**.

After applying a 25% design margin, the design requirement is **84.95 mA**, which remains well below the 500 mA fuse rating.

## Block Diagram

The final individual block diagram documents the complete Liquid Amount Sensing subsystem architecture.

[Download the Final Individual Block Diagram PDF](../01-Block-Diagram/Reynolds_EGR304_Subsystem_Block_Diagram.pdf)

[Download the Final Individual Block Diagram PNG](../01-Block-Diagram/Reynolds_EGR304_Subsystem_Block_Diagram.png)

[Download the Editable Block Diagram Source](../01-Block-Diagram/Reynolds_EGR304_Subsystem_Block_Diagram_Source.zip)

## PCB Design

The final PCB design documentation includes the routed PCB, front and back ECAD views, 3D views, manufacturing files, and design-rule verification.

The PCB uses the final MCP6004 analog amplifier and PIC18F57Q43 Curiosity Nano architecture.

The PCB Design page contains the final PCB images and manufacturing files:

[View the Final PCB Design](../06-PCB/)

## Final Design Summary

The final Liquid Amount Sensing subsystem consists of:

- Adafruit Industries 4540 1 kg load cell
- MCP6004-I/P analog amplifier
- PIC18F57Q43 Curiosity Nano
- L78M05CV 5 V regulator
- Tare/zero pushbutton
- Status LED
- J5 team communication interface
- GPIO expansion
- Hardware test points

The final analog gain is approximately:

**382 V/V**

The final sensor path is:

**Load Cell → MCP6004 → RB0 / ANB0 → PIC18F57Q43**

The final communication path is:

**Main Controller → C1/C0 → PIC18F57Q43 → S1/S0 → Main Controller**

These files provide the source material required to reproduce, inspect, modify, and continue development of the Liquid Amount Sensing subsystem.
