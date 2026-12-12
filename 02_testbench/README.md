# Step 2: Testbench

Create the cell `inverter_tb` and place the inverter symbol with these sources and load:

| Instance | Component | Value |
|---|---|---|
| V0 | `vdc` | 1.2 V supply |
| V1 | `vpulse` | 0 to 1.2 V, delay 1 ns, rise 50 ps, fall 50 ps, width 2 ns, period 4 ns |
| C0 | `cap` | 10 fF load on `out` |
| I0 | `inverter_layoutnew` | device under test |

**1. Testbench schematic**

![Testbench schematic](01_testbench_schematic.png)

---

[< Schematic and symbol](../01_schematic_and_symbol) | [All steps](../README.md) | [Layout >](../03_layout)
