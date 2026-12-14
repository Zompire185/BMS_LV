# BMS_LV

Firmware for the **LV battery BMS** of the FE-02 (Ferrara Squadra Corse), v3.2 for the new PCB
(24 Feb 2026), with v3.3 changes on the `claude/jolly-wright-nnrobj` branch (see below).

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

## Branches

| Branch | What it contains |
|---|---|
| `main` | v3.2 as written for the new PCB. |
| `claude/jolly-wright-nnrobj` | **v3.3: recovery charge mode** so an over-discharged pack can be charged through the main terminals, and the **cell-voltage conversion fix** below. Not merged; not yet tested on hardware. |
| `claude/hopeful-mayer-ystxpb` | Adds a `CLAUDE.md` with the repository conventions. Not merged. |

## Which firmware is on the car (Dec 2026)

The board on the car runs **`BMS_LV_v0`**, not this sketch: it talks at 115200 baud and prints
`cell:` / `temp:` lines and `underV`, while v3.x talks at 9600 baud and prints a boxed report. The v0
source is not in this repository. Flashing v3.3 replaces v0, and the LV-Logs logger (which expects the
v0 format at 115200) will then not decode the data until it is updated. Before flashing, check that
the board is the new PCB this sketch's pin map is written for (D2 error output, D10 AD7280 CS, A0–A3
thermistor muxes, A4 current).

## v3.3 changes

### Cell voltage conversion fix (safety)

v3.2 converted AD7280A codes with `code × 1.22 mV`. The AD7280A cell channels are 12-bit over
1 V–5 V, so the right formula is `1 V + code × 0.977 mV` (the balancing targets in the sketch
already used it: 2867 = 3.80 V, 3071 = 4.00 V, 3200 = 4.125 V). With the old formula a real 3.5 V cell
read about 3.13 V and **the 4.125 V overvoltage limit only tripped at a real ~4.3 V**. Do not flash
v3.2 from `main` as it is.

### Recovery charge (commands `C` then `Y`; `X` stops)

When cells fall below 3.00 V the BMS raises UNDERVOLTAGE, sets the error output D2 and the relay
opens, so the pack cannot be charged through the main terminals. Recovery charge allows that charge
under tighter limits:

| | Normal | Recovery charge |
|---|---|---|
| Undervoltage error below | 3.00 V | **2.50 V** (any cell below: refused, or stopped) |
| Overvoltage, temperature, sensor, communication errors | active | active (any of them ends recovery) |
| Discharge current | up to 150 A | above 3 A for 0.5 s: recovery stops (a load is connected) |
| Charge current | up to 50 A | above 5 A for 0.5 s: recovery stops |
| Ends | – | all cells ≥ 3.10 V, 4 h timeout, any error, or `X` |
| AD7280 hardware undervoltage alert | ~3.0 V | ~2.5 V |

When recovery stops and a cell is still below 3.00 V, UNDERVOLTAGE comes back and the relay opens.

Procedure (serial monitor at **9600** baud, someone present the whole time):

1. Disconnect every load from the pack. Set the charger to **5 A or less**. 8s12p means 5 A is about
   0.4 A per cell.
2. Send `C`, read the checklist, then send `Y` within 15 s.
3. If the relay does not close (the error latch may need a reset), press **RESET**: the board starts
   once in recovery mode. The request is kept in EEPROM for this one restart only.
4. Connect the charger. Each second the BMS prints
   `[RECOVERY] min cell … max cell … current … time left …`. Watch the temperatures.
5. When all cells reach 3.10 V the BMS goes back to normal limits by itself; continue with a normal
   charge. The overvoltage limit (4.125 V) stops it when the highest cell is full.

A series charge does not fix the imbalance: with a 0.67 V spread the highest cell reaches 4.125 V
well before the lowest is full. Bring the low cell groups up on their own (single-cell charger on
the balance taps) to within 20–30 mV of the others.

Logs recorded from this BMS are in [LV-Logs](https://github.com/Zompire185/LV-Logs).
