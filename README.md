# BMS_LV

Firmware for the **LV battery BMS** of the FE-02 (Ferrara Squadra Corse), v3.2 for the new PCB
(24 Feb 2026).

| | |
|---|---|
| Battery | 8s12p lithium-ion pack |
| Cell monitor | 2 × AD7280A (4 cells each) |
| Temperatures | up to 24 NTC thermistors through 4 × 4:1 multiplexers |
| Board | custom PCB with an Arduino-compatible microcontroller (ATmega328P) |

## Files

| File | What it is |
|---|---|
| `BMS_LV` | The Arduino sketch. It has no file extension: to open it in the Arduino IDE, rename it `BMS_LV.ino` and put it in a folder called `BMS_LV`. |

Uses the AD7280 library by Fabio Travagli.

Logs recorded from this BMS are in [LV-Logs](https://github.com/Zompire185/LV-Logs).

## Working on this repository with Claude

[`CLAUDE.md`](CLAUDE.md) holds the rules Claude Code follows here: descriptive branch names, and the
README updated after every piece of work.
