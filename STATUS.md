# Project Status - Milk Depot Coffee Roaster

**Last Updated:** 2026-12-24
**Quote Ref:** PO P00041 (thermocouples)
**Status:** Development
**Payment Terms:** Invoice on delivery (GPA Trading)

---

## Current Phase: Development

**Direction (30 September 2026):** LilyGO T-Display-S3 as controller and display, plus one custom 4-channel thermocouple board (3 channels used), each channel isolated because the probes are grounded-junction. Both go in one 3D-printed enclosure.

The Pi and HMI screen running Artisan are unchanged. The Nano/stripboard plan, the 20×4 LCD and the full-system ESP32 PCB are dropped.

**Board (24 December 2026):** PRE-TC4 Rev A, 96 × 67.5 mm. Schematic, layout and labels finished; pre-order review done, all fixes applied, all checks clean, 1:1 paper check passed. Ordered from JLCPCB 24 December 2026.

Design notes: `docs/2026-09-30-tc-board-design-notes.md`.

---

## Task Status

### Completed

| Task | Completed | Notes |
|------|-----------|-------|
| Git repository setup | 2024-12-30 | GitHub remote configured |
| Artisan v3.4.0 installation | 2024-11-10 | On Raspberry Pi 4 |
| Arduino TC4 firmware | 2024-12-30 | 3-channel MAX31855 support |
| Helper scripts | 2024-12-30 | compile, upload, detect, monitor |
| Serial communication verified | 2025-11-10 | 115200 baud, TC4 protocol working |
| Technical documentation | 2024-12-30 | BOM, wiring, protocol, specs |
| Thermocouple specification | 2026-01-12 | Custom probe specs finalized |
| Quote from GPA Trading | 2026-01-23 | 6 probes quoted, pricing accepted |
| PO P00041 placed | 2026-02-02 | Thermocouples ordered |
| Thermocouple delivery | 2026-03-13 | 6x custom K-type probes received |
| Invoice + payment | 2026-02-24 | Invoice received, POP sent same day |
| All BOM components procured | 2026-03-13 | Thermocouples from GPA, rest locally |
| KiCad tooling installed | 2026-03-13 | MCP servers + skills for schematic/PCB design |
| RPi SSH access | 2026-03-13 | 10.0.10.102, user jason, key-based auth |
| KiCad schematic created | 2026-03-13 | Arduino Nano, 2x MAX31855, OLED, 100nF caps |
| OLED bezel designed | 2026-03-13 | OpenSCAD snap-fit bezel (`3d-prints/oled-bezel.scad`) |
| OpenSCAD bezel rendered | 2026-03-13 | STL exported (25KB), PNG previews from 4 angles |
| FreeCAD bezel redesign | 2026-03-13 | Manual design with real caliper measurements (WIP) |
| WireViz installed | 2026-03-13 | v0.4.1, for wiring diagram generation |
| WireViz wiring diagram | 2026-03-17 | YAML source + PNG/SVG/HTML output with BOM |
| Fritzing breadboard layout | 2026-03-17 | Nano + 2x MAX31855 + OLED + caps, verified |
| WIRING.md rewrite | 2026-03-17 | Updated from 3-channel UNO to 2-channel Nano |
| OLED 5V confirmed | 2026-03-17 | Onboard voltage regulator visible on PCB back |
| Firmware updated for Nano 2-channel | 2026-03-18 | TC4 protocol + SH1106 OLED + MAX31855 hardware |
| First power-up test | 2026-03-18 | Firmware works, OLED works, knockoff MAX31855 smoked |
| Redesign decision | 2026-03-18 | ESP32 + genuine MAX31855 ICs + custom PCB + 2.42" OLED |
| Component sourcing | 2026-03-18 | DigiKey ZA (MAX31855KASA+) + Mantech (ESP32 KS5019) |
| BOM v2.0 rewrite | 2026-03-20 | ESP32 redesign, specific 0805 MPNs, DigiKey order checklist |
| DigiKey cart cross-reference | 2026-03-20 | All passives confirmed in Fairfield combined order |
| OLED display selected | 2026-03-20 | Adafruit 2719 (SSD1305), DigiKey 1528-1591-ND — superseded by LCD |
| Display switched to LCD | 2026-03-23 | Keyestudio MD0074 20×4 I2C LCD (Mantech 15M8244, R184.47 ex-VAT) |
| BSS138 level shifters added | 2026-03-23 | BSS138CT-ND × 4, for 3.3V↔5V I2C on custom PCB |
| PCB strategy decided | 2026-03-23 | MAX31855 breakout board first, then full system PCB |
| DigiKey unified order placed | 2026-03-28 | Via Fairfield project (FD-PROC-010), roaster parts included |
| KiCad 10 project scaffolded | 2026-03-28 | New project with JLCPCB design rules, old schematic archived |
| Schematic symbols placed | 2026-03-30 | ESP32, 2× MAX31855, 2× BSS138 — validated against datasheets |
| BSS138 sourced from Mantech | 2026-03-30 | Stock 35M3468, R1.20 each (ON Semi, SOT-23) |
| 4-channel board schematic | 2026-10-07 | `kicad/tc-board-4ch/`, root + channel sheet ×4, ERC 0 violations |
| Footprint check + chassis decision | 2026-10-07 | DG127 footprint added to `kicad/libs/milk-depot.pretty/`; chassis network left out (grounded probes) |
| PCB placement, slots, holes | 2026-10-08 | 96 × 66 mm 2-layer, 82 parts placed by script, isolation DRC rules, 0 copper violations |
| Ground zones | 2026-10-08 | Host GND + 4 GND_ISO islands, both layers, fills verified by SVG, 0 isolation violations |
| Island routing | 2026-10-08 | All 4 islands routed in the GUI, 8 vias each, +5V_ISO 0.4 mm, 0 copper violations, unconnected 137 → 37 (host only) |
| Host routing plan | 2026-10-08 | `kicad/tc-board-4ch/host-routing.py` + `docs/2026-10-08-host-routing-plan.md`; 5 part moves, 75 tracks, 37 vias; DRC-clean on scratch copy |
| Host routing applied + verified | 2026-10-08 | Script applied to the real board: 0 unconnected, 0 copper errors. Netlist 276/276, net classes clean, isolation rules proven by planted tracks, gaps 2.0/3.0 mm measured, `geom-audit.py` + `zone-audit.py` 0 violations |
| Isolation parts, display, buttons, hot plate received | 2026-10-26 | Odoo P00173, P00174, P00175, P00179 |
| Pre-order review and fixes | 2026-12-24 | 0 critical; fixes in commit `41dca8f`; reports `docs/research/2026-12-24-pcb-review-*.md` |
| 5 V supply bench test | 2026-12-24 | 4.717 V at about 140 mA with a 5 V 2 A supply on the Pi; 4.53 V with the Lenovo 65 W adapter |

