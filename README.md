# Delta DVP PLC Programming — 30-Day WPLSoft v2.53 Practice Series

A structured 30-day industrial automation and PLC ladder logic repository built and verified in **Delta WPLSoft v2.53** targeting the **Delta DVP Series** architecture.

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
## Skills & Instruction Set Covered

* **Bit Logic & Safety Interlocks:** `LD`, `LDI`, `AND`, `ANI`, `OR`, `OUT`, `SET`, `RST`, `PLS`, `ALT`, `MC` / `MCR`
* **Timers & Counters:** 100 ms / 10 ms Timers (`TMR`), Cascaded Timers, Up Counters (`CNT`), `INC` / `DEC`
* **Sequential Control:** Step Ladder (`STL`), Flag-based State Machines, `A+ B+ A- B-` Pneumatic Sequencing
* **Data Handling & Math:** `MOV`, `BMOV`, `BIN`, `SCL` / `MUL` / `DIV` / `SUB`, Comparison Contacts (`LD=`, `LD>`, `LD>=`, `LD<`, `CMP`)
* **Bit Shifting & Diagnostics:** Left/Right Bit Shift Registers (`SFTL`, `SFTR`), Jam Detection, Preventive Maintenance Lockouts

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
