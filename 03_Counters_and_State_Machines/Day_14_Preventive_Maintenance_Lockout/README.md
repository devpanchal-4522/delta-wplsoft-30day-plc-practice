# Day 14: Preventive Maintenance Lockout

## Problem
Count machine operating cycles (`Y0`); after 1,000 cycles, lock out operation and activate service beacon (`Y2`).

## Solution
Counted cycles in `C0 K1000`, set lockout bit `M10` (`SET M10`) at 1,000 cycles to inhibit `Y0` and turn ON beacon `Y2` until maintenance reset.
