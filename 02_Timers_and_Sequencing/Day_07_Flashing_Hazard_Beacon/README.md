# Day 07: Flashing Hazard Beacon

## Problem
When fault sensor (`X0`) activates, oscillate warning strobe (`Y0`) at 1 Hz (0.5 s ON, 0.5 s OFF) continuously until acknowledged.

## Solution
Gated a 1 Hz clock / self-resetting 0.5 s timer oscillation (`M1013` or timer pair) with fault input `X0` to flash strobe `Y0`.
