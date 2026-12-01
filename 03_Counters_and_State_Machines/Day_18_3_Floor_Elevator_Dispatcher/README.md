# Day 18: 3-Floor Elevator Dispatcher

## Problem
Floor call buttons (`X1`–`X3`) move cabin Up (`Y0`) or Down (`Y1`) until position limit switches (`X4`–`X6`) match the target floor register.

## Solution
Stored the requested floor (`1`–`3`) in `D0`, tracked current floor in `D1` from `X4`–`X6`, and used comparisons (`LD< D1 D0` for Up `Y0`, `LD> D1 D0` for Down `Y1`) until matched.
