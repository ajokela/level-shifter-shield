# Level Shifter Shield Wiring Guide

This guide shows how to wire up the level shifter shield using breadboard-friendly TXB0108 breakout boards.

## Parts for Breadboard Version

| Part | Quantity | Notes |
|------|----------|-------|
| TXB0108 Breakout Board | 4 | Adafruit #395 or similar |
| Breadboard | 1-2 | Full-size recommended |
| Jumper Wires | ~50 | Male-male and male-female |
| 100nF Capacitors | 8 | Optional but recommended |

## TXB0108 Breakout Pinout

```
        Adafruit TXB0108 Breakout
        ┌───────────────────────┐
   VCCA │ ●                   ● │ VCCB
     A1 │ ●                   ● │ B1
     A2 │ ●                   ● │ B2
     A3 │ ●                   ● │ B3
     A4 │ ●                   ● │ B4
     A5 │ ●                   ● │ B5
     A6 │ ●                   ● │ B6
     A7 │ ●                   ● │ B7
     A8 │ ●                   ● │ B8
     OE │ ●                   ● │ GND
        └───────────────────────┘

A-side: 5V (RetroShield)
B-side: 3.3V (Arduino)
```

## Wiring Tables

### U1: Address Bus Low (A0-A7)

| TXB0108 Pin | Arduino Pin | RetroShield Signal |
|-------------|-------------|-------------------|
| VCCA | 5V | - |
| VCCB | 3.3V | - |
| OE | 5V | - |
| GND | GND | GND |
| A1 | - | Z80 A0 |
| B1 | Pin 22 | - |
| A2 | - | Z80 A1 |
| B2 | Pin 23 | - |
| A3 | - | Z80 A2 |
| B3 | Pin 24 | - |
| A4 | - | Z80 A3 |
| B4 | Pin 25 | - |
| A5 | - | Z80 A4 |
| B5 | Pin 26 | - |
| A6 | - | Z80 A5 |
| B6 | Pin 27 | - |
| A7 | - | Z80 A6 |
| B7 | Pin 28 | - |
| A8 | - | Z80 A7 |
| B8 | Pin 29 | - |

### U2: Address Bus High (A8-A15)

| TXB0108 Pin | Arduino Pin | RetroShield Signal |
|-------------|-------------|-------------------|
| VCCA | 5V | - |
| VCCB | 3.3V | - |
| OE | 5V | - |
| GND | GND | GND |
| A1 | - | Z80 A8 |
| B1 | Pin 30 | - |
| A2 | - | Z80 A9 |
| B2 | Pin 31 | - |
| A3 | - | Z80 A10 |
| B3 | Pin 32 | - |
| A4 | - | Z80 A11 |
| B4 | Pin 33 | - |
| A5 | - | Z80 A12 |
| B5 | Pin 34 | - |
| A6 | - | Z80 A13 |
| B6 | Pin 35 | - |
| A7 | - | Z80 A14 |
| B7 | Pin 36 | - |
| A8 | - | Z80 A15 |
| B8 | Pin 37 | - |

### U3: Data Bus (D0-D7)

| TXB0108 Pin | Arduino Pin | RetroShield Signal |
|-------------|-------------|-------------------|
| VCCA | 5V | - |
| VCCB | 3.3V | - |
| OE | 5V | - |
| GND | GND | GND |
| A1 | - | Z80 D0 |
| B1 | Pin 42 | - |
| A2 | - | Z80 D1 |
| B2 | Pin 43 | - |
| A3 | - | Z80 D2 |
| B3 | Pin 44 | - |
| A4 | - | Z80 D3 |
| B4 | Pin 45 | - |
| A5 | - | Z80 D4 |
| B5 | Pin 46 | - |
| A6 | - | Z80 D5 |
| B6 | Pin 47 | - |
| A7 | - | Z80 D6 |
| B7 | Pin 48 | - |
| A8 | - | Z80 D7 |
| B8 | Pin 49 | - |

### U4: Control Signals

| TXB0108 Pin | Arduino Pin | RetroShield Signal | Direction |
|-------------|-------------|-------------------|-----------|
| VCCA | 5V | - | - |
| VCCB | 3.3V | - | - |
| OE | 5V | - | - |
| GND | GND | GND | - |
| A1 | - | Z80 /RESET | Output (to Z80) |
| B1 | Pin 38 | - | - |
| A2 | - | Z80 /IORQ | Input (from Z80) |
| B2 | Pin 39 | - | - |
| A3 | - | Z80 /WR | Input (from Z80) |
| B3 | Pin 40 | - | - |
| A4 | - | Z80 /MREQ | Input (from Z80) |
| B4 | Pin 41 | - | - |
| A5 | - | Z80 /INT | Output (to Z80) |
| B5 | Pin 50 | - | - |
| A6 | - | Z80 /NMI | Output (to Z80) |
| B6 | Pin 51 | - | - |
| A7 | - | Z80 CLK | Output (to Z80) |
| B7 | Pin 52 | - | - |
| A8 | - | Z80 /RD | Input (from Z80) |
| B8 | Pin 53 | - | - |

