# High Step-Up DC-DC Converter (5 V to 50 V)

A multi-stage (extended) boost converter that steps 5 V up to 50 V, a gain of 10. Designed and simulated in LTspice and OrCAD/PSpice, with GaN switches, a gate driver and RC snubbers. The design reached 85% simulated efficiency.

Technion PEARL project (Project A), Jan to Jun 2024, with SolarEdge engineers as mentors. Two-person team: me and my teammate Salah.
The project ended with the OrCAD schematic, BOM and PCB footprints. No board was built.

![OrCAD schematic](images/orcad-schematic.png)

## My role

- Did the steady-state (CCM) analysis and sized the inductors for each stage.
- Built the LTspice models and ran the simulations.
- Found and fixed the problems in simulation: output overshoot, voltage spikes on the diodes and switch, and an output voltage that missed 50 V.
- Moved the design to GaN switches and added the gate driver and snubbers.
- Shared component selection, the OrCAD schematic, the BOM and the footprints with Salah.

## Specification

| Parameter | Value |
|---|---|
| Input / output | 5 V / 50 V (gain of 10) |
| Switches | GaN transistors (GS61008P) |
| Efficiency target | 85% |
| Board size limit | 4.0 x 4.0 in |

## How the converter works

A basic boost converter with three extra stages. Each stage adds an inductor, a diode and two capacitors. In CCM the gain is

    Vout / Vin = (1 + n·D) / (1 - D),   n = 3 extra stages

For a gain of 10 this gives D = 9/13 in the ideal case.

![First LTspice circuit](images/ltspice-first-circuit.png)

## Design steps

1. **CCM check.** Simulated each inductor current and confirmed it stays positive, so the CCM equations hold.
2. **Inductor sizing.** Chose a ripple current per stage (0.15 A, 1 A, 1.4 A, 0.45 A) and calculated L from it: 150 µH for the first stage and 50 µH for the others.
3. **Component choice by rating.** X5R/X7R ceramic capacitors for low ESR, MBR10100 Schottky diodes for fast switching and low forward drop, GaN transistors for low on-resistance and fast edges.

![Inductor current in CCM](images/inductor-current-ccm.png)

## Debugging in simulation

| Problem | What I saw | Fix |
|---|---|---|
| Overshoot | About 10 V overshoot on the output at start-up | Retuned converter parameters and simulated again |
| Spikes | Fast voltage and current spikes on the diodes and switch, a risk for capacitor and component stress | RC snubber across each diode and the switch |
| Wrong output level | Output did not settle at 50 V | Rechecked the duty-cycle calculation and the L/C values, moved D to 0.9 |
| Switching losses | Silicon MOSFET too slow and lossy | Changed to GaN switches with a gate driver |

Before (first circuit) and after (final circuit):

| Before: overshoot | After: settles at 50 V |
|---|---|
| ![Before](images/output-overshoot-before.png) | ![After](images/output-50v-after.png) |

Diode current after adding the snubber:

![Diode current after snubber](images/diode-current-after-snubber.png)

## Bill of materials (main parts)

| Part | Reference | Qty |
|---|---|---|
| GS61008P GaN transistor | Q1, Q2, Q3 | 3 |
| MBR10100 Schottky diode | D1 to D4 | 4 |
| SRR4028-151Y inductor (150 µH) | L1 | 1 |
| SRR1205-500YL inductor (50 µH) | L2 to L4 | 3 |
| Ceramic capacitors (X5R/X7R) | C1 to C12 | 12 |

The OrCAD schematic (.DSN) and the full BOM with footprints are in [`design-files/`](design-files/).

## What I learned

- Simulation finds most problems early: overshoot, spikes and stress show up before any hardware exists.
- Component choice is a trade-off between ripple, size, cost and losses, and each choice has to be checked back in simulation.
- A snubber and a proper gate driver matter as much as the main topology.

## Tools

LTspice, OrCAD Capture, PSpice.
