# Physical design walkthrough

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapters 5–7 cover each stage of the Cadence Innovus flow and the final gate-level simulation. The stage links open the archived reports and the Tcl that produced them.

## 00–01 · Initialization, floorplan and pins

Load the mapped netlist, LEF, MMMC views and power-net names. Create a 315.40 × 313.88 µm die and a 275.40 × 273.60 µm core. The floorplan has 160 rows and 389 ports. Pin assignment groups related buses to reduce crossings.

[00_init_design.tcl](../physical_design_gpdk045/scripts/00_init_design.tcl) · [01_floorplan_pins.tcl](../physical_design_gpdk045/scripts/01_floorplan_pins.tcl) · [00_init_analysis_views.rpt](../physical_design_gpdk045/reports/00_init_analysis_views.rpt) · [00_init_clocks.rpt](../physical_design_gpdk045/reports/00_init_clocks.rpt) · [01_floorplan_geometry.rpt](../physical_design_gpdk045/reports/01_floorplan_geometry.rpt) · [01_floorplan_check.rpt](../physical_design_gpdk045/reports/01_floorplan_check.rpt)

**Implementation flow**

[![Implementation flow](images/report-29.png)](images/report-29.png)

**Die and core dimensions**

[![Die and core dimensions](images/report-30.png)](images/report-30.png)

**Floorplan and pin placement**

[![Floorplan and pin placement](images/floorplan.png)](images/floorplan.png)

## 02–03 · Power planning and physical cells

Global connections assign VDD and VSS to standard-cell pins. Rings feed stripes and row rails. Stage 03 checked physical-only masters and skipped tap/endcap insertion because compatible masters were unavailable in the supplied LEF.

[02_power_planning.tcl](../physical_design_gpdk045/scripts/02_power_planning.tcl) · [03_endcap_tap.tcl](../physical_design_gpdk045/scripts/03_endcap_tap.tcl) · [02_power_summary.rpt](../physical_design_gpdk045/reports/02_power_summary.rpt) · [03_physical_cells.rpt](../physical_design_gpdk045/reports/03_physical_cells.rpt)

**Power ring and stripes**

[![Power ring and stripes](images/report-32.png)](images/report-32.png)

**Power grid and row rails**

[![Power grid and row rails](images/report-33.png)](images/report-33.png)

## 04–05 · Placement and pre-CTS

Global placement and legalization placed 17,179 cells. The pre-CTS optimization report records 18,395 placed instances, zero unplaced and about 56.9% core utilization. Buffering and sizing address timing and transition before clock synthesis.

[04_place.tcl](../physical_design_gpdk045/scripts/04_place.tcl) · [05_prects.tcl](../physical_design_gpdk045/scripts/05_prects.tcl) · [04_place_check.rpt](../physical_design_gpdk045/reports/04_place_check.rpt) · [constraints.rpt](../physical_design_gpdk045/reports/05_prects/constraints.rpt) · [utilization.rpt](../physical_design_gpdk045/reports/05_prects/utilization.rpt)

**Placed core**

[![Placed core](images/placement.png)](images/placement.png)

**Standard-cell rows and rails**

[![Standard-cell rows and rails](images/report-35.png)](images/report-35.png)

**Pre-CTS timing, panel 1**

[![Pre-CTS timing, panel 1](images/report-36.png)](images/report-36.png)

**Pre-CTS timing, panel 2**

[![Pre-CTS timing, panel 2](images/report-37.png)](images/report-37.png)

**Placement and utilization**

[![Placement and utilization](images/report-38.png)](images/report-38.png)

## 06 · Clock tree synthesis

CCOpt counted 395 constrained sinks and seven clock buffers. The report shows roughly 35 ps of skew and slow-view insertion delay of 0.106–0.141 ns. With propagated clock, setup slack was +5.174 ns and the synchronizer hold path remained at −0.036 ns.

[06_cts.tcl](../physical_design_gpdk045/scripts/06_cts.tcl) · [clock_tree.rpt](../physical_design_gpdk045/reports/06_cts/clock_tree.rpt) · [skew_groups.rpt](../physical_design_gpdk045/reports/06_cts/skew_groups.rpt)

**Clock DAG**

[![Clock DAG](images/report-39.png)](images/report-39.png)

**Skew groups**

[![Skew groups](images/report-40.png)](images/report-40.png)

**Insertion delay**

[![Insertion delay](images/report-41.png)](images/report-41.png)

**Setup at CTS, layout**

[![Setup at CTS, layout](images/report-42.png)](images/report-42.png)

**Setup at CTS, path**

[![Setup at CTS, path](images/report-43.png)](images/report-43.png)

**Hold at CTS, layout**

[![Hold at CTS, layout](images/report-44.png)](images/report-44.png)

**Hold at CTS, path**

[![Hold at CTS, path](images/report-45.png)](images/report-45.png)

## 07 · Post-CTS setup and hold

A DLY1X1 on the short synchronizer path added about 53 ps of data delay. Its hold slack moved from −0.036 ns to +0.017 ns. The reported setup path held at +5.176 ns.

[07_postcts.tcl](../physical_design_gpdk045/scripts/07_postcts.tcl) · [check_place.rpt](../physical_design_gpdk045/reports/07_postcts/check_place.rpt)

