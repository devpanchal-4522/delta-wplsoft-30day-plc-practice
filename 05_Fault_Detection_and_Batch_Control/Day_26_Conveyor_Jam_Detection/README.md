# Day 26: Conveyor Jam Detection

## Problem
If photocell (`X0`) stays continuously blocked for > 3 s while motor (`Y0`) is ON, stop the line and sound Jam Siren (`Y1`).

## Solution
Started timer `T0 K30` (3 s) whenever both `Y0` and `X0` are ON; if `T0` completes, latched jam alarm `Y1` and dropped conveyor motor `Y0`.
