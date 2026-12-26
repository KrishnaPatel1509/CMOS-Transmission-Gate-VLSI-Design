# CMOS Transmission Gate Based VLSI Design

A CMOS-based implementation of the five-input combinational logic function **Y = (AB + BC + CE)F**, using Boolean optimization and transmission-gate logic.

The project covers logic optimization, gate-level design, transistor-level implementation, stick diagram development, CMOS layout and transient simulation using **Microwind 3.0**.

## Project Overview

The objective is to implement the given Boolean function using a transmission-gate-based CMOS architecture.

Original expression:

\[
Y = (AB + BC + CE)F
\]

Using Boolean factoring:

\[
AB + BC + CE = B(A+C)+CE
\]

Multiplexer representation:

\[
G = B(A+C)+\overline{B}(CE)
\]

\[
Y = G \cdot F
\]

Here, **B** acts as the select signal of the 2:1 multiplexer.

## Design Specifications

| Parameter | Specification |
|---|---|
| Design type | Combinational CMOS logic |
| Logic inputs | A, B, C, E, F |
| Output | Y |
| Design technique | Transmission-gate logic |
| CMOS technology | 0.12 µm |
| Metal layers | 6 |
| Supply voltage | 1.20 V |
| Design software | Microwind 3.0 |

## Design Implementation

1. Boolean optimization
2. Gate-level circuit design
3. Transistor-level CMOS implementation
4. Stick diagram
5. CMOS layout in Microwind
6. Transient simulation

## Simulation Results

| Parameter | Reported result |
|---|---:|
| Average power dissipation | 24.126 µW |
| Typical settled transition delay | 7–15 ps |
| Initial settling delays | 68 ps and 131 ps |
| Supply voltage | 1.20 V |

The report states that the simulated output follows the expected truth table for the applied input combinations. The two larger delay readings are identified as initial settling events.

## Repository Structure

- `assets/` — genuine diagrams and project screenshots
- `design-files/` — original Microwind and design files
- `docs/` — project report and supporting documentation
- `simulation/` — simulation waveforms and result files

## Tools and Technologies

- Microwind 3.0
- CMOS 0.12 µm technology
- PMOS and NMOS transistors
- Transmission-gate logic
- Boolean algebra
- VLSI layout and simulation

## Author

**Krishna B. Patel**  
Electronics and Communication Engineering  
Institute of Technology, Nirma University

**Course:** VLSI Design  
**Guide:** Purvi Patel

---

*Developed as part of the VLSI Design coursework at Nirma University.*
