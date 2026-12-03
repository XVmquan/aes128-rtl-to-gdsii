# AES-128 Encryption Core: RTL to GDSII

Academic ASIC implementation of a 128-bit AES encryption core targeting a **10 ns clock (100 MHz)** on **GPDK045**. The project covers Verilog RTL, functional verification, Yosys synthesis, static timing analysis and Cadence Innovus physical design.

## Technical walkthrough

| Chapter | Browse on GitHub |
| --- | --- |
| [RTL and verification](docs/RTL-VERIFICATION.md) | Datapath diagrams, seven module test screenshots, controller and regression output, top-level waveform |
| [Synthesis and pre-layout STA](docs/SYNTHESIS-STA.md) | Yosys/ABC steps, mapped cell counts, constraints, setup/hold paths and DRV reports |
| [Physical design walkthrough](docs/PHYSICAL-DESIGN.md) | Innovus stages 00–13, including floorplan, power, CTS, routing, ECO and the final checks |
| [Timing reports and implementation notes](docs/TIMING-REPORTS.md) | Readable pre-CTS, CTS, post-CTS and final timing reports, with fixes documented during implementation |

[All 59 report figures](docs/images/index.md) · [Original report](docs/original/report.docx) · [Original presentation](docs/original/presentation.pptx)

![Routed AES-128 layout from the original project report](docs/images/routed-layout.png)

## Results

The timing and physical results below come from the archived project reports. They were not regenerated in Cadence during portfolio preparation.

| Metric | Result | Evidence |
| --- | ---: | --- |
| Target clock period | 10.000 ns | [Clock report](physical_design_gpdk045/reports/13_final_summary.rpt) |
| Mapped synthesis cells | 17,179 | [Synthesis statistics](synthesis/reports/stat.rpt) |
| Final setup WNS / TNS | +4.137 / 0.000 ns | [Setup summary](docs/results/final-setup-summary.txt) |
| Final hold WNS / TNS | +0.021 / 0.000 ns | [Hold summary](docs/results/final-hold-summary.txt) |
| Setup / hold violating paths | 0 / 0 | Summaries above |
| Max capacitance / transition / fanout violations | 0 / 0 / 0 | Setup summary above |
| Functional cell utilization | 56.953% | Setup summary above |
| Utilization including fillers | 98.727% | Setup summary above |
| Innovus DRC violations | 0 | [DRC report](physical_design_gpdk045/reports/12_final/drc_after_tie.rpt) |
| Connectivity violations / warnings | 0 / 0 | [Connectivity report](physical_design_gpdk045/reports/12_final/connectivity_after_tie.rpt) |

Functional verification was rerun on **3 December 2026** using Icarus Verilog 11.0: **7 module testbenches, the RTL top-level test, synthesis-netlist simulation and post-route-netlist simulation passed**. All three top-level checks use the same known-answer vector. See [verification details](docs/VERIFICATION.md) for the exact scope and log.

## Architecture

The core reuses a combinational round datapath across ten encryption rounds. It expands the key one round at a time; the final round bypasses MixColumns.

```mermaid
flowchart LR
    P[Plaintext and key] --> R[State and key registers]
    R --> A[Initial AddRoundKey]
    A --> R
    R --> S[SubBytes]
    S --> H[ShiftRows]
    H --> M[MixColumns or final-round bypass]
    M --> K[AddRoundKey]
    E[Key expansion] --> K
    R --> E
    K --> R
    K --> O[Ciphertext]
    C[Controller: start, busy, done] --> R
```

`aes_top` accepts a 128-bit plaintext and key. A `start` request is accepted in the idle state; `busy` indicates processing and `done` marks completion. Allow the reset synchronizer and synchronous core reset to settle before starting, as demonstrated in [the testbench](tb/tb_aes_top.v).

## Run the RTL tests

Use Linux or WSL with Bash and Icarus Verilog (`iverilog` and `vvp`) on `PATH`. RTL simulation does not require Cadence or the PDK.

```bash
mkdir -p sim reports
bash scripts/run_unit_tests.sh
bash -o pipefail run_sim.sh
```

The top-level test checks this known-answer vector:

```text
Plaintext : 00112233445566778899aabbccddeeff
Key       : 000102030405060708090a0b0c0d0e0f
Ciphertext: 69c4e0d86a7b0430d8cdb78070b4c55a
```

The GitHub Actions workflow repeats these tests and the two functional netlist checks on pushes and pull requests. See [Actions](https://github.com/XVmquan/aes128-rtl-to-gdsii/actions) for hosted run results.

## Synthesis, STA and physical design

The preserved scripts describe the original environment. Running the full flow requires Yosys, a configured Cadence Innovus installation and the GPDK045 technology files used by the project. Machine-specific paths in `config/project.env` and tool launchers must be adapted locally. The existing configuration assigns `GPDK045_DIR` directly, so exporting that variable beforehand does not override it.

```bash
# After adapting local tool and PDK paths:
chmod +x run_sim.sh scripts/*.sh physical_design_gpdk045/*.sh
bash scripts/run_synthesis_gpdk045.sh
bash scripts/check_synth_gate.sh
bash scripts/run_gls.sh
bash scripts/run_prelayout_sta.sh
bash scripts/check_sta_gate.sh
```

The original license launcher is workstation-specific and excluded from this distribution. The Innovus launchers source the ignored file `scripts/setup_cadence_license.sh`; create that file locally to load your site's licensed Cadence environment before using them. See [the physical-design flow](physical_design_gpdk045/README.md) for stages 00 through 13. The Cadence flow has not been rerun for this package.

## Repository contents

| Path | Contents |
| --- | --- |
| `rtl/`, `tb/` | Original design and available testbenches |
| `constraints/`, `config/` | Timing constraints and original environment configuration |
| `synthesis/` | Yosys scripts, mapped netlist and archived reports |
| `sta/` | Pre-layout MMMC analysis scripts and reports |
| `physical_design_gpdk045/` | Innovus stage scripts, reports and post-route netlist |
| `library/verilog/` | Supplied functional standard-cell model |
| `docs/images/`, `docs/results/` | Selected report figures and readable timing summaries |
| `docs/original/` | Original team report and presentation |

## Available artifacts and limitations

- The synthesis and post-route Verilog netlists are included.
- **GDS, DEF and SPEF payloads are absent from the supplied ZIP.** It contains Git LFS pointers for these three files. The pointer records are preserved in [the source manifest](docs/source-manifest.json), rather than presented as usable layout files. See [artifact recovery](docs/ARTIFACTS.md).
- The report describes additional controller and nine-vector regression tests whose source files are absent from the ZIP. The runnable test suite here is limited to the files actually supplied.
- Functional gate-level simulation does not check SDF delays. Timing-annotated simulation was not established by the supplied package.
- GPDK045 is an educational/sample technology. The original flow notes missing signoff extraction and stream-out mapping resources. Innovus DRC and connectivity results do not establish foundry DRC/LVS signoff or tapeout readiness.

## References and attribution

- [NIST FIPS 197: Advanced Encryption Standard](https://doi.org/10.6028/NIST.FIPS.197-upd1).
- [Original project report](docs/original/report.docx) and [presentation](docs/original/presentation.pptx).
- [Credits, source provenance and licensing status](docs/PROVENANCE.md).
