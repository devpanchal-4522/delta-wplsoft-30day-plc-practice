# Day 11: Parts Batch Counter

## Problem
Proximity switch (`X0`) counts parts into `C0`; at 20 parts, feed conveyor (`Y0`) stops and "Batch Complete" lamp (`Y1`) turns ON.

## Solution
Counted pulses from `X0` into `C0 K20`, keeping conveyor `Y0` ON via `ANI C0` until 20 is reached and turning ON `Y1` via `LD C0` until reset (`X1`).
