# Photodiode Transimpedance Amplifier — Design Review Report

## 1. Overview & Requirements

The goal was to adapt and build the photodiode amplifier circuit supplied by Texas Instruments on their website: 
https://www.ti.com/lit/an/sboa220b/sboa220b.pdf
The 5V supply is replaced by the standard 3V3 analog rail for a lower power circuit. The photodiode and operational amplifier are kept.

A single-supply transimpedance amplifier (TIA) that converts the photocurrent of a BPW34 silicon photodiode into a ground-referenced voltage.
The output is readable by any ADC or microcontroller input. 
The design flow was as follows: specifications -> hand analysis -> SPICE verification -> PCB layout -> fabrication

| Parameter | Value |
|---|---|
| Supply | 3.3 V single rail |
| Transimpedance gain (Rf) | 1 MΩ |
| Reference voltage (Vref) | ≈ 0.10 V |
| Bandwidth (−3 dB) | ≈ 23 kHz |
| Output range | 0.10 V (dark) → 3.3 V (saturated) |
| Photocurrent range | 0 → ≈ 3.2 µA (saturated) |

## 2. Circuit Design & Analysis

Topology: The photodiode with its cathode to (IN−) and anode to ground. The op amp holds the cathode at Vref, so the diode is reverse-biased by only ≈ 0.1 V (virtual-ground photovoltaic mode). The transfer function is:

**Vout = Vref + I_ph · Rf**

so the output sits at Vref in darkness and rises linearly with photocurrent: 1 µA of photocurrent produces 1 V of additional output.

### 2.1 Choice of Vref

Vref can't be at 0 to avoid issues with the output floor, since a single-supply output cannot reach 0 V, so Vref ≈ 0.10 V was picked. So the divider value were set at (R2 = 240 Ω, R3 = 7.5 kΩ from 3.3 V) to get Vref = 3.3 × 240 / (240 + 7500) = **0.102 V**
The divider output is decoupled by C2 = 1 µF, which filters supply noise from Vref and keeps the non-inverting input at a low AC impedance.

### 2.2 Feedback network

First we need to adapt the gain resistor:
Rf = (Vmax - Vdark) / Imax = (3.3 - 0.1) / 3.2u = **1 MΩ**

Then the feedback capacitor to meet the operational amplifier's gain-bandwith product, which is 20MHz:
Cf_min = √(Ct / (2π · GBW · Rf)) ≈ √(77 pF / (2π · 20 MHz · 1 MΩ)) ≈ **0.8 pF**
The chosen capacitor will be an order of magnitude above that with a standard value, so **Cf = 6.8 pF**

So our bandwidth will be: 
f−3dB ≈ 1 / (2π · Rf · Cf) = 1 / (2π · 1 MΩ · 6.8 pF) ≈ **23 kHz**.

## 3. Simulation Campaign (LTspice)

All simulations were run with the OPAx323 vendor model.

| Test | Purpose | Result |
|---|---|---|
| DC operating point | Validate Vref and Vdark | Vout ≈ 0.10 V in darkness, as planned |
| Transient step response, Cf = 6.8 pF | Check for ringing and overshoot | No ringing or overshoot |
| Cf sweep: 3.3 / 6.8 / 10 / 22 pF | Map the gain-bandwidth trade | −3 dB at 48 / **23** / 16 / 7 kHz; stable in every case |
| Summing-node parasitic sweep | Sensitivity to layout-induced capacitance | No overshoot across the realistic layout range |

![AC behavior](../media/sim_AC_response.png)
![DC behavior](../media/sim_DC_response.png)
![Step response, Cf = 6.8 pF](../media/sim_transient.png)
![Cf sweep](../media/sim_Cf_sweep.png)

AC and DC simulation were also done for the initial circuit with a 5V supply.
The simulation files are in `/ltspice`.

## 4. PCB Design

The plan is a two-layer board, with signals and components on top and a ground pour on both layers. Components are grouped to lower trace length, especially around the summing node at the inverting input. The photodiode is placed within a few mm of IN− and Rf + Cf straddle the op amp pins for a short feedback loop.

![PCB top](../media/PCB_top_post_routing.png)

## 5. Revision History

| Version | Change |
|---|---|
| V1 | Initial attempt at LTspice with a faulty circuit |
| V2 | OPA323 set up with SOT-23-5 footprint, which doesn't exist for the given component as seen here : https://www.ti.com/ods/sysadd/oa/symlink/opa323_oa.pdf |
| V3 | U1 footprint swapped to the correct **SC-70-5 (SOT-353)** footprint, causing routing modifications and gerber to be re-plotted |

**Lesson.** *Verify part numbers and packages against the manufacturer's packaging documentation while assigning footprints before layout begins*

## 6. Manufacturing Deliverables

Gerber set (V3): F_Cu, B_Cu, F_Mask, B_Mask, F/B_Silkscreen, Edge_Cuts, drill file (.drl). Fabrication: 2-layer, 1.6 mm, 5 boards.

BOM (full CSV in `/bom`):

| Ref | Part | Value / function | Package | Qty ordered |
|---|---|---|---|---|
| U1 | OPA323IDCKR (TI) | op amp | SC-70-5 | 5 |
| Rf | RC0805FR-071ML (Yageo) | 1 MΩ ±1 % | 0805 | 10 |
| Cf | CC0805CRNPO9BN6R8 (Yageo) | 6.8 pF C0G ±0.1 pF | 0805 | 10 |
| R2 | RC0805FR-07240RL (Yageo) | 240 Ω ±1 % | 0805 | 10 |
| R3 | RC0805FR-077K5L (Yageo) | 7.5 kΩ ±1 % | 0805 | 10 |
| C2 | C0805C105K3RACTU (Kemet) | 1 µF X7R 25 V | 0805 | 10 |
| — | CL21B104KBCNNNC (Samsung) | 100 nF X7R 50 V, U1 decoupling | 0805 | 10 |
| D1 | BPW34 | photodiode | THT 2-pin | 5 |
| J1, J2 | M20-9990246 (Harwin) | 2-pos 2.54 mm header | THT | 10 |
| Cf spares | 3.0 / 10 / 22 pF, C0G | bench bandwidth experiments | 0805 | 5 / 5 / 10 |

## 7. Validation Plan and finalized PCB

![PCB after soldering](../media/pcb.png)

Bench setup: PSU at 3.3 V with current limit ≈ 20–30 mA, DMM on VOUT, flashlight for stimulus.

1. [ ] Continuity: GND / 3V3 rails correct, **no 3V3–GND short** before power-up
2. [ ] Power on; verify PSU not in current limit (a short announces itself safely)
3. [ ] Measure Vref at the + input: expect **≈ 0.10 V**
4. [ ] Measure VOUT in darkness: expect **≈ 0.10 V**
5. [ ] Flashlight test: VOUT rises with illumination, tracking distance
6. [ ] Cf swap experiments (3 / 10 / 22 pF): measure bandwidth against the simulated 48 / 23 / 16 / 7 kHz

### Results

| Test | Expected | Measured | Pass/Fail |
|---|---|---|---|
| Vref | ≈ 0.10 V | — | — |
| Dark VOUT | ≈ 0.10 V | — | — |
| Flashlight response | rising with light | — | — |
| Bandwidth (Cf = 6.8 pF) | ≈ 23 kHz | — | — |

*(To be updated.)*
