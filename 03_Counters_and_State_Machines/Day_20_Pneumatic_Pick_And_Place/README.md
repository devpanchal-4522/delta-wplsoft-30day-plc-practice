# Day 20: Pneumatic Pick-and-Place (A+ B+ A- B-)

## Problem
Execute strict step sequence: Extend A (`Y0`), Extend B (`Y1`), Retract A, Retract B confirmed by magnetic reed switches (`X0`–`X3`).

## Solution
Stepped through `A+` (`Y0`), `B+` (`Y1`), `A−`, and `B−` sequentially, advancing each step only after its corresponding reed switch (`X0`–`X3`) confirms stroke completion.
