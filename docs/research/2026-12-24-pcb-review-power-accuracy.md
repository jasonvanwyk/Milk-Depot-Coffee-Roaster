# Power, thermal and measurement review: tc-board-4ch

Evidence tags: [DS] datasheet/schematic, [B] board file or netlist, [CALC] calculated, [INF] inference. Nothing was measured on hardware.

Result: 0 CRITICAL, 3 WARNING, 4 SUGGESTION. No finding requires a copper change.

## Power budget
| Item | Typical | Worst |
|---|---|---|
| MAX31855 | 0.9 mA | 1.5 mA [DS] |
| ISO7731 island side, 3.3 V, DC inputs low | 2.8 | 5.0 [DS] |
| 10k pull-ups (CS, MISO) | 0.33 | 0.66 [CALC] |
| NCP1117 ground current | 4.5 (text gives 3-5) | 10 [DS] |
| Island load on RFB | 8.5 mA (4.3%) | 17.2 mA (8.6%) |
| 5 V per converter = quiescent 25/30 + 0.94 x Iout | 33 | 46 |
| 5 V, four channels / three | 132 / 99 | 185 / 138 |
| Host 3.3 V, four isolators | 14 | 21 |

The 0.94 slope comes from the RFB efficiency curve (about 48% at 10% load) and the 25 mA quiescent current. Design notes say about 120 mA; 132 is closer.
USB total: about 0.33 A with an ASSUMED 180 mA for the display board; 0.56 A with an assumed 350 mA. The Pi 4 limit of 1.2 A shared by all ports is from secondary sources only.

## 5 V path
Official T-Display-S3 schematic (PDF dated 29 April 2024): VBUS -> D3 1N5819 -> +5V -> header P2 pin 1. The pin does give an output on USB power, one Schottky drop below VBUS. RFB input range is 5 V +/-10%, so 4.5 V minimum.
| Case | VBUS, source+cable R, Vf | At converters | Viso | LDO out |
|---|---|---|---|---|
| Good | 5.1 V, 0.10, 0.30 | 4.74 | 4.93 typ | 3.30 |
| Nominal | 5.0 V, 0.20, 0.33 | 4.58 | 4.72 typ / 4.45 low tolerance | 3.30 |
| Stacked low | 4.75 V, 0.30, 0.41 | 4.13 (out of RFB range) | 3.92 low tolerance | about 2.8-3.0 |
Cable resistance and display current are assumptions. MAX31855 needs 3.0 V; POR threshold is 2.5 V max.
1N5819HW: Vf max 0.32 V at 0.1 A, 0.45 V at 1 A. The diode actually fitted by LilyGO is unknown.
Board +5V copper is 0.25 mm wide, 82 mm in total; drop about 30 mV. Fine.

## RFB-0505S, LDO, capacitors
- Minimum load 0%; below 10% it is unharmed but output is unspecified. Typical line is +5% at 10% load, upper envelope +10%. Expect about 5.3-5.5 V at 5.0 V in, possibly higher [INF].
- NCP1117 input limit 20 V, C107 rated 16 V: ample margin. Fixed-output NCP1117 has no minimum load.
- Capacitive load about 20 uF against 1000 uF maximum.
- LDO stability: needs at least 4.7 uF and ESR 0.033-2.2 ohm; 10 uF tantalum with 0.8 ohm max fits. The 0.2 uF of parallel ceramic is 2% of Cout, so should not defeat the ESR zero [INF]. Tantalum runs at 3.3 V of 16 V.
- 10 uF 16 V X5R 0805 at about 5 V: assume 5-7 uF effective [INF, no Murata curve checked]. Adequate.
- Inrush: display already has about 79 uF (C22 + C23 + C24) on VBUS/+5V, so board C1 adds about 13%. The isolated 80 uF charges through the converters. USB's 10 uF hot-plug limit is already exceeded by the display alone.

## Thermal
Dissipation per part, typical/worst: RFB 126/155 mW, NCP1117 34/88, ISO7731 21/34, MAX31855 3/5. Board 0.74/1.13 W.
2-D finite-difference model using the real copper (thermal.py), h = 8 W/m2K per face:
| | MAX31855 rise over enclosure air | MAX31855 warmer than terminal |
|---|---|---|
| Typical, 40% / 100% of RFB heat into the board | 4.7 / 7.6 C | 1.1-1.25 / 1.8-2.1 C |
| Worst, 40% / 100% | 8.8 / 12.3 C | 1.9-2.15 / 2.8-3.2 C |
With h = 5 and 100% heat: 2.0-2.35 typical, up to 3.5 worst. No part approaches its 85 C or 125 C limit.
The model omits enclosure walls, terminal-block mass, heat along the probe leads and radiation detail.

