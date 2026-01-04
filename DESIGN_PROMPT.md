# RetroShield Level Shifter Shield - Comprehensive Design Specification

## Overview

Design a bidirectional level shifter shield PCB that interfaces between 3.3V Arduino boards (Arduino Due, Arduino Giga R1 WiFi) and the 5V RetroShield Z80. The shield stacks between the Arduino and RetroShield, shifting all 32 signals between 3.3V and 5V logic levels.

---

## Board Dimensions and Form Factor

### Physical Dimensions
- **Width:** 53.34 mm (2.1 inches)
- **Length:** 101.6 mm (4.0 inches)
- **Thickness:** 1.6 mm (standard PCB)
- **Corner Radius:** 3.0 mm on all corners

### Mounting Holes
- **4 mounting holes** matching Arduino Mega/Due pattern
- **Hole diameter:** 3.2 mm (for M3 screws)
- **Hole positions (from bottom-left corner):**
  - Hole 1: X=15.24 mm, Y=2.54 mm
  - Hole 2: X=90.17 mm, Y=2.54 mm
  - Hole 3: X=66.04 mm, Y=35.56 mm
  - Hole 4: X=96.52 mm, Y=35.56 mm

### Layer Stack
- **2-layer PCB**
- **Top layer:** Signal traces, component placement
- **Bottom layer:** Ground plane, power distribution

---

## Header Connectors

### Bottom Headers (Male) - Connect to Arduino
These headers point DOWN and plug into the Arduino Due/Giga R1.

| Header | Pins | Pitch | Position | Arduino Connection |
|--------|------|-------|----------|-------------------|
| J1 | 2x18 (36 pins) | 2.54mm | Right side | Digital pins 22-53 |
| J2 | 1x8 | 2.54mm | Top-left | Power header (5V, 3.3V, GND, VIN, etc.) |
| J3 | 1x8 | 2.54mm | Bottom-left | Analog pins A0-A7 (passed through) |
| J4 | 1x10 | 2.54mm | Top-right | Digital pins 0-7 (passed through) |
| J5 | 1x8 | 2.54mm | Mid-right | Digital pins 8-13 + GND + AREF (passed through) |

### Top Headers (Female) - RetroShield Plugs In
These headers point UP and receive the RetroShield Z80.

| Header | Pins | Pitch | Position | RetroShield Connection |
|--------|------|-------|----------|----------------------|
| J6 | 2x18 (36 pins) | 2.54mm | Right side | Digital pins 22-53 (level shifted) |
| J7 | 1x8 | 2.54mm | Top-left | Power header |
| J8 | 1x8 | 2.54mm | Bottom-left | Analog pins (passed through) |
| J9 | 1x10 | 2.54mm | Top-right | Digital pins 0-7 (passed through) |
| J10 | 1x8 | 2.54mm | Mid-right | Digital pins 8-13 + GND + AREF (passed through) |

**Note:** Only pins 22-53 pass through level shifters. All other pins are directly connected top-to-bottom (pass-through).

---

## Integrated Circuits

### U1: TXB0108PWR - Address Bus Low (A0-A7)
**Package:** TSSOP-20 (4.4mm x 6.5mm body, 0.65mm pitch)

| Pin | Name | Connection |
|-----|------|------------|
| 1 | VCCA | 5V rail |
| 2 | A1 | J6 pin 22 (RetroShield A0) |
| 3 | A2 | J6 pin 23 (RetroShield A1) |
| 4 | A3 | J6 pin 24 (RetroShield A2) |
| 5 | A4 | J6 pin 25 (RetroShield A3) |
| 6 | A5 | J6 pin 26 (RetroShield A4) |
| 7 | A6 | J6 pin 27 (RetroShield A5) |
| 8 | A7 | J6 pin 28 (RetroShield A6) |
| 9 | A8 | J6 pin 29 (RetroShield A7) |
| 10 | OE | 5V rail (always enabled) |
| 11 | GND | Ground |
| 12 | B8 | J1 pin 29 (Arduino pin 29) |
| 13 | B7 | J1 pin 28 (Arduino pin 28) |
| 14 | B6 | J1 pin 27 (Arduino pin 27) |
| 15 | B5 | J1 pin 26 (Arduino pin 26) |
| 16 | B4 | J1 pin 25 (Arduino pin 25) |
| 17 | B3 | J1 pin 24 (Arduino pin 24) |
| 18 | B2 | J1 pin 23 (Arduino pin 23) |
| 19 | B1 | J1 pin 22 (Arduino pin 22) |
| 20 | VCCB | 3.3V rail |

