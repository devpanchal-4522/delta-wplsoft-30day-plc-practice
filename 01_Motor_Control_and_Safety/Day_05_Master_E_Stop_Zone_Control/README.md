# Day 05: Master E-Stop Zone Control

## Problem
Three independent station outputs (`Y0`–`Y2`) operate normally, while a master E-stop (`X0`) instantly cuts power to the entire zone.

## Solution
Placed all three station control rungs inside a `MC N0` and `MCR N0` master control block gated by healthy E-stop input `X0`.
