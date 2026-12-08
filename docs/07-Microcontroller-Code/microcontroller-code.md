---
title: Microcontroller Code
---

# Microcontroller Code

## Overview

The Liquid Amount Sensing subsystem uses a Microchip PIC18F57Q43 Curiosity Nano to process the amplified analog signal from the load-cell circuitry and communicate the resulting weight status to the Fill-A-Bot main controller.

The load-cell signal is amplified by the MCP6004 circuitry and connected to the PIC18F57Q43 through:

**Load_Cell → RB0 / ANB0**

The microcontroller firmware was developed using MPLAB X IDE and MPLAB Code Configurator (MCC).

The final software performs three main functions:

- Reads and averages the amplified load-cell ADC signal
- Determines whether the measured load has crossed the programmed threshold
- Sends the resulting status to the Fill-A-Bot main controller using S1 and S0

## Final Microcontroller Pin Configuration

The final MCC configuration uses the following signals:

| **Function** | **PIC Pin** | **Direction** |
| --- | --- | --- |
| Load-cell ADC | RB0 / ANB0 | Analog input |
| Tare/Zero | RA0 | Digital input |
| C1 | RA3 | Input from main controller |
| C0 | RA4 | Input from main controller |
| Status LED | RC1 | Digital output |
| S0 | RC7 | Output to main controller |
| S1 | RE2 | Output to main controller |

The load-cell measurement is read through the internal ADC on **RB0 / ANB0**.

C1 and C0 provide command inputs from the main controller, while S1 and S0 provide status outputs from the Liquid Amount Sensing subsystem.

## ADC Measurement

The firmware reads the amplified load-cell signal using the PIC18F57Q43 internal ADC.

To reduce noise, multiple ADC measurements are averaged together before the value is used by the program.

The measurement path is:

**Adafruit 4540 Load Cell → MCP6004 → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

At startup, the firmware allows the analog circuitry to settle and then records an initial ADC measurement as the zero reference.

Subsequent ADC measurements are compared with this zero reference to detect an applied load.

## Hardware Verification

The subsystem was first tested independently using the status LED.

With no load applied, the measured ADC value remains near the stored zero reference.

When sufficient force is applied to the load cell and the ADC measurement crosses the programmed threshold, the status LED changes state.

This test verified the complete local signal path:

**Load Cell → MCP6004 Amplifier → RB0 / ANB0 → PIC18F57Q43 ADC → Status LED**

The successful LED test demonstrated that the microcontroller could detect changes in the amplified load-cell signal.

## Team Communication

The final firmware communicates the load-cell state to the Fill-A-Bot main controller.

The team interface uses four direct digital signals:

| **Signal** | **PIC Pin** | **Direction** |
| --- | --- | --- |
| C1 | RA3 | Main Controller → Liquid Amount Sensing |
| C0 | RA4 | Main Controller → Liquid Amount Sensing |
| S1 | RE2 | Liquid Amount Sensing → Main Controller |
| S0 | RC7 | Liquid Amount Sensing → Main Controller |

The boards also share a common ground through Pin 8 of the team connector.

## Weight Commands

C1 and C0 form a two-bit command from the Fill-A-Bot main controller.

The command determines the requested weight target.

| **C1 C0** | **Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

## Weight Status

S1 and S0 form a two-bit status output from the Liquid Amount Sensing subsystem.

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

During startup, the outputs are placed in the:

**00 = Not Ready**

state.

During normal measurement, the subsystem can report:

**01 = Below Target**

or:

**10 = Target Reached**

The target-reached state tells the main controller that the requested amount of liquid has been detected.

## Team Connector

The software signals correspond to the following J5 connector pins:

| **J5 Pin** | **Signal** | **Function** |
| ---: | --- | --- |
| 1 | C1 | Weight command bit 1 |
| 2 | C0 | Weight command bit 0 |
| 3 | S1 | Weight status bit 1 |
| 4 | S0 | Weight status bit 0 |
| 5 | NC | Unused |
| 6 | NC | Unused |
| 7 | NC | Unused |
| 8 | GND | Common ground |

The team connector carries the communication signals and common ground. It does not provide the main power for the subsystem.

## Communication Verification

The S1 and S0 outputs were verified directly at J5.

For the below-target state:

**S1 S0 = 01**

S1 remains LOW while S0 is HIGH.

For the target-reached state:

**S1 S0 = 10**

S1 becomes HIGH while S0 becomes LOW.

The local status LED also provides a visual indication of the firmware state.

This verifies the communication path:

**Load Cell → MCP6004 → PIC18F57Q43 → S1/S0 → Team Connector → Main Controller**

## Tare / Zero

The subsystem includes a tare/zero pushbutton connected to **RA0**.

The input is active LOW.

When the button is pressed, the software records the current ADC measurement as the new zero reference.

This allows the subsystem to remove the weight of an empty container before measuring the liquid added to it.

## Software Operation

The overall firmware sequence is:

1. Initialize the PIC18F57Q43 peripherals and GPIO.
2. Set S1 and S0 to the safe startup state.
3. Allow the load-cell amplifier to settle.
4. Record the initial ADC value as the zero reference.
5. Continuously average load-cell ADC measurements.
6. Read the C1/C0 command inputs.
7. Determine the requested weight target.
8. Compare the measured load with the target.
9. Set S1/S0 to indicate the current status.
10. Update the local status LED.
11. Repeat continuously.

The overall software signal flow is:

**C1/C0 Command → PIC18F57Q43 → Load-Cell Measurement → Status Decision → S1/S0**

## Verification Summary

The final microcontroller implementation provides the connection between the analog load-cell hardware and the Fill-A-Bot main controller.

The complete subsystem path is:

**Adafruit 4540 Load Cell → MCP6004 Amplifier → RB0 / ANB0 → PIC18F57Q43 → S1/S0 → Main Controller**

The local status LED provides an additional indication of the firmware state.

This allows the Liquid Amount Sensing subsystem to provide sensor information to another subsystem in the Fill-A-Bot.

## MPLAB X Project

The complete MPLAB X project for the Liquid Amount Sensing subsystem is available below.

The project was packaged directly from MPLAB X using the Package function.

[Download the Final Liquid Amount Sensing Microcontroller Code](TReynolds_Liquid_Amount_Sensing.zip)
