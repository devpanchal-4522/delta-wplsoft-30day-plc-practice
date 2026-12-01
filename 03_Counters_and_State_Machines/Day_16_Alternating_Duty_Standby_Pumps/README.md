# Day 16: Alternating Duty/Standby Pumps

## Problem
Level switch (`X0`) triggers Pump A (`Y0`) on odd cycles and Pump B (`Y1`) on even cycles to equalize wear.

## Solution
Toggled duty flag `M0` (`PLS` + `ALT`) on each rising edge of `X0`, routing `X0` to `Y0` when `M0` is ON and to `Y1` when `M0` is OFF.
