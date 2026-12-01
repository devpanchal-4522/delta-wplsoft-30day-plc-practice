# Day 03: Dual-Hand Safety Press

## Problem
Hydraulic Press (`Y0`) operates only if PB 1 (`X0`) and PB 2 (`X1`) are pressed within 500 ms of each other.

## Solution
Started a 500 ms timer (`T0 K5` on a 100 ms base) on the first press and allowed `Y0` only when both `X0` and `X1` are active before `T0` times out.