## Error budget at 200 C
| Source | Size |
|---|---|
| MAX31855K gain/offset | +/-2 C [DS] |
| Cold-junction sensor | +/-2 C [DS] |
| Linear conversion vs real K curve (CJ 25 C) | -2.1 at 200, -2.6 at 220, -3.2 at 250, -3.4 at 300, +4.2 at 600, +6.9 at 800 [CALC] |
| Board gradient, reads high | +1.1 to +2.1 typical, about +3.5 worst [CALC] |
| Input bias 100 nA through ferrites (0.56 ohm max after test) | 0.0014 C |
| Same through 8-20 ohm probe loop (assumed) | 0.02-0.05 C |
| TVS leakage | absolute linear bound 0.8 C at 300 C for 8.4 ohm; real value expected far smaller, because leakage at mV bias is not linear from the 5 V figure [INF] |
| Capacitor leakage | negligible [INF] |
| Supply | -0.3 C/V, negligible |
| 82 kHz ripple | LDO rejection about 40 dB at 100 kHz; 100 mVpp becomes about 1 mV, negligible |

## Noise, transients, isolation
- RFB barrier 75 pF max. 50 Hz current at an assumed 115 V common mode: 2.7 uA per channel, negligible.
- 82 kHz common-mode current returns through T- and the probe. The ferrite is only effective near 100 MHz and does nothing at 82 kHz. Average should be zero; rectification error can only be settled on the bench.
- TVS clamps at 9.2 V at full pulse; MAX31855 pins are limited to VCC + 0.3 V (3.6 V) and 2 kV HBM. The ferrite and capacitors do the remaining work.
- 1 kV functional isolation suits ground-loop breaking between two low-voltage sides. It is not a mains safety barrier.

## Findings
### WARNING 1: the display board's "5V" pin is about 4.6 V, near the converter's 4.5 V minimum
Evidence: 5 V path section. Nominal chain works; the stacked-low chain leaves the islands at about 2.8-3.0 V, at or under the MAX31855 minimum.
Fix (no PCB change): measure J1 pins 1-2 with all channels, backlight and any WiFi running; want at least 4.5 V. Use a short, thick USB cable. If low, feed J1 pin 2 from a separate 5 V supply with common ground, or bridge D3 on the display board only if a battery will never be connected (bridging is inferred from the schematic, not tested).

### WARNING 2: the MAX31855 sits warmer than the screw terminal, so readings are high
Evidence: Thermal section. 29.4 mm between centres; the LDO is 10.5 mm and the DC-DC 16.9 mm from the MAX31855. Datasheet says to avoid heat sources nearby.
Fix (no PCB change): calibrate each channel after 20-30 min warm-up in the closed enclosure and store an offset. A later revision could move the MAX31855 beside the terminal.

### WARNING 3: firmware must correct the K-type curve
Evidence: error budget. The chip assumes 41.276 uV/C. An ice-point offset cannot remove an error that changes from about 0 at 100 C to -3.4 at 300 C. No linearisation was found in arduino-firmware/ or the top-level docs.
Fix: in firmware, rebuild the thermocouple voltage from the chip's two temperatures, add the NIST cold-junction voltage, then apply the NIST inverse polynomial.

### SUGGESTIONS
1. If channel 4 is left unfitted, U1 pin 12 (MISO4) floats; it connects only to U402. Fit U402 and C405 even if the rest of channel 4 is empty.
2. C1 is the only 10 uF on the converter inputs: 24.8 mm straight-line from PS101 and 41.2 mm from PS401. RECOM's class A EMC suggestion is 6.8 uF at each converter. Internal input capacitors exist, so this should work; add 10 uF per converter if the board is respun.
3. If ignition noise shows up, the 0805 ferrites can be replaced with 47 ohm resistors (at most about 0.23 C of bias error, about 170 kHz corner with 10 nF).
4. Print the enclosure in PETG or ASA rather than PLA and vent it, because it sits near the roaster and holds roughly 1.7 W including an assumed 1 W for the display [INF].
