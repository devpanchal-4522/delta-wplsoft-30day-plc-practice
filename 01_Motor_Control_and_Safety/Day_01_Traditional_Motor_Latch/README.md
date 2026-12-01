# Day 01: Traditional Motor Latch (DOL)

## Problem
Start PB (`X0`) latches Motor (`Y0`); Stop NC PB (`X1`) unlatches it using a standard parallel branch seal-in without `SET`/`RST`.

## Solution
Wired a parallel holding contact `Y0` across `X0`, placed in series with NC stop contact `X1` driving motor output `Y0` (`LD X0`, `OR Y0`, `ANI X1`, `OUT Y0`).
