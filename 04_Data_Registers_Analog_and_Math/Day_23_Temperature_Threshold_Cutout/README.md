# Day 23: Temperature Threshold Cutout

## Problem
Monitor RTD register `D110`; turn cooling fan (`Y0`) ON above 60°C and trip E-Stop lockout + pilot lamp (`Y1`) above 90°C.

## Solution
Used inline comparisons on `D110` to energize cooling fan `Y0` above `K60` and trigger E-stop lockout plus warning lamp `Y1` above `K90`.
