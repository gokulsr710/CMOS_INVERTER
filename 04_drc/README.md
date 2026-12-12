# Step 4: DRC (Assura)

1. In the layout window choose **Assura > Run DRC**.
2. Set Technology to `gpdk090`, type a run name and run directory, then click **OK**.

The run shown here was started from a run file instead of the form, with `assura drc_run.rsf`. Both use the same PDK rule file.

**Result: 6970 rules checked, 0 errors.** The error file is empty.

**1. Assura menu in the layout window**

![Assura menu in the layout window](01_assura_menu.png)

**2. Run DRC form**

![Run DRC form](02_run_drc_form.png)

**3. DRC run file**

![DRC run file](03_drc_run_file.png)

**4. DRC summary: 6970 rules checked**

![DRC summary: 6970 rules checked](04_drc_summary_6970_rules.png)

**5. DRC log: finished normally, error file has 0 lines**

![DRC log: finished normally, error file has 0 lines](05_drc_log_zero_errors.png)

---

[< Layout](../03_layout) | [All steps](../README.md) | [LVS (Assura) >](../05_lvs)
