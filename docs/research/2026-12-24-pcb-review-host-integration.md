# System-integration review: tc-board-4ch to LilyGO T-Display-S3 (non-touch) to Pi 4 / Artisan 3.4.0

24 December 2026. Read-only review of scratchpad/silk/tc-board-4ch. Nothing bench-tested.
Counts: CRITICAL 0, WARNING 3, INFO 11.

## Primary sources
- LilyGO repo (main): schematic/T_Display_S3.pdf (sheet dated 4/29/2024), image/T-DISPLAY-S3.jpg (pin map), examples/factory/pin_config.h, README, dimensions/t-display-s3-pcb.stp. Copies in review-sys/src/.
- ESP32-S3 datasheet v2.2: pin table (p16-18), Table 2-2 glitches, Tables 3-1 and 3-5 strapping, 5-1 / 5-4 limits.
- Repo datasheets: ISO7731, SN74AHC125, RFB, MAX31855, NCP1117.
- Artisan v3.4.0 src/artisanlib/comm.py lines 1721-1730, 6706 onward.
- Netlist exported from the reviewed schematic (net.net); PCB read through pcbnew.

## T-Display-S3 headers (schematic P1/P2, agrees with pin-map photo)
Pin 1 is the USB end. Rows 22.86 mm apart, 2.54 mm pitch (STEP).

| Pin | P2 | P1 |
|---|---|---|
| 1 | +5V | 3V3 |
| 2 | GND | GND |
| 3 | NC | GND |
| 4 | NC | NC |
| 5 | GPIO13 | GPIO16 |
| 6 | GPIO12 | GPIO21 |
| 7 | GPIO11 | GPIO17 |
| 8 | GPIO10 | GPIO18 |
| 9 | GPIO3 (strap) | GPIO44 (U0RXD) |
| 10 | GPIO2 | GPIO43 (U0TXD) |
| 11 | GPIO1 | GND |
| 12 | 3V3 | GND |

13 GPIOs on headers. Remove GPIO3 (strap) and 43/44 (UART0): 10 usable, 7 needed, 3 spare (16, 17, 18). Enough pins.

Used elsewhere on the display board: LCD 5-9, 38-42, 45-48; LCD power 15; battery 4; buttons 0, 14; USB 19/20; flash and PSRAM on the SPI pins and 33-37.

## Proposed map

| J1 | Signal | Display pin |
|---|---|---|
| 1 | GND | P2-2 |
| 2 | +5V | P2-1 |
| 3 | +3V3 | P1-1 (or P2-12) |
| 4 | SCK | GPIO13, P2-5 |
| 5 | MISO | GPIO12, P2-6 |
| 6 | CS1 | GPIO11, P2-7 |
| 7 | CS2 | GPIO10, P2-8 |
| 8 | CS3 | GPIO2, P2-10 |
| 9 | CS4 | GPIO1, P2-11 |
| 10 | BTN | GPIO21, P1-6 (alternate GPIO16) |

- Signals run in J1 order down P2, so the only P2 crossing is GND/5V. 3V3 and BTN go to P1.
- GPIO matrix routing, not the FSPI IO_MUX pins; fine at 1 MHz.
- GPIO10-13 are the SD-shield pins; no shield here.
- 16/17/18/21 also run to the LCD FPC as touch lines. The schematic is shared by both versions and shows 10K pull-ups on 17/18 and 100K on 16; whether they are fitted on non-touch is unknown, and none matters for BTN.
- GPIO3 is a usable fallback: at default eFuse the strap is ignored (Table 3-5).
- Do not put BTN or CS on GPIO43: U0TXD prints the ROM boot log.

## Reset and boot
- None of the chosen pins is a strapping pin. No internal pulls at reset (pin table). GPIO1/2/10-13 have a ~60 us low glitch at power-up (Table 2-2); GPIO21 is not listed.
- CS1-CS4 have no host-side pull-up resistor, but each ISO7731 (non-F) input has an internal 1.5 M pull-up (Fig 7-3), and the same net drives the AHC125 enable (max +/-1 uA leakage). CS idles high while the ESP32 is in reset. Weak, but no clock is running then.
- If several buffers were enabled at once: deselected chips give MISO_ISO high through R_02, so all buffers drive high and do not fight (inference).
- Button held at boot: no effect on GPIO21.

## WARNING 1: J1 is unkeyed, unlabelled, with 5V beside both GND and 3V3
Evidence: J1 is PinHeader_1x10 vertical; pads GND 84.00, +5V 86.54, +3V3 89.08. Zero gr_text on the PCB: silk carries only reference designators and outlines.
Current paths below are inferred from datasheet limits, not measured.

| Mis-mate | What meets what | Consequence |
|---|---|---|
| Reversed | 5V on CS4; 3V3 on CS3; true GND on BTN only; GPIO outputs on +5V, +3V3, GND | No direct rail-to-rail short. CS4 at ~4.7 V exceeds the ISO7731 input limit (VCC+0.5 V); its input diode feeds the +3V3 net and so the CS3 GPIO. U402 and the ESP32 pin at risk. |
| One pin toward pin 10 | GND on +5V, 5V on +3V3, 3V3 on SCK; board GND open | Logic runs from 5V, so U1 can drive ~5 V MISO into an ESP32 GPIO (VIH max VDD+0.3 V). ESP32 pin at risk. |
| One pin toward pin 1 | 5V on board GND, 3V3 on +5V, SCK on +3V3; true GND off the end | Host chips and DC-DC inputs reverse-biased; current returns through ESP32 GPIOs and the 3V3 rail. Worst case: board and ESP32 at risk. |
| Slipped Dupont at pins 2/3 | 5V to 3V3 | ESP32 supply absolute max is 3.6 V. |

