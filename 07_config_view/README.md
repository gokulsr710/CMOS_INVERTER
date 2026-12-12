# Step 7: Config view (Hierarchy Editor)

The config view decides whether the simulator uses the schematic or the extracted layout.

1. Choose **File > New > Cellview**, cell `inverter_tb`, type `config`. Set the top view to `schematic` and use the `spectre` template.
2. In the Hierarchy Editor, right-click `inverter_layoutnew` and choose **Set Cell View**:
   - `schematic` for the pre-layout simulation
   - `av_extracted` for the post-layout simulation
3. Save, then open the testbench **through the config**, with both options set to **yes**. The title bar then shows `Config: ... inverter_tb config`.

**1. Open the config and the top cellview together**

![Open the config and the top cellview together](01_open_config_dialog.png)

**2. inverter_layoutnew bound to av_extracted**

![inverter_layoutnew bound to av_extracted](02_hierarchy_editor_av_extracted.png)

**3. The saved binding**

![The saved binding](03_config_binding_file.png)

**4. Testbench opened through the config**

![Testbench opened through the config](04_testbench_opened_through_config.png)

---

[< Parasitic extraction (Quantus RCX)](../06_rcx) | [All steps](../README.md) | [Pre-layout simulation (ADE L) >](../08_prelayout_simulation)
