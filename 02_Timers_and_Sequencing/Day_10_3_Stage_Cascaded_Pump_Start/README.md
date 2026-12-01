# Day 10: 3-Stage Cascaded Pump Start

## Problem
Master start energizes Pump 1 (`Y0`) instantly, Pump 2 (`Y1`) after 7 s, and Pump 3 (`Y2`) after 14 s to limit electrical inrush.

## Solution
Solved with **2 methods**:
1. **Cascaded Timers:** `T0 K70` turns on Pump 2 (`Y1`) at 7 s and starts `T1 K70` to turn on Pump 3 (`Y2`) at 14 s.
2. **Parallel Timers:** Master run bit starts both `T0 K70` (7 s for `Y1`) and `T1 K140` (14 s for `Y2`) simultaneously from start.
