# Synthesis and pre-layout STA

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapters 3–4 cover Yosys mapping and the ideal-clock timing baseline before physical design.

## Yosys and ABC synthesis

1. Read the nine Verilog files and the GPDK045 slow Liberty library, then elaborate aes_top.
2. Lower processes, flatten hierarchy, and optimize the FSM and combinational logic.
3. Map flops with dfflibmap and combinational logic with ABC.
4. Run check and stat, export the mapped netlist, and simulate with the functional cell model.

The archived run produced **17,179 cells**, including **395 flip-flops**, and reported zero structural problems. The report records an ABC target of 10,000 ps for the archived run. The [packaged configuration](../config/project.env) sets ABC_DELAY_PS=9000, so compare the run parameters before using a rerun to reproduce the historical counts.

[Yosys script](../synthesis/scripts/synth_gpdk045.ys) · [Synthesis log](../synthesis/logs/synthesis.log) · [Statistics](../synthesis/reports/stat.rpt) · [Structural check](../synthesis/reports/check.rpt) · [Mapped Verilog](../synthesis/netlist/aes_top_netlist.v) · [GLS results](VERIFICATION.md)

**RTL inputs to synthesis**

[![RTL inputs to synthesis](images/report-18.png)](images/report-18.png)

**Structural check, statistics and synthesis GLS**

[![Structural check, statistics and synthesis GLS](images/report-19.png)](images/report-19.png)

**Cell distribution, panel 1**

[![Cell distribution, panel 1](images/report-20.png)](images/report-20.png)

**Cell distribution, panel 2**

[![Cell distribution, panel 2](images/report-21.png)](images/report-21.png)

## MMMC views and constraints

The pre-layout run uses VIEW_SETUP with the slow library and VIEW_HOLD with the fast library. The clock is ideal, and the archive reports no SPEF or RC database at this stage.

| Constraint | Value |
| --- | --- |
| Clock period and edges | 10.000 ns, edges at 0 and 5 ns |
| Clock uncertainty / transition | 0.100 / 0.100 ns |
| Input / output delay | 2.000 / 2.000 ns |
| Output load | 0.050, in library units |
| Functional input driver | BUFX2/Y |
| Functional reset mode | rst_n = 1 |

[MMMC setup](../sta/mmmc/mmmc.tcl) · [Functional SDC](../constraints/aes_top.sdc) · [Reset SDC](../constraints/aes_top_reset.sdc) · [Timing coverage check](../sta/reports/check_timing.rpt)

**MMMC analysis views**

[![MMMC analysis views](images/report-22.png)](images/report-22.png)

**Clock and interface constraints, panel 1**

[![Clock and interface constraints, panel 1](images/report-23.png)](images/report-23.png)

**Clock and interface constraints, panel 2**

[![Clock and interface constraints, panel 2](images/report-24.png)](images/report-24.png)

## Baseline setup, hold, reset and DRV

| Check | Archived result |
| --- | --- |
| Setup WNS | +3.103 ns at 10 ns |
| Hold WNS | −0.034 ns on the reset synchronizer path |
| Design rule violations | 10,988 transition/capacitance violations |

The setup margin allowed physical implementation to continue. The synchronizer hold path and DRV counts were tracked for closure after placement and CTS. Separate recovery and removal reports record asynchronous reset timing checks.

[Setup](../sta/reports/setup.rpt) · [Hold](../sta/reports/hold.rpt) · [DRV](../sta/reports/drv.rpt) · [Reset recovery](../sta/reports/reset_recovery.rpt) · [Reset removal](../sta/reports/reset_removal.rpt) · [Stage-gate log](../sta/reports/sta_gate.log)

**Critical setup path**

[![Critical setup path](images/report-25.png)](images/report-25.png)

**Hold path between reset synchronizer flops**

[![Hold path between reset synchronizer flops](images/report-26.png)](images/report-26.png)

**Transition and capacitance violations**

[![Transition and capacitance violations](images/report-27.png)](images/report-27.png)

**Reset check and pre-STA stage gate**

[![Reset check and pre-STA stage gate](images/report-28.png)](images/report-28.png)
