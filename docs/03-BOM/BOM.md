---
title: Bill of Materials
---

# Bill of Materials

## Overview

The following Bill of Materials lists the components used in the final Fill-A-Bot Liquid Amount Sensing subsystem.

The final subsystem uses an external Adafruit Industries 4540 1 kg load cell, an MCP6004-I/P quad operational amplifier for analog signal amplification, and a PIC18F57Q43 Curiosity Nano for analog-to-digital conversion, processing, and control.

The final measurement path is:

**1 kg Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The subsystem also includes 5 V power regulation, a tare/zero pushbutton, status LED, team communication connector, GPIO expansion header, fuse protection, and multiple test points.

## Bill of Materials

*Table 1: Final Liquid Amount Sensing subsystem Bill of Materials*

| **Ref.** | **Qty** | **Part Name / Description** | **Manufacturer** | **Manufacturer Part Number / Value** | **Specification / Purpose** |
| --- | ---: | --- | --- | --- | --- |
| U1 | 1 | Quad operational amplifier | Microchip Technology | MCP6004-I/P | 4-channel op amp, 14-PDIP, analog load-cell amplification |
| U2 | 1 | Microcontroller development board | Microchip Technology | PIC18F57Q43 Curiosity Nano | ADC measurement, processing, and digital communication |
| U3 | 1 | 5 V linear regulator | STMicroelectronics | L78M05CV | Fixed 5 V, 500 mA linear regulator |
| LC1 | 1 | 1 kg load cell | Adafruit Industries | 4540 | External 1 kg strain-gauge load cell |
| J1 | 1 | DC power barrel jack | Same Sky (formerly CUI Devices) | PJ-102A | 2.0 mm ID / 5.5 mm OD, right-angle through-hole power jack |
| J2 | 1 | Load-cell connector | On Shore Technology | OSTVN04A150 | 4-position connector for E+, E−, A+, and A− |
| J4 | 1 | GPIO expansion header | Amphenol | 10129378-906002BLF | 1×6 GPIO, +5 V, and GND header |
| J5 | 1 | Team communication connector | Würth Elektronik | 61200821621 | 8-position, 2×4, 2.54 mm pitch, vertical shrouded through-hole header |
| F1 | 1 | Fuse | — | 500 mA, 5×20 mm | Input overcurrent protection |
| FH1 | 1 | Fuse holder | Würth Elektronik | 952017100000000 | 5×20 mm through-hole fuse holder |
| TP1–TP5 | 5 | Test points | Keystone Electronics | 5001 | Through-hole test points for measurement and debugging |
| LED1 | 1 | Status / debug LED | Kingbright | WP7113LZGCK | Green 525 nm, 5 mm THT LED, 2.65 V typical forward voltage |
| SW1 | 1 | Tare / zero pushbutton | Omron | B3F-1020 | Momentary tactile pushbutton |
| R1, R2 | 2 | First-stage amplifier resistors | — | 40.2 kΩ, 1%, 1/4 W | MCP6004 first-stage amplifier |
| R3 | 1 | LED current-limiting resistor | — | 1.2 kΩ, 1%, 1/4 W | Limits status LED current |
| R4 | 1 | Tare/zero pull-up resistor | — | 10 kΩ, 1%, 1/4 W | Pull-up for RA0 tare/zero input |
| R5, R6 | 2 | First-stage amplifier resistors | — | 2 kΩ, 1%, 1/4 W | MCP6004 first-stage amplifier |
| R7, R8 | 2 | Team-interface pull-down resistors | — | 100 kΩ, 1%, 1/4 W | Pull-downs for C1 and C0 |
| R9 | 1 | Second-stage gain resistor | — | 1 kΩ, 1%, 1/4 W | MCP6004 second-stage gain |
| R10 | 1 | Second-stage feedback resistor | — | **18 kΩ, 1%, 1/4 W** | Final MCP6004 second-stage gain; changed from original 39 kΩ design |
| C1 | 1 | Regulator input capacitor | — | 0.33 µF, 25 V | L78M05CV input stabilization |
| C2 | 1 | Regulator output capacitor | — | 0.1 µF, 25 V | L78M05CV output stabilization |
| C3 | 1 | MCP6004 bypass capacitor | — | 0.1 µF, 25 V | Local amplifier supply decoupling |
| C7 | 1 | Tare/zero filter capacitor | — | 1 µF, 25 V | Pushbutton filtering / debounce |
| C8 | 1 | Curiosity Nano bypass capacitor | — | 0.1 µF, 25 V | Microcontroller supply filtering |

## Load Cell

The final subsystem uses an external **Adafruit Industries 4540 1 kg load cell**.

The load cell connects to J2 using four electrical connections:

| **Signal** | **Purpose** |
| --- | --- |
| E+ | Positive bridge excitation |
| E− | Negative bridge excitation |
| A+ | Positive differential measurement signal |
| A− | Negative differential measurement signal |

E+ is supplied from the regulated +5 V supply and E− is connected to ground.

A+ and A− provide the differential analog measurement signal and connect to the MCP6004 amplifier circuitry.

The load cell is external to the PCB, while the amplifier, microcontroller, power circuitry, communication interface, and supporting components are located on the Liquid Amount Sensing PCB.

## MCP6004 Analog Amplifier

