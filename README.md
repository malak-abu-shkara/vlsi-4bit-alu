# 4-bit ALU Design in 45 nm CMOS (Cadence Virtuoso)

Final project of the *Introduction to VLSI Circuit Design* course at Tel Aviv University (course grade: 88).

A team of four designed the datapath of a 4-bit ALU, from standard-cell schematics down to a verified physical layout, using **Cadence Virtuoso** and the **gsclib045** standard-cell library (45 nm).
The design covers registers, a tree-structured **Sklansky (parallel-prefix) adder**, a subtractor, layout with **DRC and LVS** checks, area estimation, timing analysis at two supply voltages, and a ring-oscillator clock source.

![4-bit Sklansky adder layout](images/sklansky_4bit_adder_layout.png)
*Layout of the 4-bit Sklansky adder (my design), which passes DRC and LVS.*

## My contribution (Malak Abu Shkara)
- **4-bit Sklansky adder**: schematic, symbol and full **layout**, including the **DRC and LVS** checks.
- **Black cell** (prefix cell that combines group propagate and generate signals): schematic, symbol and layout.
- **ALU top level**: schematic and symbol connecting the registers and arithmetic blocks into the full datapath.
- **4-bit adder test bench** (Maestro) used to measure the adder's logic delay.

| 4-bit adder schematic | Black cell layout |
|---|---|
| ![4-bit adder schematic](images/adder_4bit_schematic.png) | ![Black cell layout](images/black_cell_layout.png) |

## What the team designed

| Block | Description | Views |
|---|---|---|
| Registers | 4-bit, 5-bit and 6-bit registers, plus the input C register | Schematic, symbol |
| PG cell | Generates the bit propagate (P) and generate (G) signals | Schematic, symbol, layout |
| Gray cell | Prefix cell that combines group generate signals | Schematic, symbol, layout |
| Black cell | Prefix cell that combines group propagate and generate signals | Schematic, symbol, layout |
| 4-bit adder | Sklansky parallel-prefix adder built from PG, gray and black cells | Schematic, symbol, layout |
| 5-bit subtractor | 5-bit Sklansky adder used as a subtractor | Schematic, symbol |
| ALU | Registers and arithmetic blocks connected into the full datapath | Schematic, symbol |
| Ring oscillator | Five-inverter ring oscillator for clock generation | Schematic |

All blocks were built from gsclib045 standard cells, with the goal of keeping both area and propagation delay low.

## Physical verification
The 4-bit adder layout passes **DRC** with no errors and **LVS** with a full match between the layout and the schematic.

| DRC | LVS |
|---|---|
| ![DRC result](images/drc_4bit_adder.png) | ![LVS result](images/lvs_4bit_adder.png) |

## Area
The layout of the 4-bit Sklansky adder occupies **75.93 µm²** (10.725 µm × 7.08 µm).
The area estimate for the full ALU was about 289.9 µm², against a permitted maximum of 434.8 µm² (150%), so the adder layout fits well within the area budget.

## Timing
The minimum clock period was found from the critical path between two registers:

T<sub>CLK,min</sub> = t<sub>cq</sub> + t<sub>logic</sub> + t<sub>setup</sub>

Each delay was measured with a dedicated test bench. The logic delay is the larger of the low-to-high and high-to-low delays of the adder and the subtractor, and the setup time was found by sweeping the data-to-clock offset.

| V<sub>DD</sub> | t<sub>logic</sub> | t<sub>cq</sub> | t<sub>setup</sub> | T<sub>CLK,min</sub> | f<sub>max</sub> |
|---|---|---|---|---|---|
| 1.2 V | 4.092 ns | 4.07 ns | 0.105 ns | 8.267 ns | ≈ 121 MHz |
| 0.9 V | 9.955 ns | 9.864 ns | 0.09 ns | 19.909 ns | ≈ 50 MHz |

Lowering the supply from 1.2 V to 0.9 V more than doubles every delay, which shows the speed-power trade-off of voltage scaling.

## Functional simulation
The full ALU was simulated with a Maestro test bench, and the output matches the expected result for every input combination tested.

| ALU schematic | ALU simulation |
|---|---|
| ![ALU schematic](images/alu_schematic.png) | ![ALU simulation](images/alu_simulation.png) |

## Ring oscillator (clock generation)
- A five-stage ring oscillator built from minimum-size inverters (INVX1) oscillates at about **2.5 MHz**.
- With a **100 fF** load the frequency drops to about **1.58 MHz**, while the output still swings rail to rail (1.2 V).
- Resizing the output stages to a tapered chain (INVX1, INVX1, INVX2, INVX4, INVX8) restores the frequency to about **2.50 MHz** with the load connected.

## Repository structure
```
docs/     Full project report (PDF)
images/   Schematics, layouts, DRC/LVS results and simulation waveforms
```
The Cadence Virtuoso library itself is not included; the schematics, layouts and results are shown as images and in the report.

## Team
Malak Abu Shkara, Maisam Atamleh, Aysha Rashid and Leen Bader, Tel Aviv University.

**Tools:** Cadence Virtuoso (schematic, layout, Maestro), Cadence PVS (DRC, LVS), gsclib045 standard-cell library (45 nm)
