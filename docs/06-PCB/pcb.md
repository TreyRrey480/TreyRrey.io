---
title: PCB Design
---

# PCB Design

## Final PCB Layout

The Liquid Amount Sensing subsystem was implemented as a two-layer printed circuit board using KiCad.

The final PCB contains the PIC18F57Q43 Curiosity Nano, MCP6004 load-cell amplifier circuitry, 5 V power regulation, load-cell interface, team communication connector, tare/zero pushbutton, status LED, GPIO expansion header, and multiple test points.

![Final Liquid Amount Sensing PCB](Reynolds_EGR304_Subsystem_PCB.png)

**Figure 1:** Final routed PCB layout for the Fill-A-Bot Liquid Amount Sensing subsystem.

A PDF version of the final PCB layout is also available:

[Download the Final PCB Layout PDF](Reynolds_EGR304_Subsystem_PCB.pdf)

## 3D PCB Views

The following 3D views show the physical component placement and board layout of the Liquid Amount Sensing subsystem.

### Front 3D View

![Liquid Amount Sensing PCB Front 3D View](Reynolds_EGR304_Subsystem_PCB_3D_Front.png)

**Figure 2:** Front 3D view of the Liquid Amount Sensing PCB.

[Download the Front 3D View PDF](Reynolds_EGR304_Subsystem_PCB_3D_Front.pdf)

### Back 3D View

![Liquid Amount Sensing PCB Back 3D View](Reynolds_EGR304_Subsystem_PCB_3D_Back.png)

**Figure 3:** Back 3D view of the Liquid Amount Sensing PCB.

[Download the Back 3D View PDF](Reynolds_EGR304_Subsystem_PCB_3D_Back.pdf)

## Physical PCB

The physical Liquid Amount Sensing PCB was documented before component population and again after final assembly and hardware testing.

### Raw PCB

The following images show the manufactured PCB before components were installed.

![Raw Liquid Amount Sensing PCB Front](Reynolds_EGR304_Raw_PCB_Front.jpg)

**Figure 4:** Front of the manufactured Liquid Amount Sensing PCB before component population.

![Raw Liquid Amount Sensing PCB Back](Reynolds_EGR304_Raw_PCB_Back.jpg)

**Figure 5:** Back of the manufactured Liquid Amount Sensing PCB before component population.

The raw PCB shows the fabricated copper routing, plated through-holes, component footprints, silkscreen markings, and board identification.

### Final Populated PCB

The following images show the completed Liquid Amount Sensing PCB after component installation, soldering, and hardware testing.

![Final Liquid Amount Sensing PCB Front](Reynolds_EGR304_Final_PCB_Front.jpg)

**Figure 6:** Front of the final populated Liquid Amount Sensing PCB with the external load cell connected.

![Final Liquid Amount Sensing PCB Back](Reynolds_EGR304_Final_PCB_Back.jpg)

**Figure 7:** Back of the final populated Liquid Amount Sensing PCB showing the soldered through-hole connections.

The completed PCB includes the PIC18F57Q43 Curiosity Nano, MCP6004 analog amplifier, power circuitry, team communication connector, tare/zero pushbutton, status LED, test points, and external load-cell connection.

The final assembled hardware uses **R10 = 18 kΩ**.

The second-stage amplifier gain is:

**G2 = 1 + (18 kΩ / 1 kΩ)**

**G2 = 19 V/V**

With the first-stage gain of approximately **20.1 V/V**, the final total analog gain is:

**G_TOTAL = 20.1 × 19**

**G_TOTAL ≈ 382 V/V**

## Design Rule Check

The final PCB was checked using the KiCad Design Rules Checker.

The final DRC results were:

- **0 violations**
- **0 unconnected items**
- **0 schematic parity errors**

These results confirm that the final PCB layout contains no remaining KiCad design-rule violations or unrouted electrical connections.

## PCB Features

The final PCB includes:

- Two-layer PCB construction
- Through-hole components
- Front and back copper routing
- Ground copper zones
- PIC18F57Q43 Curiosity Nano
- MCP6004 analog load-cell amplifier
- L78M05CV 5 V voltage regulator
- 500 mA input fuse
- External load-cell connector
- Fill-A-Bot team communication connector
- Tare/zero pushbutton
- Status LED
- GPIO expansion header
- Multiple test points
- Silkscreen component references
- Board identification markings

## PCB Routing

The PCB uses both the front and back copper layers for signal routing.

A ground copper zone is used to provide a low-impedance common ground connection across the PCB. The board was routed with consideration for the analog load-cell signal path, power distribution, digital communication signals, and accessibility of the through-hole components.

The load-cell amplifier components are grouped near the load-cell connector and MCP6004. The PIC18F57Q43 Curiosity Nano is positioned near the center of the PCB to provide access to the analog, digital communication, status, and control circuitry.

## ECAD Project

The complete final KiCad ECAD project is provided below.

The archive contains the KiCad project files required to open, inspect, and edit the final Liquid Amount Sensing subsystem design.

[Download the Final Liquid Amount Sensing ECAD Project](TReynolds_Liquid_Amount_Sensing_ECAD_Final.zip)

## Manufacturing Files

The final Gerber and drill files are provided as a ZIP archive for PCB manufacturing and fabrication verification.

The manufacturing package contains the copper, solder mask, silkscreen, board outline, and drill information generated from the final KiCad PCB.

[Download the Final Gerber Files](TReynolds_Liquid_Amount_Sensing_Gerbers_Final.zip)

## Final Design Summary

The final PCB implements the complete Fill-A-Bot Liquid Amount Sensing subsystem on a two-layer printed circuit board.

The PCB provides the electrical connections required for:

- Load-cell measurement
- Analog signal amplification
- PIC18F57Q43 processing
- 5 V regulated power
- Fill-A-Bot subsystem communication
- Tare/zero control
- Status indication
- Testing and debugging

The final signal path is:

**Adafruit Industries 4540 1 kg Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43**

The final MCP6004 amplifier has a total gain of approximately:

**382 V/V**

The final KiCad Design Rules Check reports **0 violations, 0 unconnected items, and 0 schematic parity errors**.

The final PCB documentation includes the routed PCB layout, front and back 3D views, photographs of the raw manufactured PCB, photographs of the final populated PCB, the complete KiCad ECAD project, and the final Gerber manufacturing package.
