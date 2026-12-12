# Step 9: Post-layout simulation (ADE L)

1. Keep the same ADE L and waveform windows open.
2. Set Plotting mode to **Append**, so the new curves are drawn on top of the old ones.
3. Change the config binding to `av_extracted` and save.
4. Click **Netlist and Run** again.

If Spectre reports `undefined model cmodel`, the file [`data/cmodel.scs`](../data/cmodel.scs) is missing from Model Libraries.

**Result: tPHL = 71.50 ps, tPLH = 156.91 ps.**

**1. Plotting mode set to Append (values still from the pre-layout run)**

![Plotting mode set to Append (values still from the pre-layout run)](01_plotting_mode_append.png)

**2. Post-layout netlist with the parasitic capacitors (saved from the 8 December run of the same setup)**

![Post-layout netlist with the parasitic capacitors (saved from the 8 December run of the same setup)](02_postlayout_netlist_with_parasitics.png)

**3. Post-layout results in ADE L**

![Post-layout results in ADE L](03_postlayout_results_in_ade.png)

---

[< Pre-layout simulation (ADE L)](../08_prelayout_simulation) | [All steps](../README.md) | [Pre-layout and post-layout comparison >](../10_pre_vs_post_comparison)