### U2: TXB0108PWR - Address Bus High (A8-A15)
**Package:** TSSOP-20

| Pin | Name | Connection |
|-----|------|------------|
| 1 | VCCA | 5V rail |
| 2 | A1 | J6 pin 30 (RetroShield A8) |
| 3 | A2 | J6 pin 31 (RetroShield A9) |
| 4 | A3 | J6 pin 32 (RetroShield A10) |
| 5 | A4 | J6 pin 33 (RetroShield A11) |
| 6 | A5 | J6 pin 34 (RetroShield A12) |
| 7 | A6 | J6 pin 35 (RetroShield A13) |
| 8 | A7 | J6 pin 36 (RetroShield A14) |
| 9 | A8 | J6 pin 37 (RetroShield A15) |
| 10 | OE | 5V rail |
| 11 | GND | Ground |
| 12 | B8 | J1 pin 37 (Arduino pin 37) |
| 13 | B7 | J1 pin 36 (Arduino pin 36) |
| 14 | B6 | J1 pin 35 (Arduino pin 35) |
| 15 | B5 | J1 pin 34 (Arduino pin 34) |
| 16 | B4 | J1 pin 33 (Arduino pin 33) |
| 17 | B3 | J1 pin 32 (Arduino pin 32) |
| 18 | B2 | J1 pin 31 (Arduino pin 31) |
| 19 | B1 | J1 pin 30 (Arduino pin 30) |
| 20 | VCCB | 3.3V rail |

### U3: TXB0108PWR - Data Bus (D0-D7)
**Package:** TSSOP-20

| Pin | Name | Connection |
|-----|------|------------|
| 1 | VCCA | 5V rail |
| 2 | A1 | J6 pin 42 (RetroShield D0) |
| 3 | A2 | J6 pin 43 (RetroShield D1) |
| 4 | A3 | J6 pin 44 (RetroShield D2) |
| 5 | A4 | J6 pin 45 (RetroShield D3) |
| 6 | A5 | J6 pin 46 (RetroShield D4) |
| 7 | A6 | J6 pin 47 (RetroShield D5) |
| 8 | A7 | J6 pin 48 (RetroShield D6) |
| 9 | A8 | J6 pin 49 (RetroShield D7) |
| 10 | OE | 5V rail |
| 11 | GND | Ground |
| 12 | B8 | J1 pin 49 (Arduino pin 49) |
| 13 | B7 | J1 pin 48 (Arduino pin 48) |
| 14 | B6 | J1 pin 47 (Arduino pin 47) |
| 15 | B5 | J1 pin 46 (Arduino pin 46) |
| 16 | B4 | J1 pin 45 (Arduino pin 45) |
| 17 | B3 | J1 pin 44 (Arduino pin 44) |
| 18 | B2 | J1 pin 43 (Arduino pin 43) |
| 19 | B1 | J1 pin 42 (Arduino pin 42) |
| 20 | VCCB | 3.3V rail |

### U4: TXB0108PWR - Control Signals
**Package:** TSSOP-20

| Pin | Name | Connection | Signal | Direction |
|-----|------|------------|--------|-----------|
| 1 | VCCA | 5V rail | - | - |
| 2 | A1 | J6 pin 38 | /RESET | Output to Z80 |
| 3 | A2 | J6 pin 39 | /IORQ | Input from Z80 |
| 4 | A3 | J6 pin 40 | /WR | Input from Z80 |
| 5 | A4 | J6 pin 41 | /MREQ | Input from Z80 |
| 6 | A5 | J6 pin 50 | /INT | Output to Z80 |
| 7 | A6 | J6 pin 51 | /NMI | Output to Z80 |
| 8 | A7 | J6 pin 52 | CLK | Output to Z80 |
| 9 | A8 | J6 pin 53 | /RD | Input from Z80 |
| 10 | OE | 5V rail | - | - |
| 11 | GND | Ground | - | - |
| 12 | B8 | J1 pin 53 | /RD | - |
| 13 | B7 | J1 pin 52 | CLK | - |
| 14 | B6 | J1 pin 51 | /NMI | - |
| 15 | B5 | J1 pin 50 | /INT | - |
| 16 | B4 | J1 pin 41 | /MREQ | - |
| 17 | B3 | J1 pin 40 | /WR | - |
| 18 | B2 | J1 pin 39 | /IORQ | - |
| 19 | B1 | J1 pin 38 | /RESET | - |
| 20 | VCCB | 3.3V rail | - | - |

