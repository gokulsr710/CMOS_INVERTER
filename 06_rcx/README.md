# Step 6: Parasitic extraction (Quantus RCX)

1. With the LVS run open, choose **Assura > Run Quantus**.
2. **Setup** tab: Technology `gpdk090`, output as an extracted view named `av_extracted`.
3. **Extraction** tab: Extraction Type `RC`, Cap Coupling Mode `Coupled`, Ref Node `gnd`.
4. Click **OK**, then open `inverter_layoutnew / av_extracted` and press `Shift+F`.

The pictures show the technology, RC and parasitic component settings. The output setting is in the same Setup tab, between the parts shown in pictures 1 and 3. The result is the 2 transistors plus **47 parasitic capacitors** and **16 parasitic resistors**. All values are in [`data/rcx_parasitics.csv`](../data/rcx_parasitics.csv).

**1. Quantus form, Setup tab**

![Quantus form, Setup tab](01_quantus_setup_tab.png)

**2. Quantus form, Extraction tab with RC selected**

![Quantus form, Extraction tab with RC selected](02_quantus_extraction_tab_rc.png)

**3. Quantus form, parasitic component names**

![Quantus form, parasitic component names](03_quantus_parasitic_components.png)

**4. The av_extracted view**

![The av_extracted view](04_av_extracted_view.png)

**5. Every extracted R and C value**

![Every extracted R and C value](05_parasitic_values.png)

---

[< LVS (Assura)](../05_lvs) | [All steps](../README.md) | [Config view (Hierarchy Editor) >](../07_config_view)
