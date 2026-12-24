# Schematic review: tc-board-4ch, 24 December 2026

Schematic and custom library in the reviewed copy are byte-identical to the repo. ERC: 0 errors, 0 warnings. PCB/schematic parity: no net conflicts, 4 footprint-name mismatches.

Counts: 0 critical, 6 warnings, 20 passes, 6 notes.

## Warnings

### W1. Converter input can fall below 4.5 V
- Net +5V, J1.2 to PS101-PS401 pin 1.
- LilyGO's published T_Display_S3.pdf (dated 4/29/2024): header +5V = VBUS through D3 (1N5819), not raw VBUS.
- RFB-0505S input range is 5 V +/-10% = 4.5-5.5 V (RFB p1).
- Estimate (inference): VF about 0.3-0.4 V at a few hundred mA, so 4.6-4.7 V from a 5.0 V VBUS, about 4.35-4.45 V from a 4.75 V VBUS, less ribbon drop.
- LDO needs up to 3.3 + 1.10 V in at 100 mA (NCP1117 p3); island load is only about 10-15 mA and MAX31855 works down to 3.0 V, so it probably still runs. Out of converter spec, not a predicted failure.
- Fix: no board change. At bring-up, all channels running, measure J1.2 >= 4.5 V and +3V3_ISO >= 3.2 V. If low, use a better cable/supply or feed J1.2 from 5 V ahead of the diode.

### W2. Unfitted channel 4 leaves a CMOS input floating
- U1.12 (4A, /MISO4) is driven only by U402.5. U1.13 (4OE, /CS4) is driven only by J1.9, plus U402's internal pull-up.
- SN74AHC125 p15: inputs must not ever float.
- Fix: fit U402 and C405 even if the rest of channel 4 is empty; with its island unpowered OUTC defaults high (ISO773x p27, Table 7-2). Firmware drives CS4 high. Or strap U1.12 and U1.13.

### W3. No external pull-ups on host-side CS1-CS4
- R101-R401 are on the island side. Host side has only the isolator's 1.5 Mohm internal pull-up (ISO773x p27, Fig 7-3); U1 input leakage is up to 1 uA over temperature (AHC125 p7).
- ESP32-S3 GPIO1-14 and 17 also give a ~60 us low glitch at power-up (ESP32-S3 datasheet p18).
- Effect: brief possible MISO contention at boot. Read-only sensors, no lasting harm expected (inference).
- Fix: optional 4x 10k from CS1-CS4 to +3V3; otherwise firmware sets all CS high first.

### W4. SMAJ5.0CA leakage and limited protection
- D_01/D_02. IR 800 uA at 5 V, doubled for bidirectional = 1.6 mA (SMAJ p3, note 10).
- Treating it as linear (1.6 mA/5 V = 3.1 kohm, pessimistic) with 10 ohm loop: 0.32% gain error, about 0.7 C at 250 C, 2.5 C at 800 C. Real leakage at millivolts should be far lower (inference; no datasheet figure).
- Same 3.1 kohm to GND_ISO during fault detection could flag short-to-GND; the MAX31855 threshold is not published.
- Breakdown 6.4 V min, clamp 9.2 V, versus T+/T- absolute maximum VCC+0.3 V (MAX31855 p2): it does not hold the pins within rating.
- Fix: bring up one channel without D_01/D_02 and compare. No board change.

### W5. J1 unkeyed, and no pin/polarity text on the board
- J1 is a plain 1x10 header with 5 V beside GND and 3V3. Reversed, 5 V lands on /CS4 with the isolator host side mis-powered; one pin off, 5 V lands on +3V3 and MISO can then drive 5 V into the ESP32-S3.
- The PCB has zero gr_text items and no user fp_text except ${REFERENCE}: no J1 names, no T+/T- at J101-J401. Reversed probes read backwards.
- Fix: add J1 pin names and pin 1 mark, and T+/T- at each terminal.

