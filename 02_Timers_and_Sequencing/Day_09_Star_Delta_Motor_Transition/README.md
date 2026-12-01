# Day 09: Star-Delta Motor Transition

## Problem
Start PB energizes Main (`Y0`) and Star (`Y1`); after 6 s, Star disconnects and Delta (`Y2`) connects after a 50 ms dead-time pause.

## Solution
Used 6 s timer `T0 K60` to drop Star (`Y1`), triggered a 50 ms pause timer `T1`, and engaged Delta (`Y2`) with mutual NC interlocks between `Y1` and `Y2`.
