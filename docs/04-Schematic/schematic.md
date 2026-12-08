---
title: Schematic
---

# Schematic

## Overview

The Liquid Amount Sensing subsystem measures the amount of liquid dispensed by the Fill-A-Bot using an external Adafruit Industries 4540 1 kg load cell.

The load cell produces a small differential analog voltage that is amplified by an MCP6004-I/P quad operational amplifier before being measured by the internal ADC of the PIC18F57Q43 Curiosity Nano.

The final analog amplifier uses two stages with a total gain of approximately **382 V/V**.

The final measurement path is:

**Adafruit 4540 Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The subsystem also contains 5 V power regulation, input protection, load-cell interfacing, team communication, GPIO expansion, a status LED, tare/zero pushbutton, and multiple test points.

## Final Schematic

![Fill-A-Bot Liquid Amount Sensing Schematic](Reynolds_EGR304_Subsystem_Schematic.png)

**Figure 1:** Final schematic for the Fill-A-Bot Liquid Amount Sensing subsystem.

A PDF version of the final schematic is also available:

[Download the Liquid Amount Sensing Schematic PDF](Reynolds_EGR304_Subsystem_Schematic.pdf)

The complete final KiCad ECAD project is also available as a ZIP archive:

[Download the Final Liquid Amount Sensing ECAD Project](TReynolds_Liquid_Amount_Sensing_ECAD_Final.zip)

## Power Regulation

The subsystem receives external DC power through J1.

The incoming supply passes through a **500 mA fuse** before reaching the L78M05CV linear voltage regulator.

The L78M05CV produces the regulated +5 V supply used by the subsystem.

The regulator support capacitors are:

- **C1 = 0.33 µF, 25 V**
- **C2 = 0.1 µF, 25 V**

TP1 provides a test location on the regulator input side, while TP3 provides access to the regulated +5 V output.

The power path is:

**DC Input → 500 mA Fuse → L78M05CV → +5 V**

The regulated +5 V supply powers the load cell, MCP6004 amplifier, PIC18F57Q43 Curiosity Nano, and supporting circuitry.

## Load Cell Interface

The subsystem uses an external **Adafruit Industries 4540 1 kg load cell**.

The load cell connects to the PCB through J2, an On Shore Technology OSTVN04A150 4-position connector.

The four load-cell connections are:

| **Signal** | **Purpose** |
| --- | --- |
| E+ | Positive bridge excitation |
| E− | Negative bridge excitation |
| A+ | Positive differential measurement signal |
| A− | Negative differential measurement signal |

E+ is connected to the regulated +5 V supply and E− is connected to ground.

A+ and A− provide the differential analog measurement signal to the MCP6004 amplifier circuitry.

## MCP6004 Analog Amplifier

U1 is an **MCP6004-I/P quad operational amplifier**.

Two amplifier stages are used to increase the small differential voltage produced by the load cell before it is measured by the PIC18F57Q43 ADC.

### First Amplifier Stage

The first-stage resistor values are:

- **R1 = 40.2 kΩ**
- **R2 = 40.2 kΩ**
- **R5 = 2 kΩ**
- **R6 = 2 kΩ**

The matched resistor ratios are:

**R1 / R6 = 40.2 kΩ / 2 kΩ = 20.1**

**R2 / R5 = 40.2 kΩ / 2 kΩ = 20.1**

Therefore, the approximate first-stage gain is:

**G1 = 20.1 V/V**

### Second Amplifier Stage

The second amplification stage uses:

- **R9 = 1 kΩ**
- **R10 = 18 kΩ**

R10 was changed from the original **39 kΩ design value to 18 kΩ** in the final hardware.

The second-stage gain is:

**G2 = 1 + (R10 / R9)**

**G2 = 1 + (18 kΩ / 1 kΩ)**

**G2 = 19 V/V**

### Total Amplifier Gain

The total analog gain is:

**G_TOTAL = G1 × G2**

**G_TOTAL = 20.1 × 19**

**G_TOTAL = 381.9**

Therefore:

**G_TOTAL ≈ 382 V/V**

The change to R10 reduced the amplifier gain from the earlier approximately 804 V/V design to approximately 382 V/V.

This provides additional output headroom and reduces the possibility of saturating the amplifier or PIC ADC input.

## Load Cell Signal to Microcontroller

The final amplified analog output is labeled **Load_Cell**.

The Load_Cell signal connects to:

**RB0 / ANB0**

on the PIC18F57Q43.

RB0 / ANB0 is configured as an analog input in MPLAB Code Configurator.

The final measurement signal path is:

**External Load Cell → J2 → MCP6004 First Stage → MCP6004 Second Stage → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The PIC18F57Q43 measures this voltage using its internal ADC and processes the result in software.

## MCP6004 Power and Bypass

The MCP6004 is powered from the regulated +5 V supply.

C3 is a:

**0.1 µF, 25 V bypass capacitor**

connected across the MCP6004 power supply.

The capacitor provides local supply decoupling for the analog amplifier.

Unused MCP6004 amplifier sections are configured so that they are not left with uncontrolled floating inputs.

## Team Communication

