# Day 12: High-Speed Reject Sorter

## Problem
Optical sensor (`X0`) counts bad units; on every 5th reject, fire pneumatic ram (`Y0`) for 1.5 s and auto-reset the counter.

## Solution
Counted 5 rejects in `C0 K5`, energized ram `Y0` and 1.5 s timer `T0 K15` when `C0` completes, and used `T0` completion to reset `C0`.
