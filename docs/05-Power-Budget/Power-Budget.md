---
title: Power Budget
---

# Power Budget

## Overview

A power budget was created for the Fill-A-Bot Liquid Amount Sensing subsystem to estimate the current and power required by the components operating from the regulated 5 V supply.

The final power budget includes the PIC18F57Q43 Curiosity Nano, MCP6004-I/P analog amplifier, external Adafruit Industries 4540 1 kg load cell, status LED, tare/zero circuit, and Curiosity Nano external-power overhead.

A 25% design margin was added to the estimated operating current to provide additional capacity for component variation and operating conditions. The resulting design requirement was compared with the 500 mA fuse used to protect the subsystem.

The L78M05CV linear regulator was also evaluated at both the minimum 9 V input and maximum 12 V input to estimate regulator power dissipation.

## Final Power Budget

The final power budget is shown below.

![Final Liquid Amount Sensing Power Budget](Reynolds_EGR304_Power_Budget.png)

**Figure 1:** Final power budget for the Fill-A-Bot Liquid Amount Sensing subsystem.

## Current and Power Analysis

The estimated operating current of the subsystem is:

**I_TOTAL = 67.96 mA**

At the regulated 5 V supply, the estimated load power is:

**P = V × I**

**P = 5 V × 0.06796 A**

**P = 0.3398 W**

Therefore, the estimated subsystem load power is:

**339.8 mW**

The major loads included in the final power budget are:

| **Component** | **Voltage** | **Current** | **Power** |
| --- | ---: | ---: | ---: |
| PIC18F57Q43 Curiosity Nano | 5 V | 50 mA | 250 mW |
| MCP6004-I/P | 5 V | 0.4 mA | 2 mW |
| Adafruit 4540 1 kg Load Cell | 5 V | 15 mA | 75 mW |
| Status LED + R3 | 5 V | 1.96 mA | 9.8 mW |
| Tare/Zero Pull-up R4 | 5 V | 0.5 mA | 2.5 mW |
| Curiosity Nano External-Power Overhead | 5 V | 0.1 mA | 0.5 mW |
| **Estimated Total** | | **67.96 mA** | **339.8 mW** |

## Design Margin

A 25% design margin was added to the estimated operating current.

**Design Margin = 67.96 mA × 0.25**

**Design Margin = 16.99 mA**

The resulting design current requirement is:

**Design Requirement = 67.96 mA + 16.99 mA**

**Design Requirement = 84.95 mA**

## Fuse Capacity

The subsystem uses a **500 mA fuse** on the power input.

The remaining current margin is:

**Remaining Margin = 500 mA − 84.95 mA**

**Remaining Margin = 415.05 mA**

The final design requirement is therefore well below the 500 mA fuse rating.

## L78M05CV Thermal Analysis

Because the L78M05CV is a linear voltage regulator, the voltage difference between the input voltage and the regulated 5 V output is dissipated as heat.

Regulator power dissipation is estimated using:

**P_D = (V_IN − V_OUT) × I**

The design current including the 25% margin is:

**I = 84.95 mA = 0.08495 A**

### 9 V Input

At the minimum 9 V input:

**P_D = (9 V − 5 V) × 0.08495 A**

**P_D = 0.3398 W**

Therefore, the regulator is expected to dissipate approximately:

**0.340 W**

### 12 V Input

At the maximum 12 V input:

**P_D = (12 V − 5 V) × 0.08495 A**

**P_D = 0.59465 W**

Therefore, the regulator is expected to dissipate approximately:

**0.595 W**

The 12 V input condition produces the greatest estimated regulator dissipation and represents the worst-case thermal condition evaluated in the power budget.

## Thermal Budget Summary

| **Condition** | **Input Voltage** | **Output Voltage** | **Design Current** | **Regulator Dissipation** |
| --- | ---: | ---: | ---: | ---: |
| Minimum Input | 9 V | 5 V | 0.08495 A | 0.3398 W |
| Maximum Input | 12 V | 5 V | 0.08495 A | 0.59465 W |

## Design Impact of the Power Budget

The power budget was used to verify that the selected power system could support the final Liquid Amount Sensing subsystem.

The estimated operating current is **67.96 mA**. After including the 25% design margin, the design requirement is **84.95 mA**.

This remains substantially below the **500 mA fuse rating**, leaving approximately **415.05 mA of remaining current margin**.

The analysis shows that current capacity is not the primary limitation of the power system. The larger consideration is the heat dissipated by the L78M05CV as the input voltage increases.

The regulator is estimated to dissipate approximately **0.340 W at a 9 V input** and **0.595 W at a 12 V input**.

Operating closer to the lower end of the 9–12 V input range reduces regulator power dissipation.

## Conclusions

The final Liquid Amount Sensing subsystem has an estimated operating current of **67.96 mA** and an estimated load power of **339.8 mW** at 5 V.

After applying a 25% design margin, the design current requirement is **84.95 mA**.

This is substantially below the **500 mA fuse limit**, leaving approximately **415.05 mA of current margin**.

The L78M05CV is expected to dissipate approximately **0.340 W at 9 V input** and **0.595 W at 12 V input**.

Based on these calculations, the selected power system provides sufficient current capacity for the final Liquid Amount Sensing subsystem.

## Resources

The complete final power budget is available below:

- [Download the Final Power Budget PDF](Reynolds_EGR304_Power_Budget.pdf)
- [Download the Final Power Budget Excel Spreadsheet](Reynolds_EGR304_Power_Budget.xlsx)