---

## Passive Components

### Decoupling Capacitors

| Ref | Value | Package | Location | Connection |
|-----|-------|---------|----------|------------|
| C1 | 100nF | 0603 | Near U1 pin 1 | VCCA to GND |
| C2 | 100nF | 0603 | Near U1 pin 20 | VCCB to GND |
| C3 | 100nF | 0603 | Near U2 pin 1 | VCCA to GND |
| C4 | 100nF | 0603 | Near U2 pin 20 | VCCB to GND |
| C5 | 100nF | 0603 | Near U3 pin 1 | VCCA to GND |
| C6 | 100nF | 0603 | Near U3 pin 20 | VCCB to GND |
| C7 | 100nF | 0603 | Near U4 pin 1 | VCCA to GND |
| C8 | 100nF | 0603 | Near U4 pin 20 | VCCB to GND |
| C9 | 10µF | 0805 | Near power input | 5V to GND (bulk) |
| C10 | 10µF | 0805 | Near power input | 3.3V to GND (bulk) |

**Capacitor Specifications:**
- 100nF caps: Ceramic, X7R or X5R dielectric, 16V or higher rating
- 10µF caps: Ceramic, X5R dielectric, 10V or higher rating

### Resistors (Optional but Recommended)

| Ref | Value | Package | Location | Purpose |
|-----|-------|---------|----------|---------|
| R1 | 10kΩ | 0603 | Near U4 | Pull-up for /RESET line |
| R2 | 10kΩ | 0603 | Near U4 | Pull-up for /INT line |
| R3 | 10kΩ | 0603 | Near U4 | Pull-up for /NMI line |

---

## Complete Signal Mapping Table

### Level-Shifted Signals (Through TXB0108)

| Arduino Pin | Signal Name | Z80 Function | IC | IC Pin (B) | IC Pin (A) | RetroShield Pin |
|-------------|-------------|--------------|-----|------------|------------|-----------------|
| 22 | A0 | Address bit 0 | U1 | B1 (19) | A1 (2) | 22 |
| 23 | A1 | Address bit 1 | U1 | B2 (18) | A2 (3) | 23 |
| 24 | A2 | Address bit 2 | U1 | B3 (17) | A3 (4) | 24 |
| 25 | A3 | Address bit 3 | U1 | B4 (16) | A4 (5) | 25 |
| 26 | A4 | Address bit 4 | U1 | B5 (15) | A5 (6) | 26 |
| 27 | A5 | Address bit 5 | U1 | B6 (14) | A6 (7) | 27 |
| 28 | A6 | Address bit 6 | U1 | B7 (13) | A7 (8) | 28 |
| 29 | A7 | Address bit 7 | U1 | B8 (12) | A8 (9) | 29 |
| 30 | A8 | Address bit 8 | U2 | B1 (19) | A1 (2) | 30 |
| 31 | A9 | Address bit 9 | U2 | B2 (18) | A2 (3) | 31 |
| 32 | A10 | Address bit 10 | U2 | B3 (17) | A3 (4) | 32 |
| 33 | A11 | Address bit 11 | U2 | B4 (16) | A4 (5) | 33 |
| 34 | A12 | Address bit 12 | U2 | B5 (15) | A5 (6) | 34 |
| 35 | A13 | Address bit 13 | U2 | B6 (14) | A6 (7) | 35 |
| 36 | A14 | Address bit 14 | U2 | B7 (13) | A7 (8) | 36 |
| 37 | A15 | Address bit 15 | U2 | B8 (12) | A8 (9) | 37 |
| 38 | /RESET | CPU Reset | U4 | B1 (19) | A1 (2) | 38 |
| 39 | /IORQ | I/O Request | U4 | B2 (18) | A2 (3) | 39 |
| 40 | /WR | Write | U4 | B3 (17) | A3 (4) | 40 |
| 41 | /MREQ | Memory Request | U4 | B4 (16) | A4 (5) | 41 |
| 42 | D0 | Data bit 0 | U3 | B1 (19) | A1 (2) | 42 |
| 43 | D1 | Data bit 1 | U3 | B2 (18) | A2 (3) | 43 |
| 44 | D2 | Data bit 2 | U3 | B3 (17) | A3 (4) | 44 |
| 45 | D3 | Data bit 3 | U3 | B4 (16) | A4 (5) | 45 |
| 46 | D4 | Data bit 4 | U3 | B5 (15) | A5 (6) | 46 |
| 47 | D5 | Data bit 5 | U3 | B6 (14) | A6 (7) | 47 |
| 48 | D6 | Data bit 6 | U3 | B7 (13) | A7 (8) | 48 |
| 49 | D7 | Data bit 7 | U3 | B8 (12) | A8 (9) | 49 |
| 50 | /INT | Interrupt | U4 | B5 (15) | A5 (6) | 50 |
| 51 | /NMI | Non-Maskable Int | U4 | B6 (14) | A6 (7) | 51 |
| 52 | CLK | Clock | U4 | B7 (13) | A7 (8) | 52 |
| 53 | /RD | Read | U4 | B8 (12) | A8 (9) | 53 |

