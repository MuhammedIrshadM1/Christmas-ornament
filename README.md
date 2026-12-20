# Star LED Christmas Ornament

![3D render of the board](https://github.com/MuhammedIrshadM1/Christmas-ornament/blob/main/3d.png)

A star-shaped PCB Christmas ornament with 10 LEDs that light up one after another. It has a hole at the top so you can hang it on a tree with a piece of string. Made for Hack Club Advent, Day 6.

## What it does

A 555 timer produces a steady clock signal. A CD4017 decade counter uses that signal to light the 10 LEDs one at a time, going around the star. The 50k potentiometer on the board changes the clock speed, so you can make the lights chase faster or slower. All 10 LEDs share one 470 ohm resistor to ground.

The purpose of the project is to learn the full PCB workflow in KiCad: schematic, custom board outline, routing, a ground plane, a custom hanging hole, and preparing the files for manufacturing.

## Images

**Schematic**

![Schematic](https://github.com/MuhammedIrshadM1/Christmas-ornament/blob/main/Schematic.png)](https://github.com/MuhammedIrshadM1/Christmas-ornament/blob/main/Schematic.png)

**PCB layout**

![PCB layout](https://github.com/MuhammedIrshadM1/Christmas-ornament/blob/main/PCB%20layout.png)](https://github.com/MuhammedIrshadM1/Christmas-ornament/blob/main/PCB%20layout.png)

## Parts list

All parts are through-hole, so the board can be soldered by hand. Prices are in USD.

| Part | Reference | Qty | Unit price (USD) | Ext. price (USD) |
|------|-----------|-----|------------------|------------------|
| NE555P timer IC | U3 | 1 | $0.59 | $0.59 |
| CD4017 decade counter IC | U2 | 1 | $1.39 | $1.39 |
| LED | D1 to D10 | 10 | ~$0.15 | ~$1.50 |
| Resistor 470 ohm | R15 | 1 | ~$0.10 | ~$0.10 |
| Resistor 1k ohm | R13 | 1 | $0.10 | $0.10 |
| Potentiometer 50k | RV1 | 1 | ~$1.15 | ~$1.15 |
| Capacitor 0.01 uF | C2 | 1 | ~$0.25 | ~$0.25 |
| Capacitor 1 uF | C3 | 1 | ~$0.25 | ~$0.25 |
| 2-pin connector | J1 | 1 | $0.10 | $0.10 |

A "~" means the price is approximate.

**Estimated parts total:** ~$5.43

## PCB manufacturing cost (JLCPCB)

- 2-layer board, 86.39 x 90 mm, lead-free HASL finish, no assembly
- PCB: **$3.30** for 5 boards
- Shipping (UPS Express Saver): $26.19
- Parts + PCB, without shipping: about $8.73

## Files

- `Christhmas-ornament.kicad_pro` - KiCad project file
- `Christhmas-ornament.kicad_sch` - schematic
- `Christhmas-ornament.kicad_pcb` - PCB layout
- `Christhmas-ornament.zip` - Gerber and drill files, ready to upload to a manufacturer


Made by Muhammad Irshad with KiCad.
