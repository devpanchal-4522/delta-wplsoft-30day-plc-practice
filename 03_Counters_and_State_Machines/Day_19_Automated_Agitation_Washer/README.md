# Day 19: Automated Agitation Washer

## Problem
Fill tank via `Y0` to level `X0`, agitate (alternating `Y1` Fwd / `Y2` Rev every 3 s) for 30 s total, then drain via `Y3` for 10 s.

## Solution
Sequenced tank fill (`Y0` until `X0`), a 30 s total agitation phase alternating `Y1` and `Y2` every 3 s, and a 10 s drain step (`Y3`).