### Pass-Through Signals (Directly Connected, No Level Shifting)

| Header Pin | Signal | Notes |
|------------|--------|-------|
| 0-21 | Digital 0-21 | Not used by RetroShield |
| A0-A15 | Analog inputs | Directly connected |
| 5V | Power | Connected to both headers |
| 3.3V | Power | Connected to both headers |
| GND | Ground | Connected to both headers |
| VIN | Voltage input | Directly connected |
| RESET | Board reset | Directly connected |

---

## Power Distribution

### Power Rails

| Rail | Voltage | Source | Connections |
|------|---------|--------|-------------|
| VCCA | 5V | Arduino 5V pin | U1-U4 pin 1, U1-U4 pin 10 (OE), C1/C3/C5/C7, C9 |
| VCCB | 3.3V | Arduino 3.3V pin | U1-U4 pin 20, C2/C4/C6/C8, C10 |
| GND | 0V | Arduino GND | U1-U4 pin 11, All capacitors, Bottom layer plane |

### Power Consumption Estimate

| Component | Current (typ) | Current (max) |
|-----------|---------------|---------------|
| TXB0108 x4 | 4 µA | 40 µA |
| Total | ~20 µA | ~200 µA |

Power consumption is negligible - the TXB0108 is extremely low power.

---

## PCB Design Rules

### Trace Widths

| Net Type | Width | Notes |
|----------|-------|-------|
| Signal | 0.25 mm (10 mil) | All level-shifted signals |
| Power | 0.5 mm (20 mil) | 3.3V, 5V rails |
| Ground | 0.5 mm (20 mil) | Or use ground plane |

### Spacing

| Parameter | Value |
|-----------|-------|
| Trace-to-trace | 0.2 mm (8 mil) minimum |
| Trace-to-pad | 0.2 mm (8 mil) minimum |
| Trace-to-via | 0.2 mm (8 mil) minimum |
| Pad-to-pad | 0.2 mm (8 mil) minimum |

### Vias

| Parameter | Value |
|-----------|-------|
| Via drill | 0.3 mm |
| Via pad | 0.6 mm |
| Via annular ring | 0.15 mm minimum |

### Component Placement

1. Place TXB0108 ICs in a row near the 2x18 header
2. Place decoupling capacitors within 3mm of IC power pins
3. Keep signal traces as short as possible
4. Route VCCB (3.3V) traces on top layer
5. Use bottom layer as ground plane where possible

---

## Schematic Netlist Summary

### Net Names and Connections

