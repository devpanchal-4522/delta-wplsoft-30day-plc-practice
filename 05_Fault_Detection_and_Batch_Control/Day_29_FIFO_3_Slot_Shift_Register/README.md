# Day 29: FIFO 3-Slot Part Shift Register

## Problem
Track part status across 3 conveyor zones, shifting status bits sequentially on each index pulse from photo-eye (`X0`).

## Solution
Triggered `SFTL` on each rising edge of `X0` (`LDP X0`) to shift part status bits sequentially across the 3 conveyor buffer zones.
