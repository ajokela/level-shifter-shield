# RetroShield Level Shifter Shield

A level shifter shield for interfacing the 8bitforce RetroShield Z80 with 3.3V Arduino boards (Due, Giga R1 WiFi).

## Purpose

The RetroShield Z80 operates at 5V logic levels, but the Arduino Due and Giga R1 use 3.3V logic. This shield provides bidirectional level shifting for all 32 signals between the boards.

```
┌─────────────────────────────────────────────────────────────┐
│                     RetroShield Z80                         │
│                        (5V logic)                           │
└──────────────────────────┬──────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │   Level Shifter Shield  │
              │   (TXB0108 x 4)         │
              │   3.3V ←──→ 5V          │
              └────────────┬────────────┘
                           │
┌──────────────────────────┴──────────────────────────────────┐
│              Arduino Due / Giga R1 WiFi                     │
│                     (3.3V logic)                            │
└─────────────────────────────────────────────────────────────┘
```

## Design Overview

### Signal Count

| Signal Group | Pins | Count | Direction |
|--------------|------|-------|-----------|
| Address Bus | 22-37 | 16 | Input (from Z80) |
| Data Bus | 42-49 | 8 | Bidirectional |
| Control In | 39-41, 53 | 4 | Input (from Z80) |
| Control Out | 38, 50-52 | 4 | Output (to Z80) |
| **Total** | | **32** | |

### Level Shifter IC Selection

**Primary Choice: TXB0108 (8-channel bidirectional)**

| Feature | TXB0108 | 74LVC245 | BSS138+R |
|---------|---------|----------|----------|
| Channels | 8 | 8 | 1 |
| Direction | Auto | Manual | Auto |
| Speed | 100 Mbps | 100+ Mbps | ~1 MHz |
| Complexity | Low | Medium | High |
| ICs needed | 4 | 8+ | 32 |

The TXB0108 is ideal because:
- Automatic direction sensing (no control signals needed)
- 8 channels per chip (only 4 ICs for 32 signals)
- Works with push-pull outputs
- Fast enough for Z80 speeds (4+ MHz)

### IC Allocation

| IC | Signals | Pins |
|----|---------|------|
| U1 (TXB0108) | A0-A7 | 22-29 |
| U2 (TXB0108) | A8-A15 | 30-37 |
| U3 (TXB0108) | D0-D7 | 42-49 |
| U4 (TXB0108) | Control signals | 38-41, 50-53 |

## Schematic

### Power Section

```
                    ┌─────────────────┐
    5V (RetroShield)│                 │
         ───────────┤ VCCA    VCC  ───┼─── 5V to RetroShield header
                    │                 │
                    │    TXB0108      │
                    │                 │
    3.3V (Arduino)  │                 │
         ───────────┤ VCCB    GND  ───┼─── GND (common)
                    │                 │
                    └─────────────────┘

Power Sources:
  - 5V:   From RetroShield VCC or Arduino 5V pin
  - 3.3V: From Arduino 3.3V pin
  - GND:  Common ground
```

### Address Bus Low (U1: TXB0108)

```
        Arduino Side (3.3V)              RetroShield Side (5V)
        ─────────────────────────────────────────────────────
                                  U1
                              ┌────────┐
        Pin 22 (A0) ─────────┤B1    A1├───────── A0
        Pin 23 (A1) ─────────┤B2    A2├───────── A1
        Pin 24 (A2) ─────────┤B3    A3├───────── A2
        Pin 25 (A3) ─────────┤B4    A4├───────── A3
        Pin 26 (A4) ─────────┤B5    A5├───────── A4
        Pin 27 (A5) ─────────┤B6    A6├───────── A5
        Pin 28 (A6) ─────────┤B7    A7├───────── A6
        Pin 29 (A7) ─────────┤B8    A8├───────── A7
                              │        │
        3.3V ────────────────┤VCCB VCCA├───────── 5V
        GND ─────────────────┤GND   OE├───────── VCCA (always enabled)
                              └────────┘
```

### Address Bus High (U2: TXB0108)

```
        Arduino Side (3.3V)              RetroShield Side (5V)
        ─────────────────────────────────────────────────────
                                  U2
                              ┌────────┐
        Pin 30 (A8)  ─────────┤B1    A1├───────── A8
        Pin 31 (A9)  ─────────┤B2    A2├───────── A9
        Pin 32 (A10) ─────────┤B3    A3├───────── A10
        Pin 33 (A11) ─────────┤B4    A4├───────── A11
        Pin 34 (A12) ─────────┤B5    A5├───────── A12
        Pin 35 (A13) ─────────┤B6    A6├───────── A13
        Pin 36 (A14) ─────────┤B7    A7├───────── A14
        Pin 37 (A15) ─────────┤B8    A8├───────── A15
                              │        │
        3.3V ────────────────┤VCCB VCCA├───────── 5V
        GND ─────────────────┤GND   OE├───────── VCCA
                              └────────┘
```

