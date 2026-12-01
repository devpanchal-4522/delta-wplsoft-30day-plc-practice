# Day 22: Analog Level Scaling & High Alarm

## Problem
Scale raw analog input `D100` (0–4000) to 0–100% in `D102` and trigger High Alarm beacon (`Y0`) if level exceeds 85%.

## Solution
Scaled `D100` to `0–100%` in `D102` (`((D100 * 100) / 4000)` using `DMUL`/`DDIV` or `SCL`) and compared `D102 > K85` to drive alarm `Y0`.