### Session Completed Items (24 Dec 2026 — pre-order review)
- [x] ~~Four-part design review: schematic, layout, power and accuracy, host integration~~
- [x] ~~All review fixes applied to the real board and schematic; DRC, ERC and parity 0~~
- [x] ~~Labels, channel names, probe polarity and Precept branding added~~
- [x] ~~5 V supply bench test~~
- [x] ~~1:1 print sheet made, printed and scale confirmed~~
- [x] ~~1:1 paper check with the real parts~~
- [ ] J1 header, housing and leads (Mantech codes found; shop reopens 4 Jan 2027)
- [x] ~~Gerbers, stencil and JLCPCB order~~
- [x] ~~JLCPCB invoice filed and entered as a draft Odoo bill (id 6317)~~
- [ ] Change bill 6317 to the rand amount on the FNB statement, then post (Jason)
- [ ] Leaded Sn63/Pb37 paste, board thermometer, official Pi 4 supply

Older sessions: `docs/archive/SESSION-INDEX.md`.

### In Progress

| Task | Status | Notes |
|------|--------|-------|
| DigiKey orders shipped & received | DONE | #122880837 (37 items) + #123184654 (ICs). All roaster parts on hand. |
| Mantech LCD + screw terminals received | DONE | #178252 (MD0074 LCD) + #210901 (DG127 terminals, headers) |
| BSS138 from Mantech | NOT NEEDED | Dropped from design — digital isolators handle the voltage levels |
| Full-system ESP32 schematic | ABANDONED | Replaced by T-Display-S3 + isolated breakouts |
| Isolation parts order (DigiKey) | RECEIVED | 30 Sep 2026, Odoo P00173. 9 lines, enough for 2 boards |
| T-Display-S3 order (AliExpress) | RECEIVED | 30 Sep 2026. 1× non-touch, unsoldered pins, LilyGO Official Store, ref 3076608492140357, R373.98 incl. shipping. **Received 15 Oct 2026** (Speedaf ZA000445686R, customs R202.95). Landed cost R576.93 |
| Panel buttons order (AliExpress) | RECEIVED | 2 Oct 2026. 10× 16 mm flat-head momentary 1NO, no LED, pre-wired, DIANQI Electric Official Store, ref 3076815630860357, R329.00. **Received 15 Oct 2026** (Speedaf ZA000449691R, customs R109.45). Landed cost R438.45 (R43.85 each) |
| Hot plate order (AliExpress) | RECEIVED | UYUE 946C 200×200 mm, 600 W, 220 V, ref 3076880346740357, R2,556.99. Received 26 Oct 2026 (Odoo P00179, WH/IN/00069) |
| Hot plate customs (UPS B600R573SVF) | PAID | R362.25 paid 15 Oct 2026 (VAT R27.60 + UPS fees R334.65). See `correspondence/2026-10-15-16_email.md` |
| Hot plate landed cost | CHECK | R2,556.99 + R362.25 + any further UPS invoice. Bill 6019 posted and paid 16 Oct; landed costs go on the receipt |
| Spare RFB-0505S | BOUGHT | Supplier and quantity not recorded |
| Buy remaining parts | TODO | Optional second T-Display-S3. Display cable: 10-way Dupont ribbon, no purchase needed |
| Bench-test T-Display-S3 USB with Artisan | TODO | Not a blocker; firmware fix and UART fallback known |
| Footprint check before layout | DONE | 7 Oct 2026. DG127 custom footprint; chassis network left out |
| PCB placement, slots, holes | DONE | 8 Oct 2026. Board size now 96 × 67.5 mm |
| Ground zones | DONE | 8 Oct 2026. Host + 4 islands, both layers; 60 ground vias added 24 Dec 2026 |
| Island routing | DONE | 8 Oct 2026. 4 islands, 32 vias, DRC clean on copper |
| Host routing | DONE | 8 Oct 2026 |
| Order PCBs | ORDERED | 24 Dec 2026, JLCPCB W2026122421480867: 5 boards + top stencil, US$52.50, DHL Express |
| J1 connector parts | TODO | Mantech: header 14MB-941 (R5.04), housing 72M7908 (R2.36), LEAD-2510 leads (R2.85 each), ex VAT. Genuine Molex 13M7733 was "restocking soon" |
| Hand-assemble the board | TODO | SOIC-8 MAX31855, SOIC-16W isolators, 0805 passives |
| Port firmware to ESP32-S3 | TODO | 3 channels, TFT pages, page button, TC4 protocol |
| Design + print enclosure | TODO | T-Display-S3 window, panel button, 4-channel board, probe entries |
| Clone repo to RPi | TODO | Old ~/artisan/ dir exists, needs proper clone |
| Sensor calibration | TODO | Ice water + boiling water tests |
| Mount probes in roaster | TODO | BT, ET and FT positions |
| First test roast | TODO | Full integration test |

