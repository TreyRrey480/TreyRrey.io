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

This datasheet documents the design, construction, and verification of my individual Liquid Amount Sensing subsystem for the Fill-A-Bot project.

The subsystem is responsible for measuring the amount of liquid dispensed by using a 1 kg load cell. The load cell produces a small differential analog voltage that is amplified by an MCP6004 operational amplifier circuit before being measured by the PIC18F57Q43 Curiosity Nano.

The PIC18F57Q43 processes the amplified load-cell signal and provides the digital control and status interface required for communication with the rest of the Fill-A-Bot system.

### Project Summary

The Fill-A-Bot is a team embedded-systems project consisting of multiple subsystems that work together to control and monitor the dispensing of liquid.

My portion of the project is the Liquid Amount Sensing subsystem. Its purpose is to measure changes in liquid weight so that the Fill-A-Bot can determine the amount of liquid being dispensed.

The final subsystem is based around a 1 kg load cell, MCP6004 quad operational amplifier, and PIC18F57Q43 Curiosity Nano.

The load cell is excited using the regulated 5 V supply and produces a small differential voltage. The MCP6004 amplifier circuitry increases this signal to a voltage range that can be measured by the PIC18F57Q43 ADC.

### My Contribution

My individual contribution is the design, construction, programming, and verification of the Liquid Amount Sensing subsystem.

This includes selecting the sensing components, designing the load-cell amplifier circuitry, designing the PCB, implementing the 5 V power system, interfacing the amplified sensor signal with the PIC18F57Q43, implementing the subsystem communication connections, programming the microcontroller, and testing the completed hardware.

The analog signal path is:

**Load Cell → MCP6004 Amplifier → Load_Cell Analog Signal → PIC18F57Q43 ADC**

The amplified Load_Cell signal is connected to RB0 on the PIC18F57Q43.

The subsystem also includes a tare/zero pushbutton, status LED, test points, GPIO expansion connections, and a team communication connector.

Communication between the Liquid Amount Sensing subsystem and the Fill-A-Bot main controller uses four direct digital signals. C1 and C0 are command inputs from the main controller, while S1 and S0 are status outputs from the Liquid Amount Sensing subsystem.

The following sections document the development and verification of my subsystem:

* [Block Diagram](01-Block-Diagram/Block-Diagram.md)
* [Component Selection](02-Component-Selection/Component-Selection.md)
* [Bill of Materials](03-BOM/BOM.md)
* [Schematic](04-Schematic/schematic.md)
* [Power Budget](05-Power-Budget/Power-Budget.md)
* [PCB Design](06-PCB/pcb.md)
* [Microcontroller Code](07-Microcontroller-Code/microcontroller-code.md)
