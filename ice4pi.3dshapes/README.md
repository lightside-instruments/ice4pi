# Simplified board 3D models

The 62 BOM entries include 46 fitted parts with STEP models and 16 edge contact patterns formed on the PCB. HS1 retains the two mounting holes only. Set `KICAD9_3DMODEL_DIR` to the local `kicad-packages3D` directory. Project models use `${KIPRJMOD}/ice4pi.3dshapes`.

## Local mechanical models

These three STEP files were drawn for this project. All 15 model leads were checked against the drill centres and nominal diameters in the exported assembly. Confirm tolerances, orientation, electrical pin assignments and enclosure clearance against physical parts.

| Site | STEP file | Dimensional basis |
| --- | --- | --- |
| IC10 | [TOP256YN](TOP256YN_Y07C.step) | [Power Integrations Y07C drawing, p. 43](https://www.power.com/sites/default/files/documents/topswitch-hx_family_datasheet.pdf#page=43). Six staggered leads with position 6 omitted. Nominal tab and body dimensions, simplified bends and an assumed mounting height of 21.35 mm above the PCB. |
| L1 | [RN214-2.5-02-3M3](RN214_2p5_02_3M3.step) | [Schaffner RN series, p. 8](https://static6.arrow.com/aropdfconversion/1830fec88b54791346acf4005c6cb20322ac240d/rnseries.pdf#page=8). The housing measures 23 × 15.5 × 25 mm. Four 0.8 mm leads use a 10 × 12.5 mm pattern. Feet and corner radii are estimates. [TE Connectivity 816555-SF](https://www.te.com/en/product-816555-SF.html) lists the supplier CAD files. |
| TR1 | [7796000553 B](TR1_7796000553B_provisional.step) | Provisional model based on the board photograph and existing footprint. The 20 × 16 mm body, 19 mm height, winding shape and 0.7 mm square leads are estimated. The 3 + 2 lead arrangement has 5 mm pitch and 10 mm between rows. No supplier drawing was found. |

R130 uses a 9 mm varistor body to represent the NTC. D6 includes untrimmed leads. Other standard KiCad package heights are estimates until measured.

## X13 · Lumberg 3642 04

[Manufacturer STEP model](https://downloads.lumberg.com/3dmodelle/lumberg_3642_04.stp.gz) from [Lumberg](https://www.lumberg.com/en/products/product/3642), decompressed without geometric changes.

The housing is a visual candidate. Its mating face sits at X = 227 mm.
The current four-hole HW07 estimate does not fit the eight solder tails.
The exported STEP model gives these tail centres in KiCad board coordinates.

| Contact row | Y (mm) | X (mm) |
| --- | ---: | --- |
| 1 | 62.9 | 214.5, 209.5 |
| 2 | 57.9 | 217, 212 |
| 3 | 52.9 | 214.5, 209.5 |
| 4 | 47.9 | 217, 212 |

Verify keying, pin order and board setback against the original assembly before adopting the [drill pattern on page 2](https://downloads.lumberg.com/datenblaetter/en/3642.pdf#page=2).

## X17 · bare protective earth tab

The project STEP model approximates a single stamped metal part using
[Vogt 3867AC dimensions, catalogue p. 2.103](https://www.vogt.ch/assets/files/Vogt_Hauptkatalog_2011.pdf#page=151).
The 6.3 × 0.8 mm blade and two 5 mm pitch feet are provisional. Overall
length is 24.1 mm. The detent location, chamfers and foot profiles are
estimates. The catalogue specifies 1.5 mm holes. The PCB retains the
1.8 mm estimate. Confirm hardware, mating fit and earth bonding separately.
