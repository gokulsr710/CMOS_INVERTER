# CMOS Inverter: schematic to post-layout simulation in Cadence Virtuoso

A complete custom IC flow for a CMOS inverter in the 90 nm `gpdk090` PDK. It covers schematic, layout, DRC, LVS, parasitic extraction, and a comparison of pre-layout and post-layout delay. Each step has its own folder with screenshots.

![Pre-layout and post-layout rising edge](10_pre_vs_post_comparison/02_rising_edge_zoom_tPLH.png)

## Results

| Check | Result |
|---|---|
| DRC | 6970 rules checked, 0 errors |
| LVS | Schematic and Layout Match |
| Extraction | 47 capacitors, 16 resistors |

| Delay (50% to 50%) | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tPHL | 68.75 ps | 71.50 ps | +4.0% |
| tPLH | 153.80 ps | 156.91 ps | +2.0% |
| Average | 111.27 ps | 114.21 ps | +2.6% |

Conditions: VDD = 1.2 V, 27 °C, 10 fF load, 50 ps input edges, W/L = 120 nm / 100 nm for both transistors.

## Tools

- Cadence Virtuoso IC6.1.8 (Schematic Editor, Layout XL, Hierarchy Editor, ADE L)
- Assura for DRC and LVS
- Quantus 21.2 for parasitic extraction
- Spectre 21.1
- `gpdk090` v4.6 PDK

The PDK is not included here. You need your own licensed Cadence installation to repeat the flow.

## Steps

| Step | Folder |
|---|---|
| 1. Schematic and symbol | [01_schematic_and_symbol](01_schematic_and_symbol) |
| 2. Testbench | [02_testbench](02_testbench) |
| 3. Layout | [03_layout](03_layout) |
| 4. DRC (Assura) | [04_drc](04_drc) |
| 5. LVS (Assura) | [05_lvs](05_lvs) |
| 6. Parasitic extraction (Quantus RCX) | [06_rcx](06_rcx) |
| 7. Config view (Hierarchy Editor) | [07_config_view](07_config_view) |
| 8. Pre-layout simulation (ADE L) | [08_prelayout_simulation](08_prelayout_simulation) |
| 9. Post-layout simulation (ADE L) | [09_postlayout_simulation](09_postlayout_simulation) |
| 10. Pre-layout and post-layout comparison | [10_pre_vs_post_comparison](10_pre_vs_post_comparison) |

Other files are in [`data`](data): all parasitic values, the delay results, and the capacitor model file.

---

## 1. Schematic and symbol

1. Create the cell `inverter_layoutnew` in library `inverter_gpdk090` (attached to the `gpdk090` technology) and open a `schematic` view.
2. Press `i` and place `pmos1v` and `nmos1v` from `gpdk090`. Both use W = 120 nm, L = 100 nm, m = 1.
3. Join the gates to `vin` and the drains to `vout`. Tie the PMOS source and body to `vdd`, and the NMOS source and body to `gnd`.
4. Add the pins `vin`, `vout`, `vdd`, `gnd` with `p`, then **Check and Save**.
5. Create the symbol with **Create > Cellview > From Cellview**.

**1. Inverter schematic**

![Inverter schematic](01_schematic_and_symbol/01_inverter_schematic.png)

**2. Inverter symbol**

![Inverter symbol](01_schematic_and_symbol/02_inverter_symbol.png)

---

## 2. Testbench

Create the cell `inverter_tb` and place the inverter symbol with these sources and load:

| Instance | Component | Value |
|---|---|---|
| V0 | `vdc` | 1.2 V supply |
| V1 | `vpulse` | 0 to 1.2 V, delay 1 ns, rise 50 ps, fall 50 ps, width 2 ns, period 4 ns |
| C0 | `cap` | 10 fF load on `out` |
| I0 | `inverter_layoutnew` | device under test |

**1. Testbench schematic**

![Testbench schematic](02_testbench/01_testbench_schematic.png)

---

## 3. Layout