**Post-CTS setup, layout**

[![Post-CTS setup, layout](images/report-46.png)](images/report-46.png)

**Post-CTS setup, path**

[![Post-CTS setup, path](images/report-47.png)](images/report-47.png)

**Post-CTS hold, layout**

[![Post-CTS hold, layout](images/report-48.png)](images/report-48.png)

**Post-CTS hold, path**

[![Post-CTS hold, path](images/report-49.png)](images/report-49.png)

## 08–09 · Routing and post-route optimization

The signal router used M1–M7 and reported 426,479 µm of wire and 164,726 vias. Post-route analysis enabled OCV with common-path pessimism removal. After optimization, the intermediate reports show roughly +5.342 ns setup slack and +0.023 ns hold slack.

[08_route.tcl](../physical_design_gpdk045/scripts/08_route.tcl) · [09_postroute.tcl](../physical_design_gpdk045/scripts/09_postroute.tcl) · [constraints.rpt](../physical_design_gpdk045/reports/09_postroute/constraints.rpt) · [09_postroute_drc.rpt](../physical_design_gpdk045/reports/09_postroute_drc.rpt) · [09_postroute_connectivity.rpt](../physical_design_gpdk045/reports/09_postroute_connectivity.rpt)

**Routed signals and power grid**

[![Routed signals and power grid](images/routed-layout.png)](images/routed-layout.png)

**Post-route setup and DRV**

[![Post-route setup and DRV](images/report-51.png)](images/report-51.png)

**Post-route hold**

[![Post-route hold](images/report-52.png)](images/report-52.png)

## 10–11 · Tie cells, fillers and verification

Tie cells drive constants such as the reset synchronizer input. Fillers preserve row continuity and bring reported utilization to about 98.73%. Stage 11 runs wire checks, DRC and connectivity before the final timing and ECO stage.

[10_filler.tcl](../physical_design_gpdk045/scripts/10_filler.tcl) · [11_drc_connectivity.tcl](../physical_design_gpdk045/scripts/11_drc_connectivity.tcl) · [10_filler_cells.rpt](../physical_design_gpdk045/reports/10_filler_cells.rpt) · [10_check_place.rpt](../physical_design_gpdk045/reports/10_check_place.rpt) · [11_verify_drc.rpt](../physical_design_gpdk045/reports/11_verify_drc.rpt) · [11_verify_connectivity.rpt](../physical_design_gpdk045/reports/11_verify_connectivity.rpt)

**Placement report after filler insertion**

[![Placement report after filler insertion](images/report-53.png)](images/report-53.png)

**DRC run**

[![DRC run](images/report-54.png)](images/report-54.png)

**Connectivity run**

[![Connectivity run](images/report-55.png)](images/report-55.png)

## 12–13 · Final timing, ECO and exports

Stage 12 upsized two NAND drivers to clear the remaining transition violations and rechecked routing, RC and timing. Final setup WNS is **+4.137 ns**, hold WNS is **+0.021 ns**, and TNS is **0 ns** in both views. This timing result uses the educational Innovus flow's internal RC model.

[Final setup summary](results/final-setup-summary.txt) · [Final hold summary](results/final-hold-summary.txt) · [Final DRC](../physical_design_gpdk045/reports/12_final/drc_after_tie.rpt) · [Final connectivity](../physical_design_gpdk045/reports/12_final/connectivity_after_tie.rpt)

The final export screenshot records the original run. The repo includes the [final SDC](../physical_design_gpdk045/results/sdc/aes_top_final_10ns.sdc) and the [post-route netlist](../physical_design_gpdk045/results/netlist/aes_top_postroute_10ns.v). The [DEF, GDS and SPEF payloads](ARTIFACTS.md) require the original LFS objects.

[12_final_timing.tcl](../physical_design_gpdk045/scripts/12_final_timing.tcl) · [13_export.tcl](../physical_design_gpdk045/scripts/13_export.tcl) · [setup_paths.rpt](../physical_design_gpdk045/reports/12_final/setup_paths.rpt) · [hold_paths.rpt](../physical_design_gpdk045/reports/12_final/hold_paths.rpt) · [final_drv_after_eco.rpt](../physical_design_gpdk045/reports/12_final/final_drv_after_eco.rpt) · [13_final_summary.rpt](../physical_design_gpdk045/reports/13_final_summary.rpt)

**Final setup summary**

[![Final setup summary](images/final-setup.png)](images/final-setup.png)

**Final hold summary**

[![Final hold summary](images/final-hold.png)](images/final-hold.png)

**Connectivity after final ECO**

[![Connectivity after final ECO](images/final-connectivity.png)](images/final-connectivity.png)

**Original export inventory**

[![Original export inventory](images/report-59.png)](images/report-59.png)

**Setup and hold across implementation stages**

[![Setup and hold across implementation stages](images/report-60.png)](images/report-60.png)

## Post-route functional simulation

The source report used the post-route netlist and functional GPDK045 cell model. Its GTKWave view shows the final ciphertext for the known-answer vector. The same vector passed the [later netlist simulation and CI checks](VERIFICATION.md). These checks use functional cell models without SDF timing annotation.

**Post-route functional GLS in GTKWave**

[![Post-route functional GLS in GTKWave](images/report-61.png)](images/report-61.png)
