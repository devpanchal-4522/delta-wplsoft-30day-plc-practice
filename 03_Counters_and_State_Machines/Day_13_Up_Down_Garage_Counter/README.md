# Day 13: Up/Down Garage Counter

## Problem
Entry sensor (`X0`) increments vehicle count, exit sensor (`X1`) decrements count, and reaching 50 vehicles lights "LOT FULL" (`Y0`).

## Solution
Used rising edges (`LDP X0` and `LDP X1`) to `INC` and `DEC` register `D0` (clamped above `K0`), and compared `D0 >= K50` to energize `Y0`.
