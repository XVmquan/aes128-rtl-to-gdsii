# Timing reports and implementation notes

[Repository home](../README.md) · [Physical design walkthrough](PHYSICAL-DESIGN.md)

## Archived summaries

The values below use the **all** column in the supplied Innovus timeDesign summaries. The intermediate text files are decompressed copies of the corresponding reports in the archive. The physical design walkthrough also quotes individual path reports captured in the original DOCX. Those snapshots differ slightly from some of these summary values, so compare results within the same reporting point and analysis settings.

| Stage | Setup WNS / TNS (ns) | Hold WNS / TNS (ns) |
| --- | --- | --- |
| Pre-CTS | [+5.034 / 0.000](results/pre-cts-setup.txt) | — |
| Immediately after CTS | [+5.036 / 0.000](results/cts-setup.txt) | [−0.034 / −0.034](results/cts-hold.txt) |
| Post-CTS optimization | [+5.026 / 0.000](results/post-cts-setup.txt) | [+0.018 / 0.000](results/post-cts-hold.txt) |
| Final post-route | [+4.137 / 0.000](results/final-setup-summary.txt) | [+0.021 / 0.000](results/final-hold-summary.txt) |

WNS is the minimum slack among the paths in the report. TNS accumulates negative slack. The table shows the short hold path from the CTS snapshot clearing after post-CTS optimization.

## Design issues traced through the flow

| Issue from the report | Diagnosis and fix |
| --- | --- |
| MMMC setup failed from a temporary path | Resolve file paths through the environment rather than depending on the current working directory. [MMMC Tcl](../sta/mmmc/mmmc.tcl) |
| CTS extraction was already defined | Sourcing the stage twice in one session reused the active extraction setup. Use the stage checkpoint and guard the initialization on reruns. [CTS Tcl](../physical_design_gpdk045/scripts/06_cts.tcl) |
| NanoRoute rejected a layer constraint | The flow required numeric routing layer indices, and a bottom layer of 2 conflicted with existing M1 wires. Permit M1 for standard-cell pin access and existing wires. [Physical design config](../physical_design_gpdk045/config.tcl) |
| Reset synchronizer had a floating constant input | Drive the constant through a TIEHI cell, legalize placement and route the net. [Tie/filler Tcl](../physical_design_gpdk045/scripts/10_filler.tcl) |
| Two transition violations remained after routing | Upsize NAND4BBXL and NAND3BXL drivers to their X1 variants, then reroute and recheck timing and connectivity. [Final timing and ECO Tcl](../physical_design_gpdk045/scripts/12_final_timing.tcl) |
