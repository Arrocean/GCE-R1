# GCE-R1 CELL-01 Rev.A

This is GCE-R1's first transistor-level candidate cell and covers one ternary data line:

1. `TRIT_RX`: decodes `-3/0/+3 V` into binary `P/N`;
2. `TRIT_HOLD`: writes two cross-coupled BJT latches on the `CAP` pulse;
3. `TRIT_TX`: regenerates `-3/0/+3 V` when `OE=1`.

The complete 10-trit link consists of ten CELL-01 instances in parallel plus an independent binary `VALID/FULL/READY` control cell. The control cell will be designed separately as CELL-02 so that the analog data plane and handshake state machine are not mixed on the first-revision schematic.

## Status

**Rev.A candidate topology; not yet validated by simulation or physical testing.** Resistor values and operating points require revision after:

- DC operating points;
- exhaustive N/Z/P three-state transients;
- temperature sweeps;
- resistor-tolerance and transistor-beta Monte Carlo;
- replacement with models for the actual 2N3904/2N3906 batch;
- single-cell physical-board testing.

## Interface

| Signal | Meaning | Level |
|---|---|---|
| `VIN`, `VOUT` | Physical ternary data | `-3/0/+3 V` |
| `PDEC`, `NDEC` | Receiver decode | `0/5 V` |
| `PL`, `NL` | Stored dual-rail state | `0/5 V` |
| `CAP` | Active-high write pulse | `0/5 V` |
| `OE` | Active-high output enable | `0/5 V` |

Valid states: `PL/NL=00` is Z, `10` is P, `01` is N, and `11` is invalid.

## First-Round Acceptance Targets

| Test | Target |
|---|---|
| Input -3 V | `NDEC > 4.0 V`, `PDEC < 0.5 V` |
| Input 0 V | `NDEC < 0.5 V`, `PDEC < 0.5 V` |
| Input +3 V | `PDEC > 4.0 V`, `NDEC < 0.5 V` |
| Output P | `VOUT >= +2.6 V` |
| Output Z | `abs(VOUT) <= 0.25 V` |
| Output N | `VOUT <= -2.6 V` |
| Simultaneous P/N conduction fault | Must remain within safe device current/power |
| Hold | At least 1 second with `CAP=0` |

These are design targets, not measured results.

## Running

```bash
ngspice gce_r1_cell01_revA.cir
```

The netlist writes `gce_r1_cell01_revA_wave.csv`. Before using real devices, replace the models with vendor SPICE models for the purchased batch.