```
Net: 5V
  - J2.5V (Arduino 5V)
  - J7.5V (RetroShield 5V)
  - U1.VCCA (pin 1)
  - U1.OE (pin 10)
  - U2.VCCA (pin 1)
  - U2.OE (pin 10)
  - U3.VCCA (pin 1)
  - U3.OE (pin 10)
  - U4.VCCA (pin 1)
  - U4.OE (pin 10)
  - C1.+ C3.+ C5.+ C7.+ C9.+

Net: 3V3
  - J2.3V3 (Arduino 3.3V)
  - J7.3V3 (RetroShield 3.3V)
  - U1.VCCB (pin 20)
  - U2.VCCB (pin 20)
  - U3.VCCB (pin 20)
  - U4.VCCB (pin 20)
  - C2.+ C4.+ C6.+ C8.+ C10.+

Net: GND
  - J2.GND (all Arduino GND pins)
  - J7.GND (all RetroShield GND pins)
  - U1.GND (pin 11)
  - U2.GND (pin 11)
  - U3.GND (pin 11)
  - U4.GND (pin 11)
  - C1-C10 negative terminals
  - Bottom layer ground plane

Net: A0_3V3
  - J1.22 (Arduino pin 22)
  - U1.B1 (pin 19)

Net: A0_5V
  - J6.22 (RetroShield pin 22)
  - U1.A1 (pin 2)

[... Similar for all 32 signal nets ...]
```

---

## Bill of Materials

| Ref | Qty | Value | Package | Manufacturer | MPN | Description |
|-----|-----|-------|---------|--------------|-----|-------------|
| U1-U4 | 4 | TXB0108PWR | TSSOP-20 | Texas Instruments | TXB0108PWR | 8-bit bidirectional level shifter |
| C1-C8 | 8 | 100nF | 0603 | Various | - | Ceramic capacitor, X7R, 16V |
| C9-C10 | 2 | 10µF | 0805 | Various | - | Ceramic capacitor, X5R, 10V |
| R1-R3 | 3 | 10kΩ | 0603 | Various | - | Resistor, 1% (optional) |
| J1, J6 | 2 | 2x18 Header | 2.54mm | Various | - | Male/Female pin header |
| J2-J5, J7-J10 | 8 | Various | 2.54mm | Various | - | Male/Female pin headers |

### Approximate Cost

| Item | Unit Cost | Qty | Total |
|------|-----------|-----|-------|
| TXB0108PWR | $1.50 | 4 | $6.00 |
| Capacitors | $0.05 | 10 | $0.50 |
| Resistors | $0.02 | 3 | $0.06 |
| Headers | $0.50 | 10 | $5.00 |
| PCB (10 pcs) | $1.00 | 1 | $1.00 |
| **Total** | | | **~$12.56** |

---

## Assembly Instructions

1. **Apply solder paste** to all SMD pads
2. **Place TXB0108 ICs** (U1-U4) - align pin 1 with dot marker
3. **Place capacitors** (C1-C10)
4. **Place resistors** (R1-R3) if using
5. **Reflow solder** using hot air or reflow oven
6. **Inspect** all solder joints under magnification
7. **Install male headers** (J1-J5) on bottom side
8. **Install female headers** (J6-J10) on top side
9. **Test continuity** of all connections
10. **Test power rails** - verify no shorts between 5V, 3.3V, GND

---

## Testing Procedure

### Pre-Power Test
1. Check resistance between 5V and GND (should be >1kΩ)
2. Check resistance between 3.3V and GND (should be >1kΩ)
3. Check resistance between 5V and 3.3V (should be >10kΩ)

### Power-On Test
1. Plug shield into Arduino Due/Giga R1 (without RetroShield)
2. Power on Arduino
3. Measure 5V rail: should be 4.9-5.1V
4. Measure 3.3V rail: should be 3.2-3.4V

### Signal Test
1. Upload test sketch that toggles pins 22-53
2. Measure signals on Arduino side: should be 0V/3.3V
3. Measure signals on RetroShield side: should be 0V/5V

### Full System Test
1. Stack: Arduino → Level Shifter → RetroShield
2. Install Z80 CPU in RetroShield
3. Upload Z80 BASIC sketch
4. Open serial monitor at 115200 baud
5. Verify "Z80 BASIC" prompt appears

---

## Compatibility

| Arduino Board | Compatible | Notes |
|---------------|------------|-------|
| Arduino Mega 2560 | Yes* | *Not needed - Mega is 5V native |
| Arduino Due | Yes | Required - Due is 3.3V, not 5V tolerant |
| Arduino Giga R1 WiFi | Yes | Required - Giga is 3.3V, not 5V tolerant |
| Teensy 4.1 | Yes | With pin adapter |

---

## Revision History

| Rev | Date | Changes |
|-----|------|---------|
| 1.0 | 2025-01-04 | Initial design |

---

## License

This design is released under the MIT License.
Hardware designs may be freely used, modified, and distributed.