The final subsystem uses an **MCP6004-I/P quad operational amplifier** to increase the small differential voltage produced by the load cell.

The final analog path is:

**Load Cell A+/A− → MCP6004 → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

Two amplifier stages are used.

### First Stage

The first-stage resistor values are:

- **R1 = 40.2 kΩ**
- **R2 = 40.2 kΩ**
- **R5 = 2 kΩ**
- **R6 = 2 kΩ**

The approximate first-stage gain is:

**G1 = 40.2 kΩ / 2 kΩ**

**G1 ≈ 20.1 V/V**

### Second Stage

The second-stage resistor values are:

- **R9 = 1 kΩ**
- **R10 = 18 kΩ**

The second-stage gain is:

**G2 = 1 + (R10 / R9)**

**G2 = 1 + (18 kΩ / 1 kΩ)**

**G2 = 19 V/V**

### Total Gain

The total amplifier gain is:

**G_TOTAL = G1 × G2**

**G_TOTAL = 20.1 × 19**

**G_TOTAL = 381.9 V/V**

**G_TOTAL ≈ 382 V/V**

R10 was changed from the original 39 kΩ design value to **18 kΩ** during final hardware development.

This reduced the total gain from the original approximately 804 V/V design to approximately 382 V/V and provided additional output headroom for the load-cell measurement.

The amplified output is labeled **Load_Cell** and connects directly to **RB0 / ANB0** on the PIC18F57Q43.

## Microcontroller Connections

The final PIC18F57Q43 connections are:

| **PIC Pin** | **Signal** | **Purpose** |
| --- | --- | --- |
| RB0 / ANB0 | Load_Cell | Amplified analog load-cell measurement |
| RA0 | TARE_ZERO | Tare/zero pushbutton input |
| RA3 | C1 | Weight-command bit 1 input |
| RA4 | C0 | Weight-command bit 0 input |
| RE2 | S1 | Weight-status bit 1 output |
| RC7 | S0 | Weight-status bit 0 output |
| RC1 | STATUS_LED | Local status/debug LED |
| RD0 | GPIO1 | Expansion output |
| RD1 | GPIO2 | Expansion output |
| RD2 | GPIO3 | Expansion output |
| RD3 | GPIO4 | Expansion output |

RB0 / ANB0 is configured as an analog input and uses the PIC18F57Q43 internal ADC to measure the amplified load-cell signal.

## Team Interface

J5 is the team communication connector used between the Liquid Amount Sensing subsystem and the Fill-A-Bot main controller.

The final J5 connector is a **Würth Elektronik 61200821621** 8-position, 2×4, 2.54 mm pitch shrouded through-hole header.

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

Pins 1 through 4 provide direct digital communication between the boards. Pin 8 provides the common ground reference required for the digital signals.

### Weight Commands

C1 and C0 form the two-bit weight-command input.

| **C1 C0** | **Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

### Weight Status

S1 and S0 form the two-bit weight-status output.

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

## Power

J1 is the DC barrel-jack power input for the subsystem.

The final power connector is a **Same Sky PJ-102A** right-angle through-hole barrel jack.

The incoming supply passes through the 500 mA fuse before reaching the L78M05CV linear regulator.

The simplified power path is:

**DC Barrel Jack → 500 mA Fuse → L78M05CV → Regulated +5 V**

The regulated +5 V supply powers:

- Adafruit 4540 load cell
- MCP6004 analog amplifier
- PIC18F57Q43 Curiosity Nano
- Status LED and supporting circuitry
- Digital interface circuitry

## Test Points

Five through-hole test points are included on the final PCB:

- **TP1**
- **TP2**
- **TP3**
- **TP4**
- **TP5**

These test points provide convenient measurement locations during hardware verification and debugging.

They were included so that power, ground, and analog signals could be measured without modifying the normal PCB wiring.

## Final Hardware Notes

The final Bill of Materials reflects the components used in the completed Liquid Amount Sensing subsystem rather than components considered during earlier design revisions.

The earlier subsystem design considered a dedicated NAU7802 load-cell ADC. The final hardware does **not** use the NAU7802.

Instead, the final measurement architecture is:

**Adafruit 4540 Load Cell → MCP6004 Analog Amplifier → PIC18F57Q43 Internal ADC**

The final amplifier uses **R10 = 18 kΩ**, resulting in an approximate total gain of:

**382 V/V**

The final team connector is the 8-position Würth Elektronik **61200821621**, and the subsystem power input uses the Same Sky **PJ-102A** barrel jack.

The team connector carries the four direct digital communication signals and common ground. It does not provide the subsystem's main power.

## Design Summary

The major components in the final Liquid Amount Sensing subsystem are:

- Adafruit Industries 4540 1 kg load cell
- MCP6004-I/P quad operational amplifier
- PIC18F57Q43 Curiosity Nano
- L78M05CV 5 V linear regulator
- Same Sky PJ-102A DC barrel jack
- 500 mA fuse and fuse holder
- OSTVN04A150 4-position load-cell connector
- Würth Elektronik 61200821621 2×4 team connector
- 10129378-906002BLF GPIO expansion header
- Tare/zero pushbutton
- Green status LED
- Five test points

The final measurement path is:

**Adafruit 4540 Load Cell → MCP6004 → Load_Cell → RB0 / ANB0 → PIC18F57Q43**

The final amplifier gain is approximately:

**382 V/V**
