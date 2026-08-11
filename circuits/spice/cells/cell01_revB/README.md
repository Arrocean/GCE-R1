# GCE-R1 CELL-01 Rev.B

CELL-01 Rev.B is a transistor-level candidate revision focused on the `TRIT_TX` output driver. Rev.A remains unchanged in `cell01_revA/` as the design history and must not be copied into a 10-trit link without passing Stage 1.

## Revision scope

Rev.B leaves `TRIT_RX` and `TRIT_HOLD` unchanged from Rev.A and replaces the output driver with:

- a `VN3`-referenced negative sink control;
- a `QNC` NPN control stage and `QNSRC` PNP level translator;
- a `VN3`-referenced `QND` sink, so its OFF state is defined relative to `-3 V`;
- a `PL`-controlled positive-driver inhibit transistor;
- an `NL`-controlled negative-driver inhibit transistor;
- a top-level `TRIT_STATE_ERROR` output for the illegal `PL=NL=1` state.

The Rev.B circuit is still a candidate topology. The resistor values, device models, switching margins, and power dissipation require SPICE and physical validation.

## Output truth table

| `PL` | `NL` | `OE` | Driver state | Expected `VOUT` |
|---:|---:|---:|---|---|
| 0 | 0 | 1 | disabled | Z / near 0 V |
| 1 | 0 | 1 | positive driver enabled | P / near +3 V |
| 0 | 1 | 1 | negative driver enabled | N / near -3 V |
| 1 | 1 | 1 | both drivers hard-inhibited | Z / near 0 V |
| any | any | 0 | output disabled | Z / near 0 V |

`PL=NL=1` must still assert `TRIT_STATE_ERROR`; the hardware inhibit makes the electrical output safe without hiding the logical error.

## `OE` and `VALID`

`OE` is a static channel enable and must not be wired directly to `VALID` or `O_FULL`. In normal operation, `OE=1` remains asserted for the channel. `VALID=O_FULL` only indicates whether the held data is meaningful. After a `φT` transfer clears `O_FULL`, the source holding data may remain electrically present and stable until the next `φX` write. This prevents a level-sensitive destination `CAP` window from observing a data transition caused by `VALID` falling during the same phase.

## Running the candidate testbench

With ngspice installed:

```bash
ngspice gce_r1_cell01_revB.cir
```

The testbench writes `gce_r1_cell01_revB_wave.csv` and prints the `.meas` results. No result is considered a pass until the measured values are checked against `tests/acceptance-checklist.md`.

## Status

`NOT VALIDATED`. The testbench is an acceptance fixture, not a test report. Before using purchased devices, replace the nominal models with vendor models for the actual 2N3904/2N3906 batch and repeat the DC, transient, tolerance, beta, temperature, supply, load, and fault-current sweeps.
