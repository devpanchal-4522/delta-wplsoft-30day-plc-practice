# Day 27: Motor Start Pulse Auto-Lubrication

## Problem
Detect rising edges of motor start (`PLS X0`); every 50 motor starts triggers automated lube pump (`Y0`) for 10 seconds.

## Solution
Counted rising edges of `X0` (`PLS M0`) in `C0 K50`, energized lube pump `Y0` for 10 s (`T0 K100`) upon reaching 50 starts, and reset `C0`.
