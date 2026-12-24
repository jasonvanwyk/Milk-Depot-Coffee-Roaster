# PCB layout and DFM review: tc-board-4ch (24 December 2026)

Reviewed: scratchpad `silk/` copy. Footprint positions, tracks and vias are identical to the live project board (scripted comparison); only silk/text differs.
CRITICAL 0, WARNING 6, INFO 8.

## WARNING
W1 **C106/206/306/406 (ISO7731 VCC2 bypass) placed at the wrong end of the island.** The schematic draws it on U102 pin 16. PCB: C106 (73.5, 96.0), U102.16 (64.45, 71.15): 27.3 mm straight, 39.6 mm by track. Nearest other 3V3_ISO cap is C101, 19.3 mm by track. TI ISO773x section 8.3: 0.1 uF at VCC1 and VCC2 "as close to the supply pins as possible". Same on all 4 channels. The host-side C105 is correct (~2.4 mm).
   Fix: C106 to about (64.15, 73.45), rot 180; delete old 3V3 stub (71.54,92)-(71.54,94.99)-(73.5,96.95); short 0.4 mm GND track from C106.2 to U102.15. +22 mm per channel.
W2 **No ground stitching vias anywhere.** 69 vias, none on GND or any GND_ISO. Each island's B.Cu plane (912 mm2) touches the circuit only at PSx01 pin 4. MAX31855 GND (U101.1) reaches PS101.4 only through F.Cu: 56.7 mm path on CH1 (straight 21.2), through a neck under 0.3 mm beside C106 at (74.9, 95.4). CH2-4: 50.5 mm, neck under 0.4 mm. U102.15 to U101.1 is 64.1 mm around, while SCK/CS/MISO run ~10 mm direct. Host: U1.7 is on a 21.8 mm2 F.Cu fragment that joins the main GND pour via J1 pin 1 (plus a 0.25 mm track via C205/U202).
   DC current is small, so it should function (inference); it wastes the plane and adds common impedance/noise.
   Fix: ~11 vias per island + ~11 host, 0.6/0.3.
   W1+W2 fix trialled together on a scratch copy (`fix2.py`, `fix/tc-board-4ch/`): 44 island + 11 host vias, 0 clearance errors, 0 unconnected, island gaps unchanged. Remaining: 4 courtyard overlaps C106/R101 at y 73.5 (at y 73.25 it overlapped U102's instead). The script found no legal via spot near U1.7.
W3 **No functional labels.** Zero board-level text on either side: no T+/T-, channel names, J1 pin names, board name/revision/brand. J1 is an unkeyed 10-way header with GND/+5V/+3V3 on pins 1-3 and signals on 4-10: a reversed ribbon puts +5V on CS4 and 3V3 on CS3.
W4 **H3/H4 screw heads sit over island copper.** GND_ISO1 / GND_ISO4 starts 1.85 mm from hole centre on both layers; an M3 pan head is ~3 mm radius, so solder mask is the only insulation. H1/H2 are over host GND. Harmless with isolated screws in plastic; defeats isolation if screws share metal. Fix: 3.5 mm radius copper keepout on both layers at H1-H4.
W5 **Cold junction and heat.** MAX31855 datasheet: device and cold junction at the same temperature; avoid heat sources nearby. U101 is 28.8 mm from J101 (centre y 83.0 vs pin y 111.8), while PS101 body is ~4.6 mm and U103 ~3.4 mm away. RFB idle draw 25-30 mA at 5 V = 125-150 mW each. Likely reads slightly high (inference, not quantified). Not a blocker: calibrate warm, in the enclosure. Moving parts would be a re-layout.
W6 **Tantalum has no + mark.** C108 etc: pad 1 (+3V3_ISO) at x 71.54, right-hand side; net correct. Silk only has a closed end on the + side. AVX band = anode, easily read as cathode. Fix: "+" by pad 1.

## INFO
- Silk lines are 0.12 mm; JLCPCB lists 0.15 mm minimum. Text 1.0/0.15 meets the minimum.
- J2 annular ring 0.225 mm: JLCPCB recommends 0.25, absolute minimum 0.18. Stock footprint.
- Via (73.69, 58.4) hole edge is 0.1 mm from U1 pin 1 pad (annulus overlaps pad, tented). Possible slight solder wicking (inference).
- 4 parity warnings: PSx01 uses the local SlotCut footprint, symbol names the stock one. Update symbol field, or "Update PCB" may swap it back.
- PSx01 pin 1 / U102 pin 1 arrows sit side by side; both correct.
- D101 etc are bidirectional; the silk bar is irrelevant.
- Slots line up at y 65.7-67.3 leaving 28 mm of 96 mm FR4 (2 mm webs at narrowest). Adequate in inference; do not flex or pry.
- Tall parts for the enclosure: RFB 10.2 mm, DG127 10.1 mm, J1 pins plus cable housing.

## Checked and OK
- DRC (--refill-zones --severity-all --schematic-parity): 0 violations, 0 unconnected, 4 parity warnings.
- RFB-0505S: 0/2.54/7.62/12.7 mm, 1.0 mm drill, pin 1 and body side match the RECOM top view.
- ISO7731DWR: 9.3 mm row spacing, 0.6 mm pads, 1.27 pitch = TI DW0016B nominal; numbering and nets match.
- DG127: 5.08 mm, 1.4 mm drill (pin 1.0 x 0.6), 3.9/4.2 mm body offsets; wire face flush with board edge y 116.
- JST PH: 2.0 mm, 0.75 mm drill (JST 0.7 +0.1/-0). D_SMA: 4.0 mm centres, 2.5 x 1.8 (Diodes 2.5 x 1.7). BLM21 vs Murata reflow land (1.2 gap, 2.4 span, 1.25 wide): pads 1.25 gap, 3.0 span, 1.2 wide, OK. TPS B case fits 3.5 x 2.8 body.
- Nets per pin: MAX31855, NCP1117 (1 GND, 2/tab OUT, 3 IN), SN74AHC125 correct.
- Isolation, both layers: host-island 3.0 mm; island-island 2.0 mm. Slots 1.6 mm wide (JLC NPTH slot min 1.0, tol +/-0.2); copper to slot 0.7 mm (JLC 0.2). DC-DC pads 0.99 mm from slot.
- Track 0.25 (0.4 +5V_ISO), via 0.6/0.3, THT rings 0.25-0.45 mm.
- Gerbers: 9 layers; closed 96 x 66 outline plus 8 slots, all in Edge_Cuts.gm1 (not in the drill file, as JLC wants). PTH 105, NPTH 4 x 3.2.
- F_Paste: 244 flashes = 244 SMD pads, no THT. B_Paste empty. Vias tented.
- J1-J2 body gap ~1.9 mm; J101 back to D101 pad ~1.15 mm; terminal screws accessible from above.

## Not verified
- MAX31855 land pattern 90-0096 (site did not respond); NCP1117 SOT-223 and SN74AHC125 lands judged from stock KiCad footprints, SOT-223 drawing not dimension-checked.
- Real parts on real boards (no 1:1 print check). Enclosure fit, screw/insert type, cable orientation at the display.
- Actual cold-junction error; JLCPCB's CAM response to the 2 mm webs.
- DG127 has no manufacturer pin number; pin 1 = T+ is this design's convention (left pole seen from above with wire face towards you).