### W6. Schematic still names the old DC-DC footprint
- PS101-PS401: schematic Converter_DCDC_TRACO_TMA-05xxS_12xxS_Single_THT; board milk-depot:..._SlotCut. Pads 1/2/4/6 and pitch agree.
- Current board is fine. A later Update PCB with footprint replacement would swap the slot-cut version out.
- Fix: set the footprint field in channel.kicad_sch.

## Passes
1. MAX31855KASA+: 1 GND, 2 T-, 3 T+, 4 VCC, 5 SCK, 6 CS, 7 SO, 8 DNC open (p7).
2. ISO7731DWR custom symbol, all 16 pins (p3 Fig 4-2, Table 4-1). SCK/CS on A/B, MISO on C.
3. SN74AHC125DR, all 14 pins (p4). Symbol is 74AHCT125, same pinout.
4. NCP1117ST33T3G: 1 GND, 2 OUT and tab, 3 IN (p1).
5. RFB-0505S custom symbol: 1 +Vin, 2 -Vin, 4 -Vout, 6 +Vout (p4). Body offset agrees with top view.
6. C108 pin 1 (+) on +3V3_ISO, pin 2 on GND_ISO.
7. SMAJ5.0CA is bidirectional; orientation irrelevant.
8. J1, J2, J101 nets match the notes on the schematic. T+ pin 1, T- pin 2.
9. Channels 2-4: identical pin groupings, values and footprints to channel 1 (scripted).
10. 10 nF across T+/T- is the MAX31855 recommendation (p11); 100 nF at VCC.
11. Grounded probes: each island has its own ground, so no DC path from a neighbouring chip's T- switch (p9; board nets only).
12. LDO output capacitor: TPSB 0.8 ohm max ESR (TPS p6), within 33 mohm-2.2 ohm, 10 uF over the 4.7 uF minimum (NCP1117 p9).
13. LDO needs no minimum load (p1).
14. DC-DC minimum load 0% (RFB p1). Island load about 5-8% (estimate), so output runs above 5 V; C107 is 16 V, LDO input limit 20 V.
15. DC-DC capacitive load about 10 uF direct, against 1000 uF (p1).
16. EN1/EN2 open = enabled (ISO773x p3, p27).
17. Default states: CS high, MISO high when the input side is unpowered (p27).
18. Buffer enable: active-low OE = CS, one driver at a time in normal use.
19. Logic levels at 3.3 V: ESP32, ISO7731, AHC125, MAX31855 all compatible. Island pull-ups go to +3V3_ISO.
20. SPI timing: 18.5 + 40 + 18.5 + 13 = 90 ns worst case SCK fall to host MISO. 4 MHz (125 ns half period) closes on paper; 5 MHz does not leave useful margin. Use 1 MHz. CS fall to data about 150 ns.

## Notes
- MISO floats at the host when all CS are high: enable the ESP32 pull-up.
- BTN has no pull-up, debounce or ESD part: firmware pull-up needed.
- Data updates only while CS is high (MAX31855 p9) and conversion takes up to 100 ms: do not poll faster.
- LilyGO header P2 carries 3V3, 5V, GND and GPIO1, 2, 3, 10-13: enough for all ten J1 signals. GPIO3 is a strapping pin; best used for BTN. No pin map is recorded in the repo.
- Inference: up to 75 pF per DC-DC (RFB p2) can couple mains-frequency common mode into a floating input during fault detection. Firmware should require repeated fault flags before alarming.
- One 10 uF at the 5 V entry serves four converters; Recom's class A filter shows 6.8 uF per converter. No test points or power LED.

## Not verified
- MAX31855 fault thresholds and TVS leakage at millivolts: not published; bench only.
- Real +5V under load, and whether the received T-Display-S3 matches the 2024 schematic.
- Actual probe loop resistance (order spec says under 10 ohm) and wire colours.
- DigiKey part-number-to-MPN mapping; taken from the design notes.
- DG127 and CL21 PDFs have no text layer; not read. DG127 has no electrical polarity.
- Layout, creepage, thermal: outside this review.
