# Step 10: Pre-layout and post-layout comparison

Curve colours: **yellow** is pre-layout Vout and **cyan** is post-layout Vout. The input is the same in both runs, so red (pre) is hidden under green (post).

| Delay | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tPHL | 68.75 ps | 71.50 ps | +2.75 ps (+4.0%) |
| tPLH | 153.80 ps | 156.91 ps | +3.12 ps (+2.0%) |
| Average | 111.27 ps | 114.21 ps | +2.93 ps (+2.6%) |

- The post-layout output is slower because the wiring adds parasitic resistance and capacitance.
- tPLH is more than twice tPHL because the PMOS and NMOS have the same width (120 nm) and holes move more slowly than electrons. A wider PMOS would balance the two edges.

**1. Both runs over 10 ns**

![Both runs over 10 ns](01_pre_and_post_overlay_full.png)

**2. Output rising edge (tPLH)**

![Output rising edge (tPLH)](02_rising_edge_zoom_tPLH.png)

**3. Output falling edge (tPHL)**

![Output falling edge (tPHL)](03_falling_edge_zoom_tPHL.png)

---

[< Post-layout simulation (ADE L)](../09_postlayout_simulation) | [All steps](../README.md)