---

## Financial Summary

### GPA Trading (PO P00041) - Thermocouples

| Item | Qty | Unit Price | Total | Status |
|------|-----|-----------|-------|--------|
| 35mm/2.5mm K-type probe | 2 | R370 | R740 | Delivered |
| 50mm/3.0mm K-type probe | 2 | R395 | R790 | Delivered |
| 70mm/3.0mm K-type probe | 2 | R415 | R830 | Delivered |
| 1/8" SS compression fitting | 6 | R550 | R3,300 | Delivered |
| **Subtotal** | | | **R5,660** | Nett, Ex VAT |
| **VAT (15%)** | | | **R849** | |
| **Total incl. VAT** | | | **R6,509** | |

### Redesign Components (Estimated — March 2026 plan, superseded)

DigiKey isolation parts order of 30 September 2026: placed and paid; order number and total not yet recorded here.

LilyGO T-Display-S3 ×1, AliExpress ref 3076608492140357, 30 September 2026: R344.00 + R29.98 shipping = R373.98, paid by card.

Panel buttons ×10, AliExpress ref 3076815630860357, 2 October 2026: R110.00 goods, R329.00 total, paid by card.

PRE-TC4 Rev A boards ×5 and top stencil, JLCPCB W2026122421480867, 24 December 2026: boards US$2.00 + stencil US$7.22 + DHL US$48.28 − coupon US$5.00 = US$52.50, paid by card. Import VAT and DHL fees to follow. Odoo draft bill id 6317 in USD, waiting for the rand amount from the bank.