Display end too: 5V is P2-1 and 3V3 is P2-12, so a 12-way housing fitted to P2 backwards swaps 5V with 3V3 and puts GND on GPIO1.

Fix: change J1 to the keyed 1x10 2.54 mm Molex KK-254 (KiCad Molex_KK-254_AE-6410-10A_1x10; footprint text gives 22-27-2101) with its crimp housing instead of Dupont. Same pitch and pin order. Overlay check: its body hits no courtyard; it overhangs the board edge by 0.42 mm. KiCad's footprint uses 1.19 mm holes against 1.0 mm now, so re-run DRC after the swap. Print the signal name at every J1 pin and a clear pin 1 mark. Labels alone reduce the risk; keying prevents reversal and offset at J1.
At the display end solder the wires, or use separate labelled housings. First power-up: meter 5V, 3V3 and GND at the ribbon before connecting the board.

## WARNING 2: no functional labels
Evidence: as above. J101-J401 do not say which channel or which side is + ; J2 does not say button. T+ is the left terminal seen from above with the terminals toward you. A swapped pair makes the reading fall as temperature rises. ET/BT/FT swapped gives plausible but wrong curves.
Fix: silk CH1 ET, CH2 BT, CH3 FT, CH4 SPARE, + and - at each terminal, BTN at J2, plus board name, revision, date.

## WARNING 3: 5V reaching the DC-DCs is near the RFB minimum
Evidence: on the LilyGO schematic +5V is VBUS through Schottky D3 (1N5819), with no other USB path. RFB input range is 5 V +/-10%, so 4.5 V minimum. Assumed 0.3-0.4 V diode drop: 5.0 V VBUS gives ~4.6-4.7 V; 4.75 V gives ~4.35-4.45 V, below spec. RFB output tracks its input; NCP1117 needs up to 1.10 V dropout at 100 mA, i.e. 4.4 V in. Light load raises RFB output, which helps.
Fix: no layout change. Short good USB cable, Pi on its proper supply; measure J1-2 to J1-1 under load at bring-up and require 4.5 V or more, then check each +3V3_ISO. If low, feed 5V separately.

## Power budget (estimate)
- 5V: four RFB at 25-30 mA quiescent plus ~15-20 mA island load each: ~180-200 mA. Display board extra. Pi 4 USB limit is 1.2 A shared (seen quoted second-hand only).
- 3V3: header pin is the AP2112K output; LilyGO README limits it to 100 mA. Load is four ISO7731 at 5.4 mA max (~22 mA) plus U1. Pass.
- Ground current ~200 mA through one Dupont contact: tens of mV. Acceptable.

## SPI
- Read-back delay from SCK fall at 3.3 V: ISO 18.5 + MAX31855 tDO 40 + ISO 18.5 + AHC125 13 = 90 ns. Half period at 5 MHz is 100 ns: no margin once ribbon and ESP32 setup are added. Run 1 MHz; do not exceed 2 MHz.
- Allow 200 ns or more from CS low to first clock (tDV 100 ns plus the same path).
- 10-20 cm ribbon is fine at 1 MHz. SCK is three wires from the only GND and has no series resistor. If double-clocking appears, fit 100 ohm in the SCK wire at the display end or lower the pin drive strength (default 20 mA).

## Button
J2.1 to J1.10, J2.2 to GND, no parts on board. Works with the ESP32 internal pull-up (45 k typ) and firmware debounce. No ESD part on a panel-mounted metal button: optional 1 k in the BTN wire. Pre-wired leads need a JST PH 2-way plug.

## Artisan mapping: coherent
comm.py sends CHAN;1234 when ArduinoTC4_34 is configured with ET=1, BT=2, and parses ambient, ET, BT, chan3, chan4. CH1 ET, CH2 BT, CH3 FT, CH4 spare matches. Artisan strips the last two characters of each line, so firmware must end lines with CR LF (Serial.println does).

## Other INFO
1. No test points or power LED on the board. Display board has a green V3V LED. Usable probe points: J1 pins, C108/C208/C308/C408 for each island.
2. Reflashing uses the same USB-C port as Artisan, so the box can stay shut if that port is reachable. Recovery needs BOOT and RST on the display board: provide pinholes.
3. Enclosure is feasible: 96 x 66 mm, four 3.2 mm holes 3.5 mm in from the edges (89 x 59 mm centres), terminals flush on one long edge, J1 and J2 on the other. DC-DC height 10.2 mm; allow ~25 mm above the board for vertical plugs (estimate). Display board 62 x 26 mm (STEP).
4. H1/H2 sit in host GND pour, H3/H4 in CH1/CH4 island pour, 1.85 mm from hole centre. Metal screw heads rest on solder mask over that copper. Use plastic standoffs or separate inserts, never a shared metal plate.
5. /MISO floats when no channel is selected or the ribbon is off. Enable the internal pull-up so a lost link reads all ones (fault), not 0 C.
6. Existing tc4_emulator sends hard-coded 0.00 for channels 3 and 4; the new firmware needs FT added and must not hold stale readings on a fault.
7. LilyGO schematic shows no resistors on the USB-C CC pins, so a C-to-C cable may not power it (inference). Use A-to-C from the Pi.
8. Parts were ordered for two boards (design notes). A third needs more RFB, MAX31855 and tantalums.
9. Opening the port may reset the S3 over native USB; the project's own USB research already calls for a soak test.

## Not verified
- The delivered display board's revision, fitted resistors and actual 5V pin voltage.
- Damage outcomes in the mis-mate table (inferred).
- 1N5819 drop at this load; Pi 4 1.2 A limit from the official page.
- KK-254 part numbers beyond KiCad's footprint text, and local stock.
- Button lead length and gauge; Artisan port-open reset behaviour on hardware.