J5 is the 2×4 team communication connector used between the Liquid Amount Sensing subsystem and the Fill-A-Bot main controller.

The four communication signals are:

- **C1**
- **C0**
- **S1**
- **S0**

The final connections are:

| **J5 Pin** | **Signal** | **PIC Pin** | **Direction** |
| ---: | --- | --- | --- |
| 1 | C1 | RA3 | Main Controller → Liquid Amount Sensing |
| 2 | C0 | RA4 | Main Controller → Liquid Amount Sensing |
| 3 | S1 | RE2 | Liquid Amount Sensing → Main Controller |
| 4 | S0 | RC7 | Liquid Amount Sensing → Main Controller |
| 5 | NC | — | Unused |
| 6 | NC | — | Unused |
| 7 | NC | — | Unused |
| 8 | GND | GND | Common ground |

C1 and C0 are command inputs from the main controller.

S1 and S0 are status outputs from the Liquid Amount Sensing subsystem.

### Weight Commands

| **C1 C0** | **Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

### Weight Status

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

Pin 8 provides the common ground reference between the subsystem boards.

## Team Interface Pull-Down Resistors

R7 and R8 are **100 kΩ** pull-down resistors used on the command inputs.

They provide defined LOW states when the corresponding command signals are not being actively driven.

The pull-downs are associated with:

- **C1 / RA3**
- **C0 / RA4**

This prevents the command inputs from floating when the main controller is disconnected or not actively driving the signals.

## Tare / Zero Circuit

SW1 is a momentary pushbutton used to tare or zero the scale.

The tare/zero input is connected to:

**RA0**

The circuit includes:

- **SW1 = B3F-1020 tactile pushbutton**
- **R4 = 10 kΩ**
- **C7 = 1 µF, 25 V**

R4 provides a pull-up to +5 V.

When the pushbutton is not pressed, RA0 is held HIGH.

When SW1 is pressed, RA0 is connected to ground and becomes LOW.

C7 provides filtering/debounce for the pushbutton signal.

The software can detect the button press and store the current load-cell measurement as the zero reference.

## Status LED

LED1 is a Kingbright **WP7113LZGCK green status/debug LED**.

The LED is controlled by:

**RC1 / STATUS_LED**

The LED circuit includes:

- **R3 = 1.2 kΩ**
- **LED1 = WP7113LZGCK**

R3 limits the LED current.

The LED can be controlled by software to indicate subsystem status and provide visual feedback during testing.

## Curiosity Nano Supply Filtering

C8 is a:

**0.1 µF, 25 V bypass capacitor**

associated with the Curiosity Nano supply.

The capacitor helps reduce power-supply noise near the microcontroller.

## GPIO Expansion

J4 is a **10129378-906002BLF 1×6 header** used for GPIO expansion.

The header provides:

- GPIO1
- GPIO2
- GPIO3
- GPIO4
- +5 V
- GND

The GPIO signals connect to:

| **Signal** | **PIC Pin** |
| --- | --- |
| GPIO1 | RD0 |
| GPIO2 | RD1 |
| GPIO3 | RD2 |
| GPIO4 | RD3 |

These connections provide additional PIC18F57Q43 I/O access for testing, debugging, or future expansion.

## Test Points

Five test points are included in the PCB design:

- **TP1**
- **TP2**
- **TP3**
- **TP4**
- **TP5**

The test points provide convenient measurement access during subsystem testing and debugging.

They allow important power, ground, analog, and microcontroller signals to be measured without modifying the normal PCB wiring.

## PCB Design

The subsystem is implemented as a two-layer PCB using through-hole components throughout most of the design.

A ground copper zone provides a common low-impedance ground connection across the PCB.

The final PCB was checked using the KiCad Design Rules Checker.

The final results were:

- **0 violations**
- **0 unconnected items**
- **0 schematic parity errors**

## Final Pin Summary

| **Function** | **PIC Pin** |
| --- | --- |
| Load-cell ADC input | RB0 / ANB0 |
| Tare/Zero button | RA0 |
| C1 command input | RA3 |
| C0 command input | RA4 |
| S1 status output | RE2 |
| S0 status output | RC7 |
| Status LED | RC1 |
| GPIO1 | RD0 |
| GPIO2 | RD1 |
| GPIO3 | RD2 |
| GPIO4 | RD3 |

## Design Summary

The final Liquid Amount Sensing subsystem converts the mechanical force applied to the external Adafruit 4540 1 kg load cell into an amplified analog voltage that can be measured by the PIC18F57Q43.

The final measurement path is:

**Adafruit 4540 Load Cell → J2 → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The final analog amplifier uses:

**Stage 1 Gain ≈ 20.1 V/V**

**Stage 2 Gain = 19 V/V**

**Total Gain ≈ 382 V/V**

The power path is:

**DC Barrel Jack → 500 mA Fuse → L78M05CV → Regulated +5 V**

The subsystem also provides direct digital communication with the Fill-A-Bot main controller, a tare/zero pushbutton, status LED, GPIO expansion, and multiple test points.

The final design therefore provides the Fill-A-Bot with a dedicated subsystem for measuring liquid weight and communicating the resulting status to the main controller.
