# Functional blocks

The [reference index](functional-blocks.csv) lists 62 BOM sites by sheet, position and pin assignment. A blank pin list identifies an unused connector. The index omits the reserved J2 signal labels. TF1 is etched copper and requires no assembly placement.

| Sheet | Function | Retained circuit or connector |
| --- | --- | --- |
| 01 | [Overview](ice4pi.kicad_sch) | J2, Pi Zero power |
| 02 | [Mains input and rectifier](line.kicad_sch) | X13, X17, input protection, filter and bridge |
| 03 | [Standby and power button](standby.kicad_sch) | X5 only |
| 04 | [Relay latch](relay.kicad_sch) | Reserved |
| 05 | [Flyback converter](converter.kicad_sch) | IC10, TR1, clamp, rectifiers and filtering |
| 06 | [Converter regulation](feedback.kicad_sch) | Feedback, compensation and protection |
| 07 | [Line and pump sensing](monitors.kicad_sch) | Reserved |
| 08 | [Triac gate supply](gate-supply.kicad_sch) | Reserved |
| 09 | [Pump and heater](triacs.kicad_sch) | X10 only |
| 10 | [Grinder motor](grinder.kicad_sch) | X12 only |
| 11 | [Grinder current amplifier](grinder-sense.kicad_sch) | Reserved |
| 12 | [Brew motor bridge](brew.kicad_sch) | X9 only |
| 13 | [Brew current and lighting control](brew-sense.kicad_sch) | Reserved |
| 14 | [Coffee outlet lighting](lighting.kicad_sch) | X14 only |
| 15 | [Brew position and interlocks](interlocks.kicad_sch) | X4 only |
| 16 | [Ceramic valve](valve.kicad_sch) | X16 only |
| 17 | [Temperature and flow](water.kicad_sch) | X6, X8 |
| 18 | [Tank and tray sensors](levels.kicad_sch) | X11, X21, X22 |
| 19 | [Front panel](display.kicad_sch) | X1 only |
| 20 | [Service and programming](service.kicad_sch) | X2, X15, X19 |
| 21 | [Renesas controller](controller.kicad_sch) | Reserved |

Sheets 03, 04 and 07–21 retain no electrical connections. See [power path and placement issues](circuit.md) before further work.
