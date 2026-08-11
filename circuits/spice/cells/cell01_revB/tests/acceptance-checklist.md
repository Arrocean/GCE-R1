# CELL-01 Rev.B Acceptance Checklist

The measurements are emitted by `gce_r1_cell01_revB.cir`. They are targets, not recorded results.

## Direct `TRIT_TX_RB` checks

| Measurement | Condition | Target |
|---|---|---|
| `VTX_Z_VALID` | `PL=0`, `NL=0`, `OE=1` | `abs(VOUT_TX) <= 0.25 V` |
| `VTX_P` | `PL=1`, `NL=0`, `OE=1` | `VOUT_TX >= +2.6 V` |
| `VTX_N` | `PL=0`, `NL=1`, `OE=1` | `VOUT_TX <= -2.6 V` |
| `VTX_ILLEGAL` | `PL=1`, `NL=1`, `OE=1` | `abs(VOUT_TX) <= 0.25 V` |
| `VTX_ERROR` | `PL=1`, `NL=1` | `TRIT_STATE_ERROR_TX >= 4.0 V` |
| `IPOS_ILLEGAL`, `INEG_ILLEGAL` | `PL=1`, `NL=1`, `OE=1` | Both remain within the selected device, resistor, and PCB safe-current limits |
| `VTX_Z_IDLE` | `PL=0`, `NL=0`, `OE=1` | `abs(VOUT_TX) <= 0.25 V` |
| `VTX_OE_OFF` | `PL=1`, `NL=0`, `OE=0` | `abs(VOUT_TX) <= 0.25 V` |
| `VTX_P_REENABLED` | `PL=1`, `NL=0`, `OE=1` after disable | `VOUT_TX >= +2.6 V` |

The illegal-state measurement is the critical Rev.B safety check: both rail drivers must be disabled while the error output remains asserted.

## Full CELL-01 checks

| Measurement | Condition | Target |
|---|---|---|
| `VFULL_Z1` | RX/HOLD captures Z | `abs(VOUT_FULL) <= 0.25 V` |
| `VFULL_P` | RX/HOLD captures P | `VOUT_FULL >= +2.6 V` |
| `VFULL_Z2` | RX/HOLD captures Z after P | `abs(VOUT_FULL) <= 0.25 V` |
| `VFULL_N` | RX/HOLD captures N | `VOUT_FULL <= -2.6 V` |
| `VFULL_Z3` | RX/HOLD captures Z after N | `abs(VOUT_FULL) <= 0.25 V` |

## Required sweeps before Stage 1 sign-off

- N/Z/P input transient enumeration;
- DC operating points for every valid output and the illegal P/N state;
- `-10/25/60 °C` temperature sweep;
- resistor tolerance and transistor-beta Monte Carlo;
- `+5 V`, `+3 V`, and `-3 V` supply variation of `+-5%`;
- output load variation and the simultaneous P/N fault-current measurement;
- at least one second of `CAP=0` hold time;
- vendor models for the actual 2N3904/2N3906 purchase batch;
- physical single-cell board validation.