### Data Bus (U3: TXB0108)

```
        Arduino Side (3.3V)              RetroShield Side (5V)
        ─────────────────────────────────────────────────────
                                  U3
                              ┌────────┐
        Pin 42 (D0) ─────────┤B1    A1├───────── D0
        Pin 43 (D1) ─────────┤B2    A2├───────── D1
        Pin 44 (D2) ─────────┤B3    A3├───────── D2
        Pin 45 (D3) ─────────┤B4    A4├───────── D3
        Pin 46 (D4) ─────────┤B5    A5├───────── D4
        Pin 47 (D5) ─────────┤B6    A6├───────── D5
        Pin 48 (D6) ─────────┤B7    A7├───────── D6
        Pin 49 (D7) ─────────┤B8    A8├───────── D7
                              │        │
        3.3V ────────────────┤VCCB VCCA├───────── 5V
        GND ─────────────────┤GND   OE├───────── VCCA
                              └────────┘
```

### Control Signals (U4: TXB0108)

```
        Arduino Side (3.3V)              RetroShield Side (5V)
        ─────────────────────────────────────────────────────
                                  U4
                              ┌────────┐
        Pin 38 (RESET) ──────┤B1    A1├───────── /RESET (output)
        Pin 39 (IORQ)  ──────┤B2    A2├───────── /IORQ  (input)
        Pin 40 (WR)    ──────┤B3    A3├───────── /WR    (input)
        Pin 41 (MREQ)  ──────┤B4    A4├───────── /MREQ  (input)
        Pin 50 (INT)   ──────┤B5    A5├───────── /INT   (output)
        Pin 51 (NMI)   ──────┤B6    A6├───────── /NMI   (output)
        Pin 52 (CLK)   ──────┤B7    A7├───────── CLK    (output)
        Pin 53 (RD)    ──────┤B8    A8├───────── /RD    (input)
                              │        │
        3.3V ────────────────┤VCCB VCCA├───────── 5V
        GND ─────────────────┤GND   OE├───────── VCCA
                              └────────┘
```

## Complete Schematic

```
                                    5V (from Arduino or RetroShield)
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
                  ┌─┴─┐                     ┌─┴─┐                     ┌─┴─┐
              C1  │   │ 100nF           C5  │   │ 100nF           C9  │   │ 100nF
                  └─┬─┘                     └─┬─┘                     └─┬─┘
                    │                         │                         │
        ┌───────────┴───────────┐ ┌───────────┴───────────┐ ┌───────────┴───────────┐
        │         U1            │ │         U2            │ │         U3            │
        │       TXB0108         │ │       TXB0108         │ │       TXB0108         │
        │                       │ │                       │ │                       │
   A0 ──┤B1                  A1├──┤B1                  A1├──┤B1                  A1├── D0
   A1 ──┤B2                  A2├──┤B2                  A2├──┤B2                  A2├── D1
   A2 ──┤B3                  A3├──┤B3                  A3├──┤B3                  A3├── D2
   A3 ──┤B4                  A4├──┤B4                  A4├──┤B4                  A4├── D3
   A4 ──┤B5                  A5├──┤B5                  A5├──┤B5                  A5├── D4
   A5 ──┤B6                  A6├──┤B6                  A6├──┤B6                  A6├── D5
   A6 ──┤B7                  A7├──┤B7                  A7├──┤B7                  A7├── D6
   A7 ──┤B8                  A8├──┤B8                  A8├──┤B8                  A8├── D7
        │                       │ │                       │ │                       │
        │    VCCB         VCCA  │ │    VCCB         VCCA  │ │    VCCB         VCCA  │
        │     │             │   │ │     │             │   │ │     │             │   │
        └─────┼─────────────┼───┘ └─────┼─────────────┼───┘ └─────┼─────────────┼───┘
              │             │           │             │           │             │
              └──────┬──────┘           └──────┬──────┘           └──────┬──────┘
                     │                         │                         │
                   3.3V                      3.3V                      3.3V


                                    5V
                                     │
                                   ┌─┴─┐
                               C13 │   │ 100nF
                                   └─┬─┘
                                     │
                         ┌───────────┴───────────┐
                         │         U4            │
                         │       TXB0108         │
                         │                       │
                  RESET ─┤B1                  A1├── /RESET
                   IORQ ─┤B2                  A2├── /IORQ
                     WR ─┤B3                  A3├── /WR
                   MREQ ─┤B4                  A4├── /MREQ
                    INT ─┤B5                  A5├── /INT
                    NMI ─┤B6                  A6├── /NMI
                    CLK ─┤B7                  A7├── CLK
                     RD ─┤B8                  A8├── /RD
                         │                       │
                         │    VCCB         VCCA  │
                         │     │             │   │
                         └─────┼─────────────┼───┘
                               │             │
                             3.3V           5V
```

