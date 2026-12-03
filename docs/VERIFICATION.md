# Verification record

## Local functional rerun — 3 December 2026

Environment: Ubuntu 22.04 under WSL, Icarus Verilog 11.0. The simulator was unpacked into a temporary workspace tool directory; no Cadence tool or technology-library synthesis run was performed.

| Check | Result | Scope |
| --- | --- | --- |
| `tb_addroundkey` | PASS | Supplied module vectors |
| `tb_shiftrows` | PASS | Supplied module vectors |
| `tb_mixcolumns` | PASS | Supplied module vectors |
| `tb_key_expansion` | PASS | Supplied module vectors |
| `tb_subbytes` | PASS | Supplied module vectors |
| `tb_round` | PASS | Supplied normal-round vector |
| `tb_sbox_basic` | PASS | Supplied basic S-box vectors |
| RTL `tb_aes_top` | PASS | One known-answer plaintext/key pair |
| Supplied synthesis netlist + functional cell model | PASS | Same top-level vector |
| Supplied post-route netlist + functional cell model | PASS | Same top-level vector |

[Captured output](results/local-functional-tests.log).

The module and RTL tests were run with the repository's original commands:

```bash
bash scripts/run_unit_tests.sh
bash -o pipefail run_sim.sh
```

The two functional netlist checks used:

```bash
iverilog -g2012 -s tb_aes_top -o sim/synthesis-gls.vvp \
  library/verilog/gpdk045_cells_func.v \
  synthesis/netlist/aes_top_netlist.v tb/tb_aes_top.v
vvp sim/synthesis-gls.vvp

iverilog -g2012 -s tb_aes_top -o sim/postroute-gls.vvp \
  library/verilog/gpdk045_cells_func.v \
  physical_design_gpdk045/results/netlist/aes_top_postroute_10ns.v \
  tb/tb_aes_top.v
vvp sim/postroute-gls.vvp
```

These netlist checks use **functional cell models without SDF annotation**. They confirm the known-answer behavior of the supplied netlists for this vector, not their timing behavior or a complete equivalence proof.

## Archived results

- Final post-route setup WNS +4.137 ns and TNS 0.000 ns.
- Final post-route hold WNS +0.021 ns and TNS 0.000 ns.
- Max capacitance, transition and fanout violations: zero in the final setup summary.
- Innovus DRC: zero violations in `drc_after_tie.rpt`.
- Connectivity: zero violations and warnings in `connectivity_after_tie.rpt`.

These values were checked against the supplied report files. The readable setup/hold summaries in `results/` are byte-for-byte decompressions of their original `.gz` reports. This packaging did not rerun synthesis, STA, extraction, routing or physical verification.

## Coverage boundaries

The original report describes more tests than the ZIP provides. The archive does not include `tb_controller.v`, `tb_aes_top_tv.v` or the associated regression-vector generation inputs. Those results remain historical report claims; they are not included in the rerun count above. The existing reset-sync log is also an archived result, not a new reset-focused test.

The workflow at `.github/workflows/rtl-tests.yml` repeats these checks in the standalone GitHub repository. Its simulation commands were exercised locally. See [GitHub Actions](https://github.com/XVmquan/aes128-rtl-to-gdsii/actions) for current hosted results; the local log above records the WSL run.