1. From the schematic choose **Launch > Layout XL** and generate the devices from source.
2. Route `vin` (poly and Metal1), `vout` (Metal1) and the `vdd` / `gnd` rails. Add the n-well and substrate body contacts.
3. Add pins with the same names as the schematic, then save.
4. Press `Shift+F` to show every hierarchy level and `f` to fit the view.

**1. Inverter layout with all levels shown**

![Inverter layout with all levels shown](03_layout/01_inverter_layout_full_hierarchy.png)

---

## 4. DRC (Assura)

1. In the layout window choose **Assura > Run DRC**.
2. Set Technology to `gpdk090`, type a run name and run directory, then click **OK**.

The run shown here was started from a run file instead of the form, with `assura drc_run.rsf`. Both use the same PDK rule file.

**Result: 6970 rules checked, 0 errors.** The error file is empty.

**1. Assura menu in the layout window**

![Assura menu in the layout window](04_drc/01_assura_menu.png)

**2. Run DRC form**

![Run DRC form](04_drc/02_run_drc_form.png)

**3. DRC run file**

![DRC run file](04_drc/03_drc_run_file.png)

**4. DRC summary: 6970 rules checked**

![DRC summary: 6970 rules checked](04_drc/04_drc_summary_6970_rules.png)

**5. DRC log: finished normally, error file has 0 lines**

![DRC log: finished normally, error file has 0 lines](04_drc/05_drc_log_zero_errors.png)

---

## 5. LVS (Assura)

1. Choose **Assura > Run LVS**.
2. Check that the schematic source is `inverter_layoutnew / schematic` and the layout source is `inverter_layoutnew / layout`.
3. Set the run name to `inverter_layoutnew` and click **OK**.
4. To reopen the result later, use **Assura > Open Run**. The run must be open before parasitic extraction.

**Result: Schematic and Layout Match.**

**1. Run LVS form**

![Run LVS form](05_lvs/01_run_lvs_form.png)

**2. LVS result: Schematic and Layout Match**

![LVS result: Schematic and Layout Match](05_lvs/02_lvs_match.png)

**3. Open Run form for the saved LVS run**

![Open Run form for the saved LVS run](05_lvs/03_open_saved_lvs_run.png)

---

## 6. Parasitic extraction (Quantus RCX)

1. With the LVS run open, choose **Assura > Run Quantus**.
2. **Setup** tab: Technology `gpdk090`, output as an extracted view named `av_extracted`.
3. **Extraction** tab: Extraction Type `RC`, Cap Coupling Mode `Coupled`, Ref Node `gnd`.
4. Click **OK**, then open `inverter_layoutnew / av_extracted` and press `Shift+F`.

The pictures show the technology, RC and parasitic component settings. The output setting is in the same Setup tab, between the parts shown in pictures 1 and 3. The result is the 2 transistors plus **47 parasitic capacitors** and **16 parasitic resistors**. All values are in [`data/rcx_parasitics.csv`](data/rcx_parasitics.csv).

**1. Quantus form, Setup tab**

![Quantus form, Setup tab](06_rcx/01_quantus_setup_tab.png)

**2. Quantus form, Extraction tab with RC selected**

![Quantus form, Extraction tab with RC selected](06_rcx/02_quantus_extraction_tab_rc.png)

**3. Quantus form, parasitic component names**

![Quantus form, parasitic component names](06_rcx/03_quantus_parasitic_components.png)

**4. The av_extracted view**

![The av_extracted view](06_rcx/04_av_extracted_view.png)

**5. Every extracted R and C value**

![Every extracted R and C value](06_rcx/05_parasitic_values.png)

---

## 7. Config view (Hierarchy Editor)

The config view decides whether the simulator uses the schematic or the extracted layout.

1. Choose **File > New > Cellview**, cell `inverter_tb`, type `config`. Set the top view to `schematic` and use the `spectre` template.
2. In the Hierarchy Editor, right-click `inverter_layoutnew` and choose **Set Cell View**:
   - `schematic` for the pre-layout simulation
   - `av_extracted` for the post-layout simulation
3. Save, then open the testbench **through the config**, with both options set to **yes**. The title bar then shows `Config: ... inverter_tb config`.

**1. Open the config and the top cellview together**

