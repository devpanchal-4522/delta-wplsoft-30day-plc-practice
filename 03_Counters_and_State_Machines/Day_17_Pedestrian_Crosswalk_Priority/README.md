# Day 17: Pedestrian Crosswalk Priority

## Problem
Traffic cycle runs Green (25 s), Yellow (4 s), Red (20 s); pressing pedestrian button (`X0`) during Green reduces remaining Green to 5 s.

## Solution
Ran Green, Yellow, and Red timers in sequence and used `MOV` / comparison logic during Green so pressing `X0` adjusts remaining Green time to 5 s.
