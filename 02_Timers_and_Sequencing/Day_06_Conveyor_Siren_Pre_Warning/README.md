# Day 06: Conveyor Siren Pre-Warning

## Problem
Start PB sounds an alarm horn (`Y0`) for 5 seconds (`T0 K50`), then silences the horn and starts main conveyor (`Y1`).

## Solution
Latched run flag `M0` to start timer `T0 K50`, keeping horn `Y0` ON while `T0` is timing (`ANI T0`) and starting conveyor `Y1` once `T0` finishes.
