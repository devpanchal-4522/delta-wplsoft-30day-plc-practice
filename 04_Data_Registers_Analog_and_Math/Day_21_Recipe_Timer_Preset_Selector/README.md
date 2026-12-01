# Day 21: Recipe Timer Preset Selector

## Problem
Selector inputs (`X0` = Recipe A, `X1` = Recipe B) load batch fill durations (10 s vs. 25 s) dynamically into timer register `D0`.

## Solution
Used `MOV K100 D0` for Recipe A (`X0`) and `MOV K250 D0` for Recipe B (`X1`), using `D0` as the preset value for timer `T0`.