![Open the config and the top cellview together](07_config_view/01_open_config_dialog.png)

**2. inverter_layoutnew bound to av_extracted**

![inverter_layoutnew bound to av_extracted](07_config_view/02_hierarchy_editor_av_extracted.png)

**3. The saved binding**

![The saved binding](07_config_view/03_config_binding_file.png)

**4. Testbench opened through the config**

![Testbench opened through the config](07_config_view/04_testbench_opened_through_config.png)

---

## 8. Pre-layout simulation (ADE L)

1. Set the config to `schematic` (step 7) and save.
2. From the config schematic choose **Launch > ADE L**.
3. In **Setup > Model Libraries** add the PDK file `gpdk090.scs`, section `NN`, and [`data/cmodel.scs`](data/cmodel.scs). The second file is needed for the extracted capacitors in step 9.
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

![ADE L just launched](08_prelayout_simulation/01_ade_l_launched.png)

**2. Loading a saved ADE state**

![Loading a saved ADE state](08_prelayout_simulation/02_load_saved_state.png)

**3. Analysis and outputs set up, before the run**

![Analysis and outputs set up, before the run](08_prelayout_simulation/03_ade_l_setup_loaded.png)

**4. Pre-layout netlist: only the two transistors inside the inverter**

![Pre-layout netlist: only the two transistors inside the inverter](08_prelayout_simulation/04_prelayout_netlist.png)

**5. Pre-layout results in ADE L**

![Pre-layout results in ADE L](08_prelayout_simulation/05_prelayout_results_in_ade.png)

**6. Pre-layout waveform**

![Pre-layout waveform](08_prelayout_simulation/06_prelayout_waveform_full.png)

**7. Pre-layout output rising edge**

![Pre-layout output rising edge](08_prelayout_simulation/07_prelayout_rising_edge_zoom.png)

---

## 9. Post-layout simulation (ADE L)

1. Keep the same ADE L and waveform windows open.
2. Set Plotting mode to **Append**, so the new curves are drawn on top of the old ones.
3. Change the config binding to `av_extracted` and save.
4. Click **Netlist and Run** again.

If Spectre reports `undefined model cmodel`, the file [`data/cmodel.scs`](data/cmodel.scs) is missing from Model Libraries.

**Result: tPHL = 71.50 ps, tPLH = 156.91 ps.**

**1. Plotting mode set to Append (values still from the pre-layout run)**

![Plotting mode set to Append (values still from the pre-layout run)](09_postlayout_simulation/01_plotting_mode_append.png)

**2. Post-layout netlist with the parasitic capacitors (saved from the 8 December run of the same setup)**

![Post-layout netlist with the parasitic capacitors (saved from the 8 December run of the same setup)](09_postlayout_simulation/02_postlayout_netlist_with_parasitics.png)

**3. Post-layout results in ADE L**

![Post-layout results in ADE L](09_postlayout_simulation/03_postlayout_results_in_ade.png)

---

## 10. Pre-layout and post-layout comparison

Curve colours: **yellow** is pre-layout Vout and **cyan** is post-layout Vout. The input is the same in both runs, so red (pre) is hidden under green (post).

| Delay | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tPHL | 68.75 ps | 71.50 ps | +2.75 ps (+4.0%) |
| tPLH | 153.80 ps | 156.91 ps | +3.12 ps (+2.0%) |
| Average | 111.27 ps | 114.21 ps | +2.93 ps (+2.6%) |

- The post-layout output is slower because the wiring adds parasitic resistance and capacitance.
- tPLH is more than twice tPHL because the PMOS and NMOS have the same width (120 nm) and holes move more slowly than electrons. A wider PMOS would balance the two edges.

**1. Both runs over 10 ns**

![Both runs over 10 ns](10_pre_vs_post_comparison/01_pre_and_post_overlay_full.png)

**2. Output rising edge (tPLH)**

![Output rising edge (tPLH)](10_pre_vs_post_comparison/02_rising_edge_zoom_tPLH.png)

**3. Output falling edge (tPHL)**

![Output falling edge (tPHL)](10_pre_vs_post_comparison/03_falling_edge_zoom_tPHL.png)
