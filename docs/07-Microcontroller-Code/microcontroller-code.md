---
title: Microcontroller Code
---

# Microcontroller Code

## Overview

The Liquid Amount Sensing subsystem uses a Microchip PIC18F57Q43 Curiosity Nano to read the amplified analog signal from the load-cell circuitry.

The load-cell signal is amplified by the MCP6004 circuitry and connected to the PIC18F57Q43 through the Load_Cell analog input on RB0.

The microcontroller code was developed using MPLAB X IDE and MPLAB Code Configurator (MCC).

## Hardware Verification Code

The hardware verification program was used to confirm that the PIC18F57Q43 could successfully read changes in the amplified load-cell signal.

At startup, the program takes an initial no-load ADC measurement as a zero reference. The microcontroller then continuously reads the amplified load-cell signal through the ADC.

When the ADC measurement increases above the zero reference by the programmed threshold, the subsystem status LED is turned on. When the measurement is below the threshold, the status LED is turned off.

This verifies the complete sensor signal path:

**Load Cell → MCP6004 Amplifier → Load_Cell Analog Signal → PIC18F57Q43 ADC → Status LED**

The verification demonstrated that the microcontroller could detect a change in the amplified load-cell signal.

## MPLAB X Project

The complete MPLAB X project used for subsystem hardware verification is available below.

The project was packaged directly from MPLAB X using the Package function.

[Download the Liquid Amount Sensing Microcontroller Code](Reynolds_EGR304_Subsystem_Microcontroller_Code.zip)