| Item | Qty | Est. Cost | Source | Notes |
|------|-----|-----------|--------|-------|
| MAX31855KASA+ IC | 5 | ~R900 | DigiKey ZA | 2/board × 2 boards + spare |
| ESP32-WROOM-32 USB-C (KS5019) | 1 | R238.20 | Mantech | Dev board for prototyping |
| Keyestudio 20×4 I2C LCD (MD0074) | 1 | R184.47 | Mantech | HD44780 + PCF8574 backpack |
| BSS138 N-MOSFET (SOT-23) | 4 | ~R4 | DigiKey | I2C level shifting (3.3V↔5V) |
| 10nF ceramic caps | 5 | ~R10 | DigiKey | Thermocouple input filter |
| 2-pin screw terminals | 6 | ~R50 | DigiKey | Thermocouple connections |
| Custom PCB | 5 | ~R80-100 | JLCPCB | Bundle with Fairfield order |
| **Estimated Total** | | **~R1,470-1,510** | | |

---

## Key Decisions Made

1. Custom K-type probes from GPA Trading instead of off-the-shelf Olimex (better specs, compression fittings, food-grade 316L SS)
2. TC4 protocol for Artisan integration (command/response, not continuous output)
3. **2-channel system** (revised from 3): BT + ET via shared SPI bus with individual CS lines
4. **Arduino Nano** (revised from UNO R3) — smaller footprint, USB-C
5. Bare tinned wire termination (direct to MAX31855 screw terminals, no connectors)
6. 6 probes ordered (2 of each size) for positioning flexibility and spares
7. USB power from RPi sufficient (~48mA total), no barrel jack needed
8. 100nF ceramic decoupling caps on each MAX31855 VCC/GND
9. 50×70mm veroboard selected (fits enclosure 61×80×23mm better than 60×40mm)
10. Thermocouple assignment: 35mm/2.5mm for BT, 50mm/3.0mm for ET
11. **ESP32-WROOM-32E** replaces Arduino Nano — 3.3V native, WiFi, more GPIO/RAM
12. **Genuine MAX31855KASA+** on custom PCB — knockoff modules unreliable (one smoked)
13. ~~**2.42" OLED** — Adafruit 2719 (SSD1305)~~ **SUPERSEDED** by decision 18
14. **Custom PCB** instead of veroboard — ESP32 + MAX31855 ICs directly on board
15. **Separate PCB** from Fairfield project — different purpose, only 2 boards needed
16. **0805 for all SMD passives** — optimal for hand soldering, matches Fairfield order
17. **5mm pitch screw terminals** for thermocouple connections — easier hand assembly than 3.5mm
18. **20×4 I2C LCD** — Keyestudio MD0074 (HD44780 + PCF8574) replaces OLED — no driver issues, no burn-in, better readability, cheaper
19. **BSS138 level shifters** for 3.3V ESP32 ↔ 5V LCD I2C on custom PCB (direct connection OK for prototype)
20. **MAX31855 breakout board first** — validate thermocouples with dev board before designing full system PCB
21. **Per-breakout galvanic isolation (MD-TC-BRK v1.1)** — probes are grounded-junction; isolated DC-DC + digital isolator on each breakout (22 April 2026)
22. **3 channels again** (BT, ET, FT) — one isolated breakout per probe (April 2026, supersedes decision 3)
23. **LilyGO T-Display-S3** as controller + display — supersedes decisions 4, 11, 14, 18, 19 (30 September 2026)
24. **Single custom 3D-printed enclosure** for T-Display-S3 + thermocouple board, designed and printed in-house (30 September 2026)
25. **One 4-channel thermocouple board** (3 fitted) instead of three breakouts, each channel on its own isolated island — supersedes the separate-breakout part of decision 21 (30 September 2026)
26. **Isolation parts:** ISO7731DWR isolator, Recom RFB-0505S DC-DC, SN74AHC125 MISO buffer, tantalum output capacitor on the NCP1117 (30 September 2026)
27. **Board name PRE-TC4 Rev A** — Precept naming, not "MD" for the client (24 December 2026)
28. **J1 is a keyed Molex KK-254 10-way** — a plain header could be plugged in backwards and damage both boards (24 December 2026)
29. **J3 5V IN added but not fitted** — fallback feed from the Pi if the 5 V through the display is too low (24 December 2026)
30. **Channel order CH1 ET, CH2 BT, CH3 FT, CH4 spare; probe wires yellow +, red −** (24 December 2026)

