# Day 24: Shift Production Logger

## Problem
Log part counts continuously into `D200`; on shift pulse signal, copy current tally to archive register `D201` and clear `D200`.

## Solution
Incremented `D200` on part pulses and, on the rising edge of the shift trigger, copied `D200` to `D201` (`MOV D200 D201`) and cleared `D200`.
