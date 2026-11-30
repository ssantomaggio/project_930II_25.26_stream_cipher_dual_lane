# Dual-Lane AES Substitution Stream Cipher

SystemVerilog implementation of a dual-lane stream cipher, developed by **Stefano Santomaggio** and **Claudio Cingillo** for the **Hardware and Embedded Security** course, Master's Degree in Cybersecurity, **University of Pisa**, academic year **2025/2026**.

The project compares a single-cycle core with a two-stage pipelined core. It includes a Python reference model, self-checking SystemVerilog testbenches, reproducible test vectors, Quartus project files and the [final report](relazione_finale.pdf).

## Design

Each accepted transfer carries up to two bytes. An 8-bit counter is initialized with the message key, and the two lanes generate their keystream in parallel:

```text
Lane 0: out[7:0]  = in[7:0]  XOR AES_SBOX[counter]
Lane 1: out[15:8] = in[15:8] XOR AES_INV_SBOX[(counter + 1) mod 256]
```

The counter advances by the number of accepted bytes. Both cores support ready/valid flow control, output backpressure, an odd-length final transfer, asynchronous active-low reset and protocol-error reporting. Encryption and decryption use the same XOR operation and key.

This is an educational design using the AES substitution tables, not an implementation of the AES block cipher or a cipher intended for protecting real data.

## Repository contents

| Path | Contents |
| --- | --- |
| `db/` | Single-cycle and pipelined RTL cores, AES substitution tables and timing-measurement wrappers |
| `tb/` | Self-checking stream, substitution-table and protocol/reset testbenches |
| `model/` | Python reference model, tests and deterministic test-vector generator |
| `modelsim/` | ModelSim project-generation scripts and shared test vectors |
| `quartus/` | Quartus project files, build scripts, timing constraints and virtual-pin assignments |
| `relazione_finale.pdf` | Design, verification and FPGA implementation report |

## Run the tests

Requirements: **Python 3**, **Icarus Verilog** (`iverilog` and `vvp`). The Python model uses only the standard library. Run these commands from the repository root:

```sh
python3 model/test_reference_model.py
python3 model/generate_test_vectors.py
mkdir -p build

for top in tb_aes_substitution_tables \
           tb_stream_cipher_dual_lane_single_cycle \
           tb_stream_cipher_dual_lane \
           tb_stream_cipher_protocol
do
  iverilog -g2012 -s "$top" -o "build/$top" db/*.sv "tb/$top.sv" || exit 1
  (cd modelsim && vvp "../build/$top") || exit 1
done
```

The vector generator produces **932 transfers across 84 messages**. Both stream testbenches compare the RTL outputs with the reference model while applying randomized output backpressure. The substitution-table test checks known values and the inverse property over all 256 inputs. The included directed protocol/reset testbench instantiates the single-cycle core.

Icarus Verilog may report that `unique` case qualities are ignored; the simulations still check the functional results.

### ModelSim

With ModelSim available on the command line, run `python3 build.py` from `modelsim/` to generate the project, then compile and simulate the desired top-level testbench. Run stream simulations from `modelsim/` so the relative path `tv/test_vectors.tv` resolves correctly.

## FPGA implementation

Target device: **Intel Cyclone V 5CGXFC9D6F27C7**. From `quartus/`, run `python3 build.py` and select one of these top-level modules:

| Top-level module | Purpose |
| --- | --- |
| `stream_cipher_dual_lane_single_cycle` | Single-cycle core resource measurement |
| `stream_cipher_dual_lane` | Pipelined core resource measurement |
| `wrapper_single_cycle` | Single-cycle timing measurement |
| `wrapper_pipeline` | Pipelined timing measurement |

Open the generated project in Quartus Prime and run compilation. The checked-in `proj_wrapper_pipeline.qpf` also opens the existing pipeline-wrapper configuration. The wrappers add interface registers for timing characterization; functional streaming tests instantiate the cores directly.

The final report records these results. Frequencies characterize the fitted measurement wrappers; resource counts characterize the cores.

| Metric | Single-cycle | Pipelined |
| --- | ---: | ---: |
| ALMs used in final placement | 103 | 48 |
| Logic registers after fitting | 31 | 54 |
| M10K blocks | 0 | 2 |
| Reported maximum clock frequency | 146.43 MHz | 143.14 MHz |
| Ideal steady-state throughput | 2342.88 Mbit/s | 2290.24 Mbit/s |

The pipeline reduces ALM use by mapping the substitution tables to M10K memories, while adding one cycle of latency. In the reported builds it has a slightly lower maximum frequency. See the report for timing assumptions, message-level latency and the full comparison.

## Authors

- **Stefano Santomaggio** — [ssantomaggio](https://github.com/ssantomaggio)
- **Claudio Cingillo** - [claudiocingillo] (https://github.com/Flyon321)
