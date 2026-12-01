# Day 08: Off-Delay Ventilation Fan

## Problem
Turning OFF industrial oven (`X0`) keeps exhaust cooling fan (`Y0`) running for an extra 15 seconds before shutdown.

## Solution
Used falling-edge detection (`LDF X0`) to start off-delay timer `T0 K150` (15 s) and kept fan `Y0` ON whenever `X0` is ON or `T0` is still timing.
