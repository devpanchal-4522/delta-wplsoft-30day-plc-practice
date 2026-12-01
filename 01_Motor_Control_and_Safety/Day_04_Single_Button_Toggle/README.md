# Day 04: Single-Button Toggle (Flip-Flop)

## Problem
A single momentary push button (`X0`) toggles work lamp (`Y0`) ON on the first press and OFF on the next press.

## Solution
Solved with **2 methods**:
1. **Pulse + ALT:** Detected rising edge of `X0` (`PLS M0`) and toggled `Y0` with `ALT Y0`.
2. **Discrete XOR Flip-Flop:** Used `PLS M0` with cross-coupled NO/NC contacts of `M0` and `Y0` to alternate `Y0` state cleanly.
