# ESPHODIODE

Compact circular nine-channel photodiode instrument using an ESP32-S3 SuperMini.

**Rev A status:** owner-agreed architecture; implementation and physical qualification pending. Practical, simple, inexpensive, compact. No fabrication order or hardware qualification implied.

## Rev A design contract

| Item | Requirement |
| --- | --- |
| PCB | Strictly two copper layers (F.Cu and B.Cu); circular outline, smallest practical diameter |
| Sensors | 9 × [LCSC C131196](https://www.lcsc.com/product-detail/C131196.html), previously identified as EVERLIGHT PD70-01C/TR7; confirm manufacturer drawing and exact ordering code before footprint freeze |
| Geometry | Three concentric rings of three photodiodes (3+3+3); no centre photodiode |
| Main MCU | Rear-mounted ESP32-S3 SuperMini; verify actual module variant, pinout, dimensions and antenna keep-out |
| ADC | Nine direct ADC1 inputs: GPIO1, 2, 4, 5, 6, 7, 8, 9, 10 |
| GPIO3 | Unused, including by the optional coprocessor |
| Analogue front end | Passive resistor-based photodiode readout, optional filter capacitor per channel; no external ADC, analogue multiplexer or op-amp in baseline |
| Passives | 0603 or 0805; prefer 0805 if space permits |
| Routing bridges | Only when genuinely necessary: a few 0805 or 1206 zero-ohm resistors; target zero, planning allowance 0–4, justify each |
| Power/programming | SuperMini USB and regulated 3.3 V rail, subject to verified regulator headroom |
| Optional extension | RP2350A SPI coprocessor, strictly nonessential and DNP by default; omit entirely if it compromises baseline simplicity, size, RF or routing |

No four-layer fallback. No extra components merely to populate the board. No mandatory coprocessor, PSRAM, separate USB connector or separate regulator for the base design unless a verified electrical requirement demonstrates otherwise; changes to the agreed baseline require owner review.

## Sensor placement and mechanics

Place the nine sensors on the optical/front face, with the SuperMini and most passive components on the back. Start with inner, middle and outer ring angles of 0/120/240°, 60/180/300° and 0/120/240° respectively. Optimise radii, ring phase and individual component orientation for the smallest practical circular outline, preserving the three distinct radial bands and threefold rotational symmetry of sensor centres. No arbitrary centre sensor or central aperture requirement.

Use actual manufacturer land patterns, solder pads, body and courtyard envelopes, not just detector-body dimensions. Report minimum inter-component clearance, populated module height, USB access, assembly clearance and actual board diameter. Keep the front optical surface clear of obstructing components. Preserve accessible optical mounting or baffle options only if they do not materially enlarge the board.

A shared lens, baffle or other optical field separation may be needed for meaningful spatial discrimination; nine bare coplanar detectors are not inherently nine directional pixels. Optics are not a fabrication prerequisite for the electrical prototype.

## Electrical and pin plan

Tentative channel assignment (angles measured from a documented board reference):

| Channel | Ring | Angle | ESP32-S3 GPIO |
| --- | --- | ---: | ---: |
| D1 | Inner | 0° | 1 |
| D2 | Inner | 120° | 2 |
| D3 | Inner | 240° | 4 |
| D4 | Middle | 60° | 5 |
| D5 | Middle | 180° | 6 |
| D6 | Middle | 300° | 7 |
| D7 | Outer | 0° | 8 |
| D8 | Outer | 120° | 9 |
| D9 | Outer | 240° | 10 |

Document any mapping changes made for routing, while preserving ADC1 and leaving GPIO3 unused. Keep a single authoritative channel map shared by PCB, firmware and calibration.

Candidate passive topology per channel: photodiode cathode to clean 3.3 V, anode to ADC node, load resistor from ADC node to ground, optional capacitor across the resistor. Verify photodiode polarity, allowable bias, ADC attenuation/range and source impedance against actual datasheets. A 22 kΩ resistor is a starting experiment, not a frozen value; evaluate alternative gains (e.g. 4.7 kΩ, 10 kΩ, 47 kΩ) against expected lighting, ADC settling, clipping and noise. Provide nine resistor footprints and nine optional capacitor footprints. Choose initial capacitor population and sample timing from calculated and measured bandwidth/settling. No active amplification is assumed. Ensure ADC input voltages remain within rated limits, including bright illumination and power sequencing.

Use short analogue traces, a sound ground reference and quiet supply routing. Check ground continuity and RF antenna keep-out on both layers, especially with the module mounted behind a copper-bearing sensor PCB. Do not trade analogue integrity or antenna function for a marginal reduction in diameter. Use zero-ohm jumpers only as last-resort insulated crossings; route beneath the body, never beneath exposed jumper pads, and verify solder-mask, assembly and DRC clearances. Document each bridge.

## Optional RP2350A population

ESP32-S3 retains all nine sensor inputs and owns acquisition. Optional RP2350A receives digital data over SPI; use ESP32 as host, RP2350A as peripheral. Select available, verified SuperMini GPIOs without disturbing the ADC pins, USB, boot straps or onboard functions. Optional READY/IRQ and debug UART only if inexpensive in pins and routing.

Evaluate the **complete** RP2350A implementation, including power rails, decoupling, flash, clocks/boot/reset and SWD/programming requirements; do not assume a bare QFN footprint is sufficient. Check supply headroom and DNP isolation/no back-power paths. The baseline must work with the entire coprocessor section absent. If it forces a bigger board, more than a few bridges, additional layers or significant analogue/RF compromises, omit it from Rev A and document a future expansion route. Do not share raw sensor inputs or add multiplexing for it.

## Implementation stages

1. **Component and footprint verification:** acquire manufacturer datasheets and exact module pinout/measurements; verify stock/order codes, polarity, footprints, USB/antenna geometry and assembly constraints.
2. **Electrical freeze:** create editable schematic, verify nine direct passive ADC channels, rail headroom, input range and sampling/settling estimates. Record candidate load/filter values and explicit optional-coprocessor fit decision.
3. **Layout:** compare tightly packed 3+3+3 geometries, select smallest practical circular two-layer layout, route base design first, inspect front/back/3D assembly, count bridges and document trade-offs.
4. **Manufacturing package:** editable KiCad project, clean ERC/DRC (any justified exceptions recorded), Gerbers and drill files, board drawings, BOM with LCSC IDs, pick-and-place data where applicable, assembly notes and front/back renders. Verify exports correspond to the same revision. No orders.
5. **Firmware and evaluator:** reproducible ESP32-S3 build, nine-channel ADC1 scan (continuous/DMA where supported), calibrated and raw readings, timestamped frames, per-channel dark/bright calibration, USB serial streaming, optional Wi-Fi comparison. Provide channel-labelled output and a simple polar visualisation or host test tool. SPI experiments are optional, not a Rev A gate.
6. **Physical qualification:** verify boot/programming, each detector's polarity and independent response, clipping, noise, channel settling/crosstalk, achieved sample rate, Wi-Fi on/off interference, and repeatability under controlled illumination. Record power and thermal observations. Mark unmeasured claims HOLD, not PASS.

## Acceptance and delivery

- [ ] Exactly two copper layers; nine photodiodes in three rings of three; compact circular board.
- [ ] Verified rear-mounted SuperMini, accessible USB and antenna clearance.
- [ ] Nine direct ADC1 channels; GPIO3 untouched; no mux or active analogue front end.
- [ ] 0603/0805 passive footprints, with only justified 0805/1206 zero-ohm bridge exceptions.
- [ ] Baseline independent of any optional RP2350A hardware or firmware.
- [ ] Source-complete, reproducible schematic/layout/manufacturing and firmware deliverables.
- [ ] ERC/DRC and manufacturing/assembly review evidence; physical test results tracked separately.

Suggested source layout: `hardware/rev-a/`, `firmware/`, `tools/`, `docs/`, and versioned manufacturing exports. KiCad and the ESP-IDF framework are proposed implementation choices, not owner-imposed requirements. Keep the project small; no unnecessary abstraction or infrastructure.

**Disposition:** Rev A engineering prototype. Fabrication release and physical acceptance remain HOLD until checked and explicitly approved.
