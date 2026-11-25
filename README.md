<!---

This repository contains a Tiny Tapeout Verilog design: an 8-bit programmable countdown timer.

-->

# 8-bit Digital Countdown Timer

[![GDS](../../workflows/gds/badge.svg)](../../actions/workflows/gds.yaml)
[![Docs](../../workflows/docs/badge.svg)](../../actions/workflows/docs.yaml)
[![Test](../../workflows/test/badge.svg)](../../actions/workflows/test.yaml)
[![FPGA](../../workflows/fpga/badge.svg)](../../actions/workflows/fpga.yaml)

A programmable 8-bit countdown timer designed for Tiny Tapeout. It loads a preset value from the dedicated inputs, runs a down-counter, and asserts a completion flag when the count reaches zero.

- **Author:** engIke
- **Language:** Verilog
- **Clock:** 50 MHz
- **Size:** 1 × 1 Tiny Tapeout tile
- **License:** Apache-2.0

## How it works

The design exposes the following operations:

1. Put an 8-bit preset value on `ui_in[7:0]`.
2. Assert `load` on `uio_in[0]` for one clock cycle to copy the preset into the counter.
3. Assert `run` on `uio_in[1]` to start counting.
4. Read the current count from `uo_out[7:0]`.
5. When the counter reaches zero, `done` is asserted on `uio_out[2]`.

An internal prescaler generates countdown ticks. The RTL uses `DIV = 10` to make the timer easy to observe in simulation. It can be changed to a larger value for slower real-hardware operation, such as `50000` for an approximate 1 kHz tick at 50 MHz.

## Pinout

### Dedicated inputs

| Pin | Name | Description |
|---|---|---|
| `ui[0]` | `preset[0]` | Preset bit 0 |
| `ui[1]` | `preset[1]` | Preset bit 1 |
| `ui[2]` | `preset[2]` | Preset bit 2 |
| `ui[3]` | `preset[3]` | Preset bit 3 |
| `ui[4]` | `preset[4]` | Preset bit 4 |
| `ui[5]` | `preset[5]` | Preset bit 5 |
| `ui[6]` | `preset[6]` | Preset bit 6 |
| `ui[7]` | `preset[7]` | Preset bit 7 |

### Dedicated outputs

| Pin | Name | Description |
|---|---|---|
| `uo[0]`–`uo[7]` | `count[0]`–`count[7]` | Current countdown value |

### Bidirectional pins

| Pin | Name | Direction | Description |
|---|---|---|---|
| `uio[0]` | `load` | Input | Load `ui_in` into the counter |
| `uio[1]` | `run` | Input | Enable counting |
| `uio[2]` | `done` | Output | High when the count reaches zero |

All other bidirectional pins are unused.

## Test procedure

1. Hold `rst_n` low and verify that the count is zero and `done` is high.
2. Place a preset such as `5` on `ui_in`.
3. Assert `load` (`uio[0] = 1`) for one clock cycle.
4. Set `load = 0` and assert `run` (`uio[1] = 1`).
5. Observe `uo_out` count down.
6. Verify that `uo_out` becomes zero and `done` on `uio[2]` becomes high.

Deasserting `run` pauses the counter and preserves the current count.

## RTL simulation

The cocotb testbench is in [`test/test.py`](test/test.py). Run the RTL simulation from the `test` directory:

```sh
cd test
make -B
```

The test loads `5`, enables the timer, waits for 60 clock cycles, and checks that the counter reaches zero and raises `done`.

To view waveforms:

```sh
gtkwave tb.fst tb.gtkw
```

## Repository layout

- [`src/project.v`](src/project.v) — timer RTL
- [`test/`](test/) — cocotb testbench and simulation configuration
- [`docs/info.md`](docs/info.md) — Tiny Tapeout project datasheet
- [`info.yaml`](info.yaml) — Tiny Tapeout project metadata

## Tiny Tapeout

This project uses the [Tiny Tapeout Verilog template](https://github.com/TinyTapeout/ttsky-verilog-template). Learn more at [tinytapeout.com](https://tinytapeout.com).
