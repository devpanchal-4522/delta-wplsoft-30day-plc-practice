# Day 28: BCD Security Code Interlock

## Problem
Read 8-bit inputs (`X0`–`X7`) from thumbwheel switches; if the entered value matches passkey `K1234`, energize gate lock (`Y0`).

## Solution
Converted the thumbwheel input group into a data register via `BIN` and compared it against `K1234` (`LD=`) to energize gate lock `Y0`.
