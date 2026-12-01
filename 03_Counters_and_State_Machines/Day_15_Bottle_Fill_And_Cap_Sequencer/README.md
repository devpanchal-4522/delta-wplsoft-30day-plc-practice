# Day 15: Bottle Fill & Cap Sequencer

## Problem
Sensor (`X0`) detects a bottle, stops conveyor (`Y0`), opens fill valve (`Y1`) for 3 s, activates capper (`Y2`) for 2 s, then restarts conveyor.

## Solution
Used sequential step flags and timers (`T0 K30` for 3 s fill valve `Y1`, `T1 K20` for 2 s capper `Y2`) to hold conveyor `Y0` off during processing and restart afterward.
