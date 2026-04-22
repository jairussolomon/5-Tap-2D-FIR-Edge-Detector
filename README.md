# 5-Tap 2D FIR Digital Differentiator for Image Edge Detection

This project implements a 5-tap 2D FIR digital differentiator for image edge detection using a separable architecture. The design is described in Verilog and evaluated using both pipelined and non-pipelined RTL implementations.

---

## Overview

The filter acts as a digital differentiator (high-pass filter) to highlight rapid changes in pixel intensity, which correspond to edges in an image.

A separable approach is used:
- 1D FIR filter along rows → horizontal gradient (Gx)
- 1D FIR filter along columns → vertical gradient (Gy)

Edge magnitude is computed as:

|G(i,j)| = |Gx(i,j)| + |Gy(i,j)|

---

## Filter Design

- Type: 5-tap FIR differentiator  
- Coefficients:
h = (1/8)[-1, -2, 0, 2, 1]


### Key Properties
- Odd symmetry → enables differentiation  
- Zero DC gain → removes constant regions  
- Emphasizes high-frequency components (edges)

---

## Architecture

- Separable 2D FIR implementation  
- Parallel computation of Gx and Gy  
- Efficient hardware realization using adders, multipliers, and delay elements  

---

## RTL Implementations

### Pipelined Design
- Registers inserted between stages  
- Higher throughput (1 output per cycle)  
- Improved timing performance  

### Non-Pipelined Design
- Fully combinational datapath  
- Lower area and power  
- Lower throughput  

---

## Results (ASIC - Cadence Genus, 180nm)

| Metric | Pipelined | Non-Pipelined |
|-------|----------|---------------|
| Area | ~13,601 µm² | ~6,243 µm² |
| Power | ~1.297 mW | ~0.607 mW |
| Delay | ~4.48 ns | ~4.67 ns |

### Observations
- Pipelined design is ~4% faster  
- ~2× increase in area and power  
- Both designs meet timing constraints  

---

## FPGA Implementation

- Tool: Xilinx Vivado  
- Device: Kintex-7  
- Successful synthesis and routing  

---

## Tools Used

- Verilog HDL  
- Cadence Genus (ASIC synthesis)  
- Cadence Joules (power analysis)  
- Xilinx Vivado (FPGA implementation)  

---

## Authors
Jairus Solomon  
