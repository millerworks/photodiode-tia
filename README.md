# Photodiode Transimpedance Amplifier

A single-supply transimpedance amplifier (TIA) that converts the photocurrent of a BPW34 silicon photodiode into a ground-referenced voltage, readable by any ADC or microcontroller input.
To simplify, it's a circuit with a photodiode and a section that amplifies the photodiode current output up to a usable voltage.

The design is an adaptation of Texas Instruments' reference circuit ([sboa220b](https://www.ti.com/lit/an/sboa220b/sboa220b.pdf)), re-derived for a 3.3 V rail instead of 5 V. 
Rf and the Vref divider component values were modified, and the feedback capacitor's value was selected by considering the amplifier's gain-bandwidth product.

| Parameter | Value |
|---|---|
| Supply | 3.3 V single rail |
| Transimpedance gain | 1 MΩ (1 µA photocurrent = 1 V output) |
| Voltage output in the dark | ≈ 0.10 V |
| Bandwidth (−3 dB) | ≈ 23 kHz |
| Amplifier | TI OPA323 (SC-70-5) |

## How it was designed

The process is documented in [docs/design-review-report.md](docs/design-review-report.md), including a revision history and a bench validation plan with results to be filled after bring-up.

## Repository layout

```
/        README
/docs    design review report
/media   exported simulation plots, board screenshots
/ltspice simulations, schematics and run files
/bom     bill of materials (orderable part numbers)
/kicad   kicad files for schematics and routing, gerbers and drill files
```

## How to build it

Send `/kicad/gerbers` zipped to any prototype fab, order the parts in `/bom`, and follow the validation plan in the design review report. Supply it with a 3.3V voltage source, current-limited for testing.

## Status

V3 boards ordered, assembly pending, bench results to come
