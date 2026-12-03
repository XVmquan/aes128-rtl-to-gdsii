# RTL architecture and verification

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapters 1–2 cover the AES datapath, the individual testbenches and the top-level waveform.

## Datapath and round sequencing

AES maps the 128-bit block to a 4×4 byte state in column-major order. The core reuses one combinational round datapath and generates the next key from the current key and round index. In the final round, the ShiftRows output goes directly to AddRoundKey.

| Clock edge | Operation |
| --- | --- |
| C0 | Accept start in IDLE and latch plaintext and key |
| C1 | Initial AddRoundKey |
| C2–C10 | Rounds 1–9, updating state and key together |
| C11 | Round 10 bypasses MixColumns, latches ciphertext and asserts done |

The two reset-synchronizer flops clear asynchronously and release reset through the clock. The core state uses the synchronized reset. See the [top module](../rtl/aes_top.v), [controller](../rtl/controller.v) and [round datapath](../rtl/round.v).

**State byte mapping**

[![State byte mapping](images/report-03.png)](images/report-03.png)

**Iterative encryption datapath**

[![Iterative encryption datapath](images/architecture.png)](images/architecture.png)

**Round-key generation**

[![Round-key generation](images/report-05.png)](images/report-05.png)

**Normal and final round**

[![Normal and final round](images/report-06.png)](images/report-06.png)

## Unit test results

Each supplied testbench compares actual results with fixed expected values. The images are the original report evidence. The [local rerun log](results/local-functional-tests.log) records a later execution of the seven supplied unit tests.

| Block | Behavior checked | Source |
| --- | --- | --- |
| S-box | Byte substitution vectors | [Testbench](../tb/tb_sbox_basic.v) |
| AddRoundKey | 128-bit XOR | [Testbench](../tb/tb_addroundkey.v) |
| ShiftRows | Byte positions after row rotations | [Testbench](../tb/tb_shiftrows.v) |
| MixColumns | GF(2⁸) column transform | [Testbench](../tb/tb_mixcolumns.v) |
| SubBytes | Parallel state-byte substitution | [Testbench](../tb/tb_subbytes.v) |
| Key expansion | Round key derived from the previous key | [Testbench](../tb/tb_key_expansion.v) |
| AES round | Normal round output | [Testbench](../tb/tb_round.v) |

**S-box test**

[![S-box test](images/report-07.png)](images/report-07.png)

**AddRoundKey test**

[![AddRoundKey test](images/report-08.png)](images/report-08.png)

**ShiftRows test**

[![ShiftRows test](images/report-09.png)](images/report-09.png)

**MixColumns test**

[![MixColumns test](images/report-10.png)](images/report-10.png)

**SubBytes test**

[![SubBytes test](images/report-11.png)](images/report-11.png)

**Key expansion test**

[![Key expansion test](images/report-12.png)](images/report-12.png)

**AES round test**

[![AES round test](images/report-13.png)](images/report-13.png)

## Controller, known-answer test and regression

The archived controller test observes IDLE → INIT → ROUND → FINAL → DONE and the round index. The [top-level test](../tb/tb_aes_top.v) pulses start, waits for done, and checks the ciphertext before a timeout. The report also shows a nine-vector regression. The controller and nine-vector testbench files are absent from the ZIP, so their screenshots document the original runs. See the [verification record](VERIFICATION.md) for the runnable test suite.

| Value | Hex |
| --- | --- |
| Plaintext | 00112233445566778899aabbccddeeff |
| Key | 000102030405060708090a0b0c0d0e0f |
| State after initial AddRoundKey | 00102030405060708090a0b0c0d0e0f0 |
| State after round 1 | 89d810e8855ace682d1843d8cb128fe4 |
| Ciphertext | 69c4e0d86a7b0430d8cdb78070b4c55a |

In the waveform, compare round_state and next_round_key with the next cycle's state_reg and key_reg. In round 10, selected_state follows sr_out. Ciphertext is valid at done.

**Controller FSM test**

[![Controller FSM test](images/report-14.png)](images/report-14.png)

**AES top-level known-answer test**

[![AES top-level known-answer test](images/report-15.png)](images/report-15.png)

**Nine-vector regression in the source report**

[![Nine-vector regression in the source report](images/report-16.png)](images/report-16.png)

**Top-level waveform and internal signals**

[![Top-level waveform and internal signals](images/rtl-waveform.png)](images/rtl-waveform.png)