## PCB Layout

### Form Factor

The shield should match the Arduino Mega/Due/Giga form factor:
- Stack between Arduino and RetroShield
- Male headers on bottom (plug into Arduino)
- Female headers on top (RetroShield plugs in)

```
        Top View
        ┌────────────────────────────────────────────────┐
        │  ○                                          ○  │
        │                                                │
        │   ┌────┐  ┌────┐  ┌────┐  ┌────┐              │
        │   │ U1 │  │ U2 │  │ U3 │  │ U4 │              │
        │   │    │  │    │  │    │  │    │              │
        │   └────┘  └────┘  └────┘  └────┘              │
        │                                                │
        │   C1-C4   C5-C8   C9-C12  C13-C16             │
        │                                                │
        │                                                │
  PWR   │ ▓▓▓▓▓▓▓▓                        ▓▓▓▓▓▓▓▓▓▓▓▓ │  DIGITAL
  HEADER│ ▓▓▓▓▓▓▓▓                        ▓▓▓▓▓▓▓▓▓▓▓▓ │  22-53
        │                                                │
        │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │  ANALOG/
        │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │  DIGITAL
        │                                                │
        │  ○                                          ○  │
        └────────────────────────────────────────────────┘

        ▓ = Pin headers (female on top, male on bottom)
```

### Layer Stack

2-layer PCB:
- Top: Signal traces, ICs
- Bottom: Ground plane, power distribution

### Design Rules

| Parameter | Value |
|-----------|-------|
| Trace width | 0.25mm (10 mil) minimum |
| Trace spacing | 0.2mm (8 mil) minimum |
| Via size | 0.6mm drill, 1.0mm pad |
| Board thickness | 1.6mm |

## Bill of Materials

| Ref | Part | Value | Package | Qty | Notes |
|-----|------|-------|---------|-----|-------|
| U1-U4 | TXB0108PWR | - | TSSOP-20 | 4 | Level shifter |
| C1-C16 | Capacitor | 100nF | 0603 | 16 | Decoupling |
| J1 | Header 2x18 | - | 2.54mm | 1 | Digital 22-53 (female) |
| J2 | Header 1x8 | - | 2.54mm | 1 | Power (female) |
| J3 | Header 1x8 | - | 2.54mm | 1 | Analog (female) |
| J4 | Header 2x18 | - | 2.54mm | 1 | Digital 22-53 (male) |
| J5 | Header 1x8 | - | 2.54mm | 1 | Power (male) |
| J6 | Header 1x8 | - | 2.54mm | 1 | Analog (male) |

### Alternative Parts

| Original | Alternative | Notes |
|----------|-------------|-------|
| TXB0108PWR | TXB0108DQSR | QFN package, smaller |
| TXB0108 | TXS0108E | Similar, different pinout |
| 100nF 0603 | 100nF 0805 | Larger, easier to solder |

## Assembly Notes

1. **Solder ICs first** - Use solder paste and hot air or reflow
2. **Add decoupling caps** - One 100nF per IC, close to power pins
3. **Install male headers** - Bottom side, pointing down
4. **Install female headers** - Top side, pointing up
5. **Test continuity** - Before applying power
6. **Test voltage levels** - Verify 3.3V and 5V rails

## Testing

1. **Without RetroShield:**
   - Power from Arduino only
   - Verify 3.3V on VCCB pins
   - Verify 5V on VCCA pins (from Arduino 5V)

2. **With RetroShield (Z80 removed):**
   - Stack shield between Arduino and RetroShield
   - Run test sketch to toggle pins
   - Measure voltage levels with oscilloscope

3. **Full test:**
   - Install Z80 in RetroShield
   - Run Z80 test program
   - Verify serial output

## Compatibility

| Board | Compatible | Notes |
|-------|------------|-------|
| Arduino Mega 2560 | Yes* | *Not needed (5V native) |
| Arduino Due | Yes | Required for Z80 operation |
| Arduino Giga R1 WiFi | Yes | Required for Z80 operation |

## Files

- `README.md` - This documentation
- `SCHEMATIC.md` - Detailed schematic
- `BOM.csv` - Bill of materials
- `kicad/` - KiCad project files (if created)

## References

- [TXB0108 Datasheet](https://www.ti.com/lit/ds/symlink/txb0108.pdf)
- [8bitforce RetroShield](https://www.8bitforce.com/projects/retroshield/)
- [Arduino Due Pinout](https://docs.arduino.cc/hardware/due)
- [Arduino Giga R1 Pinout](https://docs.arduino.cc/hardware/giga-r1-wifi)

## License

MIT License
