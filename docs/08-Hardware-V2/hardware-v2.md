---
title: Hardware V2.0
---

# Hardware V2.0

## Overview

The final Liquid Amount Sensing subsystem successfully demonstrated the ability to detect changes in load using an external 1 kg load cell, MCP6004 analog amplifier, and PIC18F57Q43 Curiosity Nano.

Although the final hardware was functional, several improvements could be made in a second version of the PCB. These changes would improve measurement reliability, simplify testing and assembly, and make the subsystem easier to integrate with the rest of the Fill-A-Bot.

The final Version 1.0 measurement path is:

**Adafruit 4540 Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The following improvements would be considered for a Hardware V2.0 design.

## 1. Finalize the Amplifier Gain Before PCB Fabrication

One of the most important changes made during hardware testing was the second-stage amplifier gain.

The original schematic used:

**R9 = 1 kΩ**

**R10 = 39 kΩ**

This produced:

**G2 = 1 + (39 kΩ / 1 kΩ) = 40 V/V**

Combined with the first-stage gain of approximately 20.1 V/V, the original total gain was:

**G_TOTAL = 20.1 × 40 = 804 V/V**

During development, R10 was changed to:

**R10 = 18 kΩ**

The final second-stage gain became:

**G2 = 1 + (18 kΩ / 1 kΩ) = 19 V/V**

Therefore:

**G_TOTAL = 20.1 × 19 ≈ 382 V/V**

The lower gain provides significantly more analog output headroom and reduces the possibility of saturating the amplifier or microcontroller ADC input.

For Hardware V2.0, the schematic and PCB would be designed from the beginning with the final **18 kΩ R10** value.

This would eliminate the need for a component-value modification after PCB fabrication.

## 2. Improve Analog Signal Test Access

The load-cell signal is very small before amplification, which makes debugging the analog signal path important.

The current PCB includes several test points, including access to power and amplifier-related signals. These test points were useful during hardware verification.

For Hardware V2.0, additional clearly labeled test points would be placed directly at important stages of the measurement path:

- Load-cell A+
- Load-cell A−
- First amplifier-stage output
- Final amplifier output
- RB0 / ANB0 ADC input
- +5 V
- GND

This would make it easier to measure the signal at each stage and determine where a problem occurs.

The improved debugging path would be:

**Load Cell → Input Test Points → Stage 1 → Stage 1 Test Point → Stage 2 → ADC Test Point → PIC18F57Q43**

## 3. Improve Load-Cell Connector Labeling

The load cell uses four connections:

- E+
- E−
- A+
- A−

Correct wiring is important because reversing excitation or differential measurement connections can produce incorrect measurements or reverse the direction of the measured signal.

For Hardware V2.0, the PCB silkscreen would clearly identify all four load-cell connector positions directly next to the connector.

Additional markings could identify:

**E+ | E− | A+ | A−**

This would make assembly and troubleshooting easier and reduce the possibility of wiring the external load cell incorrectly.

## 4. Improve Team Connector Labeling

The team communication connector uses:

| **Pin** | **Signal** |
| ---: | --- |
| 1 | C1 |
| 2 | C0 |
| 3 | S1 |
| 4 | S0 |
| 5 | NC |
| 6 | NC |
| 7 | NC |
| 8 | GND |

For Hardware V2.0, these signal names would be printed more clearly on the PCB silkscreen near J5.

A clear Pin 1 indicator would also be added.

This would make it easier to verify ribbon-cable orientation and reduce the possibility of connecting the team cable backwards.

## 5. Improve Analog and Digital Layout Separation

The load-cell measurement begins as a very small differential analog signal, while the PIC18F57Q43 and team interface contain digital signals that can switch between LOW and HIGH states.

For Hardware V2.0, the PCB layout would provide greater physical separation between the sensitive load-cell amplifier circuitry and the digital communication traces.

The analog section would be grouped around:

- Load-cell connector
- MCP6004
- Gain-setting resistors
- Analog filtering
- ADC input

The digital section would be grouped around:

- PIC18F57Q43
- C1/C0
- S1/S0
- Status LED
- GPIO expansion

This separation could reduce unwanted electrical noise coupling into the low-level load-cell signal.

## 6. Improve Ground Routing

The current PCB uses a ground copper zone to provide a common ground connection.

For Hardware V2.0, the ground layout would be reviewed specifically around the analog amplifier and load-cell input circuitry.

Sensitive analog return paths would be kept short and direct, while digital return currents would be kept away from the low-level load-cell input where practical.

Additional ground vias could also be used where appropriate to improve the connection between ground regions.

This could improve measurement stability and reduce noise in the ADC reading.

## 7. Improve Power Regulation and Thermal Margin

The subsystem uses an L78M05CV linear regulator to convert the external input voltage to 5 V.

The final power budget estimated a design requirement of approximately:

**84.95 mA**

The estimated regulator dissipation is:

**0.340 W at 9 V input**

and:

**0.595 W at 12 V input**

The 12 V condition therefore produces significantly more heat.

For Hardware V2.0, one improvement would be to design the subsystem around a lower input voltage when possible or evaluate a more efficient voltage-regulation method.

A switching regulator could reduce the amount of input power converted directly into heat, especially when operating from the maximum input voltage.

## 8. Make Calibration Easier

The final system uses software to establish a zero reference and determine whether the measured load has crossed a programmed threshold.

For Hardware V2.0, calibration could be made easier by providing dedicated firmware support for recording ADC values with known weights.

For example, the user could:

1. Remove all weight and press TARE/ZERO.
2. Place a known calibration weight on the load cell.
3. Record the corresponding ADC measurement.
4. Calculate the ADC-counts-per-gram calibration value.
5. Store the calibration value for normal operation.

This would make the weight measurement more accurate than relying only on theoretical amplifier gain.

## 9. Add More Flexible Analog Gain Adjustment

The final hardware uses fixed resistor values to establish the amplifier gain.

For Hardware V2.0, the second amplifier stage could be designed to make gain adjustment easier.

Possible options include:

- Providing multiple resistor footprints
- Providing a jumper-selectable gain
- Adding a small calibration potentiometer where appropriate
- Designing around a final experimentally verified fixed gain before fabrication

This would make it easier to compensate for differences between theoretical and measured load-cell output.

## 10. Improve Overall Serviceability

A major goal of Hardware V2.0 would be to make the PCB easier to assemble, test, and repair.

Improvements would include:

- Clearer component labels
- Clear connector pin labels
- More accessible test points
- Better separation of analog and digital sections
- Clear Pin 1 indicators
- Finalized resistor values before fabrication
- Easier access to important power and measurement signals

These changes would reduce troubleshooting time and make the subsystem easier for another engineer to understand and maintain.

## Hardware V2.0 Summary

The original Liquid Amount Sensing PCB demonstrated the required signal path:

**Load Cell → MCP6004 → PIC18F57Q43**

and provided communication with the Fill-A-Bot main controller through:

**C1/C0 → PIC18F57Q43 → S1/S0**

The most important Hardware V2.0 improvements would be:

1. Design the PCB with the final **18 kΩ R10** and approximately **382 V/V gain** from the beginning.
2. Add and improve test points throughout the analog measurement path.
3. Improve load-cell and team-connector silkscreen labeling.
4. Improve separation between sensitive analog circuitry and digital signals.
5. Improve ground routing and analog return paths.
6. Evaluate improvements to the 5 V regulator for lower thermal dissipation.
7. Make calibration and gain adjustment easier.

These changes would preserve the basic architecture of the working subsystem while improving reliability, testability, calibration, and ease of integration.
