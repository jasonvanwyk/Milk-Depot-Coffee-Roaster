# Project Resume

## Right Now
**Phase:** Development — thermocouple board PRE-TC4 Rev A ordered from JLCPCB on 24 Dec 2026; waiting for the boards, and for J1 and solder paste to be bought.

**Last (24 Dec 2026, pre-order review):**
- Four-part design review: 0 critical findings. Reports in `docs/research/2026-12-24-pcb-review-*.md`.
- All fixes applied to the real board and schematic (commit `41dca8f`): isolator capacitors moved beside the chips, 60 ground vias, keyed Molex J1, optional 5V IN connector (J3), copper clear of the screw holes, labels and Precept branding.
- Checks on the real files: DRC 0, unconnected 0, schematic parity 0, ERC 0, isolation gaps 0 violations. Board is now **96 × 67.5 mm**.
- 5 V bench test at the display's 5V pin, about 140 mA load: 4.717 V with a 5 V 2 A supply on the Pi (good); 4.53 V with the Lenovo 65 W adapter (too close to the 4.5 V limit).
- Jason viewed the board, schematic and 3D view in KiCad. The red "8" there is missing symbol libraries this design does not use.
- 1:1 paper check passed. Fitted for real: RFB-0505S, MAX31855, SN74AHC125, NCP1117, tantalum, SMA diode, 0805, green terminal. Not fitted: ISO7731, J1, J2, M3 (standard KiCad footprints, accepted).
- `JLCJLCJLCJLC` marker removed from the back (JLCPCB only offered "Remove Mark"); DRC, ERC and parity still 0. Gerbers checked by drawing them back from the zip.
- **JLCPCB order W2026122421480867 placed and paid by Jason:** 5 boards, HASL with lead, plus top stencil. US$52.50, DHL Express. Import VAT and DHL fees not included.

**Next:**
1. Watch for a JLCPCB email about the boards; the 8 slots must stay as open cut-outs. Their order page lists the stencil as 380 × 280 mm although the cart said 150 × 120 mm: confirm which. Either size works.
2. Buy J1 parts from Mantech (closed until 4 Jan 2027): header 14MB-941, housing 72M7908, ready-crimped LEAD-2510 wires. Ask them to confirm stock and that the leads fit the housing. Jason had a cart open on 24 Dec; not known if ordered.
3. Check the shelf for a 2-pin JST PH housing (PHR-2, Mantech 14M0252) for the page button.
4. Leaded Sn63/Pb37 paste and a board thermometer: no purchase found yet. Official Pi 4 supply for the finished unit.
5. JLCPCB bill is a **draft** in Odoo (id 6317, US$52.50). When the card charge lands on the FNB statement, change it to ZAR at that exact amount; Jason posts it. Then book the DHL import charge when it comes.
6. Ask Jason: create an Odoo task "PCB: finish and order" in project 16 and log the time? Asked 24 Dec, not answered.
7. While the boards are made: port the firmware, bench-test T-Display-S3 USB with Artisan, start the enclosure.
8. Assembly: `docs/2026-12-24-pcb-parts-pick-list.pdf` and `docs/2026-12-24-pcb-assembly-guide.pdf`.

**Blocked:** Assembly waits for the boards, J1 and paste. The Pi (10.0.10.102) did not answer on 24 Dec 2026.

## Quick Context
- Client: Quenton (Milk Depot) — coffee roaster temperature monitoring
- **Signal chain:** 3 probes → 4-channel isolated board → T-Display-S3 (own 1.9" screen + page button) → USB → Raspberry Pi 4 running Artisan → HMI screen (already owned)
- **Probes are grounded-junction** — per-channel isolation is required whatever the controller. Possibly what killed the first prototype's MAX31855.
- **Schematic rule:** power symbols (`+5V`, `+3V3`, `GND`) only on the host side. Island nets are local labels, so each channel gets its own copy.
- **How Claude checks:** copy the board to the scratchpad, run `kicad-cli pcb drc --refill-zones --save-board --severity-all --schematic-parity`, and look at an SVG or render.
- **Editing rule:** never edit the board while KiCad has it open; bulk edits only with the editor closed and a backup. Generate routing by script and let DRC judge it; never work clearances out in reasoning.
- **T-Display-S3:** 1.9" IPS, native USB. Glance display, pages cycled by a panel button. Its 5V pin is USB 5 V through a diode.
- **Proposed pins (not bench-tested):** SCK 13, MISO 12, CS1 11, CS2 10, CS3 2, CS4 1, BTN 21.
- **Channels:** CH1 ET, CH2 BT, CH3 FT, CH4 spare. Probe wires: yellow +, red −.
- **USB plan:** firmware in TinyUSB CDC mode with `enableReboot(false)`; fallback is UART0 through a USB-serial adapter.
- **Received (Odoo):** DigiKey isolation parts P00173, T-Display-S3 P00174, panel buttons P00175, hot plate P00179 (26 Oct 2026). Order refs are in `STATUS.md`.
- **No longer in the design:** Arduino Nano + stripboard, MD0074 20×4 LCD, BSS138 level shifters, full-system ESP32 PCB, `kicad/breakout-max31855/`.
- RPi 4 via SSH at 10.0.10.102 (user: jason, key-based auth)

## Development Plan
1. ~~Probes delivered and confirmed grounded-junction~~ ✓
2. ~~Choose controller + display~~ ✓ T-Display-S3
3. ~~Order isolation parts, T-Display-S3 and panel buttons~~ ✓
4. ~~4-channel schematic, ERC clean~~ ✓ 7 Oct 2026
5. PCB layout: ~~placement, slots, holes, ground zones, island routing, host routing~~ ✓ 8 Oct 2026 → ~~silk tidy, review, fixes, paper check, JLCPCB order~~ ✓ 24 Dec 2026 → boards arrive
6. Hand-assemble the board
7. Port firmware to ESP32-S3: 3 channels, display pages, page button, TC4 protocol
8. Design and print the enclosure
9. Clone repo to RPi properly
10. Calibrate (ice water + boiling water)
11. Mount probes in roaster, first test roast with Artisan

## Key Files
- `kicad/tc-board-4ch/tc-board-4ch.kicad_pcb` — the board, PRE-TC4 Rev A; `.kicad_dru` — isolation DRC rules; `.kicad_pro` — net classes
- `kicad/tc-board-4ch/host-routing.py` — host routing generator (moves + tracks + vias), run as `python3 -I host-routing.py in.kicad_pcb out.kicad_pcb`
- `docs/2026-10-08-host-routing-plan.md` — move table, lane table, per-net step list (applied 8 Oct 2026)
- `kicad/tc-board-4ch/geom-audit.py`, `zone-audit.py` — independent clearance audits, second opinion to DRC; run after any copper edit (args: `.kicad_pcb .kicad_pro`). `zone-audit.py` lists 50 same-class entries that are false alarms; its cross-class count must be 0
- `kicad/tc-board-4ch/tc-board-4ch.kicad_sch` + `channel.kicad_sch` — schematic, ERC clean
- `kicad/libs/milk-depot.kicad_sym` — custom symbols; `milk-depot.pretty/` — DG127, slotted DC-DC and Precept logo footprints
- `docs/2026-09-30-tc-board-design-notes.md` — design rules, pinouts, order, footprint check, Rev A changes and 5 V readings
- `arduino-firmware/tc4_emulator/tc4_emulator.ino` — Nano firmware, to be ported
- `docs/BOM.md`, `docs/WIRING.md` — stale (pre-isolation, pre-T-Display-S3)
- `docs/archive/SESSION-INDEX.md` — older sessions