## Breadboard Layout

```
                        BREADBOARD LAYOUT (Top View)
    ┌──────────────────────────────────────────────────────────────────────┐
    │  +  -                                                           +  - │
    │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  │ Power Rails
    │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  │
    ├──────────────────────────────────────────────────────────────────────┤
    │                                                                      │
    │     ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                        │
    │     │ U1  │    │ U2  │    │ U3  │    │ U4  │                        │
    │     │     │    │     │    │     │    │     │                        │
    │     │TXB  │    │TXB  │    │TXB  │    │TXB  │                        │
    │     │0108 │    │0108 │    │0108 │    │0108 │                        │
    │     │     │    │     │    │     │    │     │                        │
    │     │Addr │    │Addr │    │Data │    │Ctrl │                        │
    │     │Low  │    │High │    │Bus  │    │Sigs │                        │
    │     └─────┘    └─────┘    └─────┘    └─────┘                        │
    │                                                                      │
    │  A-side wires go to RetroShield header                              │
    │  B-side wires go to Arduino header                                  │
    │                                                                      │
    ├──────────────────────────────────────────────────────────────────────┤
    │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  │
    │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  │ Power Rails
    │  +  -                                                           +  - │
    └──────────────────────────────────────────────────────────────────────┘

Power Connections:
  - Top + rail: 3.3V (from Arduino 3.3V pin)
  - Top - rail: GND
  - Bottom + rail: 5V (from Arduino 5V pin)
  - Bottom - rail: GND
```

## Step-by-Step Wiring

### Step 1: Power Rails
1. Connect Arduino 3.3V to top + rail
2. Connect Arduino 5V to bottom + rail
3. Connect Arduino GND to both - rails
4. Bridge the - rails together

### Step 2: TXB0108 Power
For each TXB0108 breakout:
1. Connect VCCA to 5V rail (bottom +)
2. Connect VCCB to 3.3V rail (top +)
3. Connect GND to ground rail (-)
4. Connect OE to 5V rail (enables the chip)

### Step 3: U1 - Address Low
Wire Arduino pins 22-29 to B1-B8 of U1
(These connect to RetroShield A0-A7 on A1-A8)

### Step 4: U2 - Address High
Wire Arduino pins 30-37 to B1-B8 of U2
(These connect to RetroShield A8-A15 on A1-A8)

### Step 5: U3 - Data Bus
Wire Arduino pins 42-49 to B1-B8 of U3
(These connect to RetroShield D0-D7 on A1-A8)

### Step 6: U4 - Control Signals
Wire Arduino pins 38-41 and 50-53 to B1-B8 of U4
(These connect to RetroShield control signals on A1-A8)

### Step 7: RetroShield Connection
Use female jumper wires to connect:
- U1 A-side to RetroShield pins 22-29
- U2 A-side to RetroShield pins 30-37
- U3 A-side to RetroShield pins 42-49
- U4 A-side to RetroShield pins 38-41, 50-53

## Testing

1. **Before connecting RetroShield:**
   - Power on Arduino
   - Verify 3.3V on all VCCB pins
   - Verify 5V on all VCCA pins

2. **Signal test:**
   - Upload test sketch that toggles pins
   - Measure with oscilloscope or logic analyzer
   - Verify 3.3V swing on B-side
   - Verify 5V swing on A-side

3. **Full test:**
   - Connect RetroShield (without Z80)
   - Run continuity test
   - Install Z80 and run BASIC

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| No output | OE not connected | Connect OE to VCCA |
| Weak signals | Wrong voltage on VCCA/VCCB | Check power connections |
| Garbled data | Missing ground | Ensure all GNDs connected |
| Z80 doesn't boot | Wrong pin mapping | Double-check wiring table |
| Overheating | Short circuit | Check for solder bridges |

## Where to Buy TXB0108 Breakouts

- [Adafruit TXB0108](https://www.adafruit.com/product/395) - $7.95
- [SparkFun BOB-11771](https://www.sparkfun.com/products/11771) - $3.50
- Amazon/eBay - Various clones, ~$2-5 each
