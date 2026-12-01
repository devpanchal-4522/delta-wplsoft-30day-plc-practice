# Day 30: Dual-Silo Batch Mixing Automation

## Problem
Dispense Silo A (`Y0`) & B (`Y1`) to weight target, run mixer (`Y2`) for 20 s, verify temperature via `D0`, and open discharge (`Y3`).

## Solution
Combined `MC`/`MCR` zone control with sequential batch steps: dose Silo A (`Y0`) and Silo B (`Y1`) to target, run mixer `Y2` for 20 s (`T0 K200`), verify `D0`, and open discharge `Y3`.
