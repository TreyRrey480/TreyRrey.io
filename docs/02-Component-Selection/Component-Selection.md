---
title: Component Selection
---

# Component Selection

**Individual Subsystem: Liquid Amount Sensing**

The Liquid Amount Sensing subsystem measures the amount of liquid in the Fill-A-Bot using an external load cell.

A load cell produces a very small differential analog voltage. The final subsystem uses an MCP6004 analog amplifier to increase this signal before it is measured by the internal ADC of the PIC18F57Q43 Curiosity Nano.

The final measurement path is:

**Adafruit 4540 1 kg Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

The following sections document the components considered during development and the components used in the final subsystem.

## Load Cell Selection

*Table 1: Load cell component selection*

**Load Cell / Weight Sensor**

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](loadcell_soldered_555026.png)<br>**Option 1**<br>Soldered Electronics 555026 / 100382<br>1 kg Load Cell<br>$15.96/each<br>[Link to product](https://www.digikey.com/en/products/detail/soldered-electronics/555026/29271488) | * 1 kg maximum load is appropriate for the liquid container<br>* Operates from 5 V to 10 V<br>* 2 ±0.1 mV/V output sensitivity<br>* Wheatstone bridge design works with analog amplification<br>* Detailed electrical characteristics are available | * More expensive than the Adafruit option<br>* Requires amplification of the small differential output<br>* Requires calibration |
| ![](loadcell_adafruit_4540.png)<br>**Option 2**<br>Adafruit Industries 4540<br>1 kg Load Cell<br>$3.95/each<br>[Link to product](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4540/12323569) | * 1 kg measurement range is appropriate for the project<br>* Lowest-cost load cell of the three options<br>* Compact load-cell design | * Requires an external amplifier/ADC<br>* Requires calibration before accurate measurements can be made<br>* Less detailed electrical documentation |
| ![](loadcell_seeed_314990000.png)<br>**Option 3**<br>Seeed Technology 314990000<br>0-500 g Load Cell<br>$17.00/each<br>[Link to product](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/314990000/5488115) | * Designed for electronic weighing applications<br>* Recommended 5 V excitation matches the subsystem supply<br>* 0.5 ±0.1 mV/V output sensitivity<br>* ±0.05% full-scale nonlinearity | * Maximum capacity is only 500 g<br>* Container plus liquid could exceed the 500 g limit<br>* Most expensive load-cell option<br>* Requires an external amplifier/ADC |

**Final Choice: Option 2 — Adafruit Industries 4540 1 kg Load Cell**

**Rationale:** The Adafruit Industries 4540 1 kg load cell was used in the final subsystem because its 1 kg measurement range is appropriate for the Fill-A-Bot liquid container and it provides a compact, low-cost solution for measuring liquid weight. The load cell operates with the subsystem's 5 V excitation and produces a small differential analog output that is amplified by the MCP6004 circuitry before being measured by the PIC18F57Q43 internal ADC.

The load cell is external to the Liquid Amount Sensing PCB and connects to the board through the 4-position load-cell connector using:

- **E+** — Positive excitation
- **E−** — Negative excitation
- **A+** — Positive differential output
- **A−** — Negative differential output

## Analog Amplifier Selection

Several approaches were considered for amplifying and measuring the small differential output of the load cell.

### Alternatives Considered

The HX711, NAU7802, and ADS1232 were originally considered because they combine analog amplification with high-resolution analog-to-digital conversion.

| **Solution** | **Pros** | **Cons** |
| --- | --- | --- |
| ![](adc_hx711_13879.png)<br>**HX711 Load Cell Amplifier** | * 24-bit ADC designed for weigh scales<br>* Built-in programmable gain amplifier<br>* Commonly used with load cells<br>* Complete breakout board simplifies prototyping | * Breakout board is not ideal for direct integration into the final PCB<br>* Requires separate digital communication with the PIC<br>* Additional software interface required |
| ![](adc_nau7802.png)<br>**NAU7802KGI** | * 24-bit sigma-delta ADC<br>* Programmable gain amplifier<br>* Designed for bridge sensors<br>* Digital interface to the microcontroller | * Requires additional digital interface and configuration<br>* Adds software complexity<br>* Was not used in the final hardware |
| ![](adc_ads1232.png)<br>**ADS1232** | * 24-bit ADC designed for bridge sensors<br>* Low-noise programmable gain amplifier<br>* High measurement resolution | * Surface-mount package is more difficult to prototype<br>* Additional support circuitry required<br>* More complex than required for the final implementation |

These devices were considered during the initial design process but were not used in the completed subsystem.

## Final Amplifier Selection

![MCP6004 Analog Amplifier](amplifier_mcp6004.png)

**Figure 1:** MCP6004-I/P quad operational amplifier used in the final Liquid Amount Sensing subsystem.

**Final Choice: Microchip Technology MCP6004-I/P**

The final subsystem uses an **MCP6004-I/P quad operational amplifier** instead of a dedicated load-cell ADC.

The MCP6004 was selected because:

- It can operate from the subsystem's 5 V supply.
- It contains four operational amplifiers in one IC.
- It is available in a through-hole 14-PDIP package.
- It provides rail-to-rail output operation.
- It allows the load-cell signal to be amplified before using the PIC18F57Q43 internal ADC.
- The through-hole package is convenient for PCB assembly and testing.
- The amplifier circuit can be adjusted using external resistor values.

The final implementation uses two MCP6004 amplifier stages.

### Amplifier Gain

The first amplifier stage provides approximately:

**Stage 1 Gain = 20.1 V/V**

The second amplifier stage uses:

- **R9 = 1 kΩ**
- **R10 = 18 kΩ**

The second-stage non-inverting gain is:

**G2 = 1 + (R10 / R9)**

**G2 = 1 + (18 kΩ / 1 kΩ)**

**G2 = 19 V/V**

The approximate total gain is:

**G_TOTAL = G1 × G2**

**G_TOTAL = 20.1 × 19**

**G_TOTAL ≈ 382 V/V**

The amplified output from the MCP6004 is labeled **Load_Cell** and connects directly to the PIC18F57Q43 analog input.

The final analog path is:

**Adafruit 4540 Load Cell A+/A− → MCP6004 → Load_Cell → RB0 / ANB0 → PIC18F57Q43 ADC**

## Pin Table

*Table 2: Final Liquid Amount Sensing subsystem pin connections*

| **Component** | **Pin / Signal** | **Connection** | **Purpose** |
| --- | --- | --- | --- |
| Adafruit 4540 Load Cell | E+ | +5 V | Positive bridge excitation |
| Adafruit 4540 Load Cell | E− | GND | Negative bridge excitation |
| Adafruit 4540 Load Cell | A+ | MCP6004 amplifier input | Positive differential load-cell signal |
| Adafruit 4540 Load Cell | A− | MCP6004 amplifier input | Negative differential load-cell signal |
| MCP6004 | A+ / A− inputs | Load-cell connector | Receives differential load-cell signal |
| MCP6004 | Load_Cell output | PIC RB0 / ANB0 | Amplified analog measurement |
| PIC18F57Q43 | RB0 / ANB0 | Load_Cell | ADC input |
| PIC18F57Q43 | RA3 | Team connector Pin 1 — C1 | Weight-command bit 1 input |
| PIC18F57Q43 | RA4 | Team connector Pin 2 — C0 | Weight-command bit 0 input |
| PIC18F57Q43 | RE2 | Team connector Pin 3 — S1 | Weight-status bit 1 output |
| PIC18F57Q43 | RC7 | Team connector Pin 4 — S0 | Weight-status bit 0 output |
| PIC18F57Q43 | RA0 | SW1 TARE/ZERO | Tare/zero pushbutton input |
| PIC18F57Q43 | RC1 | R3 → LED1 | Status LED output |
| Team Connector | Pin 5 | NC | Unused |
| Team Connector | Pin 6 | NC | Unused |
| Team Connector | Pin 7 | NC | Unused |
| Team Connector | Pin 8 | GND | Common ground between subsystem boards |

## Microcontroller Configuration

The Liquid Amount Sensing subsystem uses a Microchip PIC18F57Q43 Curiosity Nano for analog measurement, local control, and communication with the Fill-A-Bot main controller.

The final MCC pin configuration is shown below.

![PIC18F57Q43 Final MCC Pin Configuration](MCC-Pin-Configuration-Final.png)

**Figure 2:** Final MCC configuration used by the Liquid Amount Sensing subsystem.

The important final pin assignments are:

| **PIC Pin** | **Configuration** | **Connected Function** |
| --- | --- | --- |
| RB0 / ANB0 | Analog input | Amplified Load_Cell signal |
| RA0 | Digital input | TARE/ZERO pushbutton |
| RA3 | Digital input | C1 weight-command bit 1 |
| RA4 | Digital input | C0 weight-command bit 0 |
| RC1 | Digital output | Status LED |
| RC7 | Digital output | S0 weight-status bit 0 |
| RE2 | Digital output | S1 weight-status bit 1 |
| RD0 | Digital output | GPIO1 expansion |
| RD1 | Digital output | GPIO2 expansion |
| RD2 | Digital output | GPIO3 expansion |
| RD3 | Digital output | GPIO4 expansion |

The amplified analog signal is connected to **RB0 / ANB0**, which is configured as an ADC input.

This eliminates the need for the separate SDIO, SCLK, and DRDY interface that was part of the earlier NAU7802 design.

## Team Interface

The Liquid Amount Sensing subsystem communicates with the Fill-A-Bot main controller using a four-wire direct digital interface.

The final team connector is:

| **Connector Pin** | **Signal** | **Direction** |
| --- | --- | --- |
| Pin 1 | C1 | Main Controller → Liquid Amount Sensing |
| Pin 2 | C0 | Main Controller → Liquid Amount Sensing |
| Pin 3 | S1 | Liquid Amount Sensing → Main Controller |
| Pin 4 | S0 | Liquid Amount Sensing → Main Controller |
| Pin 5 | NC | Unused |
| Pin 6 | NC | Unused |
| Pin 7 | NC | Unused |
| Pin 8 | GND | Common ground |

### Weight Commands

C1 and C0 allow the main controller to select one of four weight targets.

| **C1 C0** | **Target** |
| --- | --- |
| 00 | 100 g |
| 01 | 200 g |
| 10 | 300 g |
| 11 | 400 g |

The command path is:

**Main Controller → C1/C0 → RA3/RA4 → PIC18F57Q43**

### Weight Status

S1 and S0 allow the Liquid Amount Sensing subsystem to report its current state.

| **S1 S0** | **Status** |
| --- | --- |
| 00 | Not ready |
| 01 | Below target |
| 10 | Target reached |
| 11 | Error |

The status path is:

**PIC18F57Q43 → RE2/RC7 → S1/S0 → Main Controller**

Pin 8 provides the common ground connection required for reliable digital communication between the subsystem boards.

## Final Component Selection Summary

The final sensing architecture differs from the original design considered during the early component-selection process.

The completed subsystem uses:

- **Adafruit Industries 4540 1 kg load cell**
- **MCP6004-I/P quad operational amplifier**
- **PIC18F57Q43 Curiosity Nano internal ADC**
- **RB0 / ANB0 analog measurement input**
- **RA3 / RA4 command inputs**
- **RE2 / RC7 status outputs**
- **RA0 tare/zero input**
- **RC1 status LED output**

The final measurement path is:

**Adafruit 4540 Load Cell → MCP6004 Analog Amplifier → Load_Cell → RB0 / ANB0 → PIC18F57Q43**

The MCP6004 provides approximately **382 V/V total gain**, allowing the small differential load-cell signal to be measured using the PIC18F57Q43 internal ADC.

This final architecture reduces the need for a separate load-cell ADC communication interface while providing the amplification required for the Liquid Amount Sensing subsystem.