---

## Contact Log

| Date | Type | Summary |
|------|------|---------|
| 2026-01-12 | Email | Sent quote request to Sam Hattingh (GPA Trading) for 6 custom K-type probes |
| 2026-01-23 | Email | Sam quoted prices. Jason accepted, mentioned sending full BOM with PO |
| 2026-02-02 | Email | Sent PO P00041 for thermocouples. Quenton needs them urgently |
| 2026-02-02 | Email | Sam confirmed order |
| 2026-02-09 | Email | Jason reminded Sam about invoice + banking details |
| 2026-02-09 | Email | Sam said he'll invoice once goods arrive |
| 2026-02-23 | Email | Jason sent waybill GTRCLK, Courier Guy collecting 24 Feb |
| 2026-02-24 | Email | Sam confirmed courier collected, sent invoice (attached) |
| 2026-02-24 | Email | Jason sent proof of payment |
| 2026-03-04 | Email | Jason sent RFQ for remaining BOM items |
| 2026-03-13 | Email | Sam and Jason agreed remaining BOM not worth supplying via GPA |

---

## Files Reference

- `README.md` - Project overview
- `RESUME.md` - Quick resume context
- `CLAUDE.md` - AI assistant instructions
- `correspondence/` - Supplier correspondence
- `docs/` - Technical documentation
- `kicad/` - KiCad schematic project + generator script
- `3d-prints/` - 3D printable parts (OLED bezel + Printables mounting frame)
- `FreeCad/` - FreeCAD bezel front + back piece projects
- `fritzing/` - Fritzing breadboard layout + imported parts (.fzpz)
