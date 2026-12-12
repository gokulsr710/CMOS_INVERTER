# Step 8: Pre-layout simulation (ADE L)

1. Set the config to `schematic` (step 7) and save.
2. From the config schematic choose **Launch > ADE L**.
3. In **Setup > Model Libraries** add the PDK file `gpdk090.scs`, section `NN`, and [`data/cmodel.scs`](../data/cmodel.scs). The second file is needed for the extracted capacitors in step 9.
4. Add a `tran` analysis: stop time 10 ns, accuracy `moderate`.
5. In **Outputs > Setup** add `Vin`, `Vout` and these two expressions:

   ```
   tPHL = cross(VT("/out") 0.6 1 'falling) - cross(VT("/in") 0.6 1 'rising)
   tPLH = cross(VT("/out") 0.6 1 'rising)  - cross(VT("/in") 0.6 1 'falling)
   ```
6. Set Plotting mode to **Replace** and click the green **Netlist and Run** button.

Picture 3 was taken right after loading a saved state, so its Value column still shows numbers from an older run. The pre-layout results are in picture 5.

**Result: tPHL = 68.75 ps, tPLH = 153.80 ps.**

**1. ADE L just launched**

![ADE L just launched](01_ade_l_launched.png)

**2. Loading a saved ADE state**

![Loading a saved ADE state](02_load_saved_state.png)

**3. Analysis and outputs set up, before the run**

![Analysis and outputs set up, before the run](03_ade_l_setup_loaded.png)

**4. Pre-layout netlist: only the two transistors inside the inverter**

![Pre-layout netlist: only the two transistors inside the inverter](04_prelayout_netlist.png)

**5. Pre-layout results in ADE L**

![Pre-layout results in ADE L](05_prelayout_results_in_ade.png)

**6. Pre-layout waveform**

![Pre-layout waveform](06_prelayout_waveform_full.png)

**7. Pre-layout output rising edge**

![Pre-layout output rising edge](07_prelayout_rising_edge_zoom.png)

---

[< Config view (Hierarchy Editor)](../07_config_view) | [All steps](../README.md) | [Post-layout simulation (ADE L) >](../09_postlayout_simulation)
