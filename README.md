# Delta DVP PLC Programming — 30-Day WPLSoft v2.53 Practice Series

![Platform](https://img.shields.io/badge/PLC-Delta_DVP_Series-0b4f8a)
![IDE](https://img.shields.io/badge/IDE-WPLSoft_v2.53-2ea44f)
![Language](https://img.shields.io/badge/Language-Ladder_Diagram_(LD)_/_STL-orange)
![Status](https://img.shields.io/badge/Status-Completed_(30%2F30_Days)-brightgreen)

A structured 30-day industrial automation and PLC ladder logic repository built and verified in **Delta WPLSoft v2.53** (Sep 10 – Oct 09) targeting the **Delta DVP Series** architecture.

This repository progresses from foundational motor latching and hardware-style safety interlocks to multi-step state machines, analog scaling, shift registers, and integrated batch process control.

---

## Repository Structure

```text
delta-wplsoft-30day-plc-practice/
├── README.md
├── docs/
│   └── 30_Day_Curriculum_Guide.pdf        # Exported curriculum reference
├── 01_Motor_Control_and_Safety/           # Days 01 – 05
├── 02_Timers_and_Sequencing/              # Days 06 – 10
├── 03_Counters_and_State_Machines/        # Days 11 – 20
├── 04_Data_Registers_Analog_and_Math/     # Days 21 – 25
└── 05_Fault_Detection_and_Batch_Control/  # Days 26 – 30
```

> **Tip for Reviewers:** Each day folder contains the native WPLSoft project file (`.dvp`), a ladder logic export/screenshot, and test verification notes.

---

## Skills & Instruction Set Covered

* **Bit Logic & Safety Interlocks:** `LD`, `LDI`, `AND`, `ANI`, `OR`, `OUT`, `SET`, `RST`, `PLS`, `ALT`, `MC` / `MCR`
* **Timers & Counters:** 100 ms / 10 ms Timers (`TMR`), Cascaded Timers, Up Counters (`CNT`), `INC` / `DEC`
* **Sequential Control:** Step Ladder (`STL`), Flag-based State Machines, `A+ B+ A- B-` Pneumatic Sequencing
* **Data Handling & Math:** `MOV`, `BMOV`, `BIN`, `SCL` / `MUL` / `DIV` / `SUB`, Comparison Contacts (`LD=`, `LD>`, `LD>=`, `LD<`, `CMP`)
* **Bit Shifting & Diagnostics:** Left/Right Bit Shift Registers (`SFTL`, `SFTR`), Jam Detection, Preventive Maintenance Lockouts

---

## Curriculum & Module Breakdown

### Module 1: Motor Control, Safety & Interlocks (Days 01–05)
Focuses on industrial start/stop seal-in circuits, mutual exclusion interlocks, two-hand operator safety, and master control zones.

| Day | Date | Project Title | Control Summary | Key Instructions | Folder |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **01** | Sep 10 | Traditional Motor Latch (DOL) | Parallel seal-in latch (`X0`/`X1` &rarr; `Y0`) strictly without `SET`/`RST` | `LD`, `OR`, `ANI`, `OUT` | `Day01_DOL_Latch/` |
| **02** | Sep 11 | Fwd/Rev Motor Interlock | Mutual NC interlocks between Fwd (`Y0`) and Rev (`Y1`) with shared Stop (`X1`) | `LD`, `LDI`, `SET`, `RST` | `Day02_Fwd_Rev_Interlock/` |
| **03** | Sep 12 | Dual-Hand Safety Press | Hydraulic press (`Y0`) fires only if `X0` and `X1` actuate within 500 ms | `TMR`, `AND`, `OUT` | `Day03_Dual_Hand_Press/` |
| **04** | Sep 13 | Single-Button Toggle (Flip-Flop) | Momentary push button (`X0`) alternates work lamp (`Y0`) state per press | `PLS`, `ALT` | `Day04_Single_Button_Toggle/` |
| **05** | Sep 14 | Master E-Stop Zone Control | Master control relay zone cutting outputs `Y0`–`Y2` immediately on E-Stop (`X0`) | `MC`, `MCR` | `Day05_Master_EStop_Zone/` |

---

### Module 2: Timers, Sequencing & Star-Delta (Days 06–10)
Covers pre-start warning delays, oscillation strobes, off-delay cooling, reduced-voltage motor starting, and inrush-limited pump staging.

| Day | Date | Project Title | Control Summary | Key Instructions | Folder |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **06** | Sep 15 | Conveyor Siren Pre-Warning | Alarm horn (`Y0`) sounds for 5 s (`T0 K50`) before main conveyor (`Y1`) starts | `TMR`, `ANI`, `LD` | `Day06_Conveyor_PreWarning/` |
| **07** | Sep 16 | Flashing Hazard Beacon | Fault sensor (`X0`) triggers a 1 Hz (0.5 s ON / 0.5 s OFF) strobe (`Y0`) | `TMR` cascade / `M1013` | `Day07_Flashing_Beacon/` |
| **08** | Sep 17 | Off-Delay Ventilation Fan | Turning OFF oven (`X0`) keeps exhaust fan (`Y0`) running for 15 s post-purge | `TMR`, `LDF`, `SET`, `RST` | `Day08_OffDelay_Fan/` |
| **09** | Sep 18 | Star-Delta Motor Transition | Main (`Y0`) + Star (`Y1`) for 6 s, 50 ms dead-time pause, then Delta (`Y2`) | `TMR`, NC interlocks, `OUT` | `Day09_Star_Delta_Starter/` |
| **10** | Sep 19 | 3-Stage Cascaded Pump Start | Staggered startup of Pumps `Y0` (0 s), `Y1` (7 s), and `Y2` (14 s) | `TMR` (Cascaded), `OUT` | `Day10_Cascaded_Pumps/` |

---

### Module 3: Counters, Sorting & State Machines (Days 11–20)
Introduces event counting, bidirectional tracking, multi-stage process sequencing, and pneumatic Step Ladder (`STL`) control.

| Day | Date | Project Title | Control Summary | Key Instructions | Folder |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **11** | Sep 20 | Parts Batch Counter | Stops feed conveyor (`Y0`) and lights `Y1` when proximity count (`C0`) hits 20 | `CNT`, `RST`, `LD=` | `Day11_Batch_Counter/` |
| **12** | Sep 21 | High-Speed Reject Sorter | Fires pneumatic ram (`Y0`) for 1.5 s on every 5th bad unit (`X0`), then resets | `CNT`, `TMR`, `RST` | `Day12_Reject_Sorter/` |
| **13** | Sep 22 | Up/Down Garage Counter | Increments on `X0`, decrements on `X1`; lights "LOT FULL" (`Y0`) at 50 vehicles | `INC`, `DEC`, `CMP` | `Day13_Garage_Counter/` |
| **14** | Sep 23 | Preventive Maintenance Lockout | Locks out machine (`Y0`) and activates service beacon (`Y2`) after 1,000 cycles | `CNT`, `SET`, `RST` | `Day14_PM_Lockout/` |
| **15** | Sep 24 | Bottle Fill & Cap Sequencer | Detects bottle (`X0`), stops line, fills 3 s (`Y1`), caps 2 s (`Y2`), resumes | `TMR`, `SET`, `RST`, Flags | `Day15_Bottle_Fill_Cap/` |
| **16** | Sep 25 | Alternating Duty/Standby Pumps | Alternates Pump A (`Y0`) and Pump B (`Y1`) across level cycles (`X0`) to equalize wear | `PLS`, `ALT`, `AND` | `Day16_Duty_Standby_Pumps/` |
| **17** | Sep 26 | Pedestrian Crosswalk Priority | Green (25 s) / Yellow (4 s) / Red (20 s); `X0` truncates active Green to 5 s | `TMR`, `MOV`, Comparison | `Day17_Crosswalk_Priority/` |
| **18** | Sep 27 | 3-Floor Elevator Dispatcher | Compares call buttons (`X1`–`X3`) vs limit switches (`X4`–`X6`) to drive `Y0`/`Y1` | `CMP`, `MOV`, Interlocks | `Day18_Elevator_Dispatcher/` |
| **19** | Sep 28 | Automated Agitation Washer | Fills (`Y0`), agitates Fwd/Rev (`Y1`/`Y2` every 3 s for 30 s), drains 10 s (`Y3`) | `TMR`, `CNT`, `SET`, `RST` | `Day19_Agitation_Washer/` |
| **20** | Sep 29 | Pneumatic Pick-and-Place | Executes strict `A+ B+ A- B-` cycle using reed switches (`X0`–`X3`) | `STL` / Sequencer | `Day20_Pick_and_Place/` |

---

### Module 4: Data Registers, Analog Scaling & Math (Days 21–25)
Covers dynamic timer presets, raw-to-engineering unit scaling, thermal trip thresholds, shift archiving, and OEE yield calculations.

| Day | Date | Project Title | Control Summary | Key Instructions | Folder |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **21** | Sep 30 | Recipe Timer Preset Selector | Loads 10 s (`X0`) or 25 s (`X1`) batch duration dynamically into register `D0` | `MOV`, `TMR T0 D0` | `Day21_Recipe_Presets/` |
| **22** | Oct 01 | Analog Level Scaling & Alarm | Scales raw `D100` (0–4000) to `D102` (0–100%); triggers High Alarm (`Y0`) > 85% | `SCL` / `MUL`, `DIV`, `LD>` | `Day22_Analog_Scaling/` |
| **23** | Oct 02 | Temperature Threshold Cutout | Monitors RTD `D110`: fan (`Y0`) ON > 60 °C; E-Stop lockout (`Y1`) > 90 °C | `LD>=`, `LD<`, `OUT` | `Day23_Temp_Cutout/` |
| **24** | Oct 03 | Shift Production Hourly Logger | Archives live count `D200` into `D201` on shift pulse and clears `D200` | `MOV`, `BMOV`, `RST` | `Day24_Shift_Logger/` |
| **25** | Oct 04 | Yield & Defect Percentage Math | Computes $\text{Yield} = \frac{(\text{Total} - \text{Rejects}) \times 100}{\text{Total}}$ from `D0`, `D1` into `D2` | `SUB`, `MUL`, `DIV` | `Day25_Yield_Math/` |

---

### Module 5: Fault Detection, Shift Registers & Batching (Days 26–30)
Combines line diagnostics, pulse-based maintenance, BCD decoding, conveyor bit-tracking, and full multi-silo batch integration.

| Day | Date | Project Title | Control Summary | Key Instructions | Folder |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **26** | Oct 05 | Conveyor Jam Detection | Trips line (`Y0`) and sounds Jam Siren (`Y1`) if photo-eye (`X0`) stays blocked > 3 s | `TMR`, `AND`, `RST` | `Day26_Jam_Detection/` |
| **27** | Oct 06 | Auto-Lubrication Pulse Counter | Counts rising edges (`PLS X0`); runs lube pump (`Y0`) for 10 s every 50 starts | `PLS`, `CNT`, `TMR`, `RST` | `Day27_Auto_Lubrication/` |
| **28** | Oct 07 | BCD Security Code Interlock | Converts 8-bit thumbwheel inputs (`X0`–`X7`) and unlocks gate (`Y0`) if equal to `K1234` | `BIN`, `LD=`, `SET` | `Day28_BCD_Security/` |
| **29** | Oct 08 | FIFO 3-Slot Part Shift Register | Tracks part status across 3 conveyor zones on every index pulse (`X0`) | `SFTL`, `SFTR` | `Day29_FIFO_Shift_Register/` |
| **30** | Oct 09 | Dual-Silo Batch Mixing System | Dispenses Silo A (`Y0`) & B (`Y1`) to weight target, mixes 20 s (`Y2`), checks `D0`, discharges (`Y3`) | `MC`/`MCR`, `TMR`, `CMP`, `RST` | `Day30_Dual_Silo_Batching/` |

---

## Featured Capstone Highlight: Day 30 — Dual-Silo Batch Mixing Automation

As the culminating exercise, Day 30 integrates master safety zones, sequential dispensing, timed agitation, analog/register threshold checking, and controlled discharge into a single cohesive machine cycle.

### I/O & Register Allocation Table (Day 30)

| Address | Type | Symbol / Tag | Description |
| :--- | :--- | :--- | :--- |
| `X0` | Digital Input | `ESTOP_OK` | Master safety permissive for `MC`/`MCR` zone |
| `X1` | Digital Input | `START_BATCH` | Initiates dual-silo batch cycle |
| `Y0` | Digital Output | `SILO_A_VALVE` | Dispenses Material A until target weight register is reached |
| `Y1` | Digital Output | `SILO_B_VALVE` | Dispenses Material B until target weight register is reached |
| `Y2` | Digital Output | `MIXER_MOTOR` | Agitates batch for 20 seconds (`T0 K200`) |
| `Y3` | Digital Output | `DISCHARGE_VALVE` | Opens tank discharge once mixing and thermal checks pass |
| `D0` | Data Register | `BATCH_TEMP` | Monitored process temperature register |
| `T0` | Timer (100 ms) | `MIX_TIMER` | 20-second agitation cycle timer |

---

## How to Run & Simulate in WPLSoft v2.53

1. Open **Delta WPLSoft v2.53** and load any `.dvp` file from the module folders.
2. Click **Simulator** (`Options` &rarr; `Simulator`) to launch the built-in DVP virtual PLC runtime.
3. Select **Communication** &rarr; **Write to PLC** (`Ctrl + F8`), then switch the virtual PLC to **RUN** mode (`Ctrl + F11`).
4. Toggle inputs (`X0`, `X1`, etc.) or write test values to data registers (`D0`, `D100`, `D110`) via **Device Monitoring** to verify interlocks, timers, and outputs.

---

## Author

**Dev Panchal**  
*B.Tech in Robotics & Automation*  
[GitHub](https://github.com/devpanchal-4522) • [LinkedIn](#)
