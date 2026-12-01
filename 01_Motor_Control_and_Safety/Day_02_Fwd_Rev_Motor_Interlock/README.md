# Day 02: Fwd/Rev Motor Interlock

## Problem
Forward (`X0` → `Y0`) and Reverse (`X2` → `Y1`) must not energize simultaneously, controlled by a shared master Stop (`X1`).

## Solution
Used `SET`/`RST` coils with mutual NC interlocks (`LDI Y1` on Forward, `LDI Y0` on Reverse) and `X1` resetting both `Y0` and `Y1`.
