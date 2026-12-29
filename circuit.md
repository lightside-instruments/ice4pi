# Raspberry Pi Zero supply — version 0.2

Open [the overview](ice4pi.kicad_sch) in KiCad 9. The 21 sheets keep their original names and page numbers. The active circuit occupies sheets 01, 02, 05 and 06.

**For skilled technicians only. Do not fabricate or energize this draft.** The Pi shares mains-referenced GND with the rectifier. Keep the machine unplugged. Leave USB and external test equipment disconnected. PE is separate from GND.

## Power path

1. [Mains input and rectifier](line.kicad_sch) uses X13.1 for N and X13.2 for L. X13.3 and X13.4, formerly the heater connections, are open. X17 connects PE to C9 and C10. Verify the connector orientation on HW07.
2. Line feeds TF1 directly. The standby supply, power button logic and K1 latch are absent. R60 stays across the input. TF1 is a front copper net tie between L and FUSED_L. The narrow section between the 1.4 mm lands measures 15 × 0.6 mm in the Gerber output, following the nominal geometry on page 3 of the CH05 reference. A keepout protects the neck from tracks, vias, pads and pours on all four layers. Copper thickness, fault current and thermal conditions affect clearing behaviour. TF1 has no verified interrupt rating.
3. L1 and D6 feed the DC bus through R130 and D19. C5 filters the bus. The [flyback converter](converter.kicad_sch) retains IC10, TR1, the clamp and both output rectifiers.
4. D5 supplies 5V to J2 pins 2 and 4. Pins 6, 9, 14, 20, 25, 30, 34 and 39 share GND. D8 supplies 12V to the [regulation circuit](feedback.kicad_sch), including Q5 and the D9 protection path. No machine loads are attached.

The design calls for continuous operation whenever mains is present. J2 retains the existing GPIO labels for future sheets. The other appliance connectors have no assigned circuits. See [functional blocks](functional-blocks.md) for the sheet index.

## Capacity and protection

[Raspberry Pi recommends](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#typical-power-requirements) 1.2 A supply capacity for Zero and Zero W, and 2 A for Zero 2 W. These are supply targets. The [CH05 reference](https://de.scribd.com/document/875482810/Schaltungsunterlagen-EQ6-Serie-CH05) identifies TR1 as 7796000553 B but does not establish the available 5 V current.

The transformer winding assignments, D5 rating and values of C55, C56 and C58 remain unverified. The 12 V output has lost its machine loads. Regulation under that load change, startup, continuous thermal limits, input protection and isolation of accessible surfaces require review. The schematic alone cannot establish adequate Pi power.

## Layout status

The 186 × 60 mm board retains the connector positions, Pi outline, J2, four Pi mounting holes, logo and two heatsink anchor holes. HS1 is a board-only mechanical footprint. The front silkscreen shows `coffeemachine4pi-0.2` above the 48 mm Lightside Instruments logo from gpib4pi.

C3, C13, C24 and TR1 sit to the right of the Pi Zero outline. The [placement changes](placement-changes.csv) compare footprint origins in millimetres before placement review and after routing. J2, the appliance connectors and mounting holes stayed fixed. C10 and D19 rotated 180°. The logo shifted to clear D22 and L1.

The four-layer layout uses the outer layers for mains and power conversion, a local GND plane on In1.Cu and CTL and 5V traces on In2.Cu. KiCad 9.0.2 reports zero unconnected items and zero schematic mismatches.

### Footprint changes in 0.2

The 0603 resistors and capacitors, the three 15 mm pitch film capacitors and D6 use the standard KiCad libraries. C9 moved 0.15 mm left for board-edge clearance and R68 moved 0.20 mm right for courtyard clearance. C9, C10, C20 and D6 now use pin 1 as the footprint origin. Their assembly coordinates in `jlcpcb/cpl.csv` remain body centres.

The GBU footprint keeps the 5.08 mm pitch and changes the D6 drills from 1.2 to 1.6 mm and pads from 2.25 to 3.2 mm. The pad gaps shrink from 2.83 to 1.88 mm. The film capacitor drills increase from 1.0 to 1.2 mm. Verify lead fit, body dimensions and safety ratings against the selected parts.

Identical edge contacts share footprints. X2 and X19 use the same pattern, as do X4/X8/X22, X11/X16 and X14/X21. The key slots remain on the board outline.

### Mains spacing review

The [custom rules](ice4pi.kicad_dru) and [net classes](ice4pi.kicad_pro) apply the following provisional design targets. These distances do not establish a rated insulation barrier. The 5V rail, GPIO, USB and Pi mounting hardware must be treated as mains referenced.

| Class | Clearance | Creepage | Copper to board edge |
| --- | ---: | ---: | ---: |
| Line including bridge input and inrush circuit | 3 mm | 3 mm | 2 mm |
| Rectified bus, drain, clamp and bias | 3 mm | 3 mm | 2 mm |
| Protective earth | 6 mm | 6 mm | 2 mm |

**Design review only. Do not fabricate or energize version 0.2.** KiCad reports 23 clearance and 12 creepage violations. The edge and PE checks pass. No exceptions have been applied.

Ten pad gaps below 3 mm each trigger both checks. The remaining 13 clearance and two creepage findings involve tracks and a via near R103, R104, C60 and the overvoltage circuit. The smallest trace-to-pad gap is 2.1625 mm between HV and R104 pad 1. The HV via at (136.4, 78) is 2.1795 mm from the OV trace. The release includes the individual findings in `drc.log`. The 28 ERC warnings concern reserved global labels on J2.

| Footprints | Affected pads | Minimum gap |
| --- | --- | ---: |
| C60, D19, D20, R103, R104 | 1–2 | 1.80 mm |
| IC10 | 5–7 | 2.36 mm |
| C5 | 1–2 | 2.60 mm |
| D6 | 1–2, 2–3, 3–4 | 1.88 mm |

Review package dimensions, working and transient voltages, PCB material, moisture exposure, solid insulation between layers and enclosure accessibility before selecting final spacing. Assess the complete appliance against the applicable editions of [IEC 60335-1](https://webstore.iec.ch/en/publication/61880) and [IEC 60335-2-15](https://webstore.iec.ch/en/publication/70372). Physical fit, protective devices and fault behaviour remain unverified.

The [X13 model](ice4pi.3dshapes/README.md) remains provisional. Its eight tails differ from the four estimated holes. The [BOM](bom.csv) lists all 62 sites. The [JLCPCB BOM](jlcpcb/bom.csv) and [placement file](jlcpcb/cpl.csv) cover all 46 fitted positions per board. The 16 edge contacts are PCB copper. The 29 December 2026 JLCPCB quote covers 36 positions. L1 was out of stock and nine positions were left unmatched. The JLCPCB CPL uses 0° for J2 to align the supplier model with the header holes. KiCad uses 90°. These files are for review only.
