# Day 25: Yield & Defect Percentage Math

## Problem
Given Total Units (`D0`) and Rejects (`D1`), compute `Yield = ((Total - Rejects) * 100) / Total` into register `D2`.

## Solution
Checked `D0 > K0` to prevent divide-by-zero, subtracted `D1` from `D0`, multiplied by `100`, and divided by `D0` into `D2`.
