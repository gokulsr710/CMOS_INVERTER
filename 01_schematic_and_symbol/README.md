# Step 1: Schematic and symbol

1. Create the cell `inverter_layoutnew` in library `inverter_gpdk090` (attached to the `gpdk090` technology) and open a `schematic` view.
2. Press `i` and place `pmos1v` and `nmos1v` from `gpdk090`. Both use W = 120 nm, L = 100 nm, m = 1.
3. Join the gates to `vin` and the drains to `vout`. Tie the PMOS source and body to `vdd`, and the NMOS source and body to `gnd`.
4. Add the pins `vin`, `vout`, `vdd`, `gnd` with `p`, then **Check and Save**.
5. Create the symbol with **Create > Cellview > From Cellview**.

**1. Inverter schematic**

![Inverter schematic](01_inverter_schematic.png)

**2. Inverter symbol**

![Inverter symbol](02_inverter_symbol.png)

---

[All steps](../README.md) | [Testbench >](../02_testbench)
