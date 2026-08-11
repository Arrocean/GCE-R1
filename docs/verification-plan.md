# Hardware Verification Plan

## Stages

| Stage | Device under test | Pass condition |
|---|---|---|
| 0 | Schematic and netlist review | Interfaces, ground, power, and component designators are unambiguous |
| 1A | CELL-01 Rev.B `TRIT_TX` | VN3-referenced negative sink, OE disable, P/N hard inhibit, and safe illegal-state output meet the targets |
| 1B | CELL-01 Rev.B full RX/HOLD/TX | N/Z/P levels, P/N state error, and 1-second hold meet the targets |
| 1C | CELL-01 Rev.B electrical sweeps | Temperature, beta, resistor, supply, load, and fault-current sweeps pass |
| 2A | `FULL1` binary latch | Set, clear, reset, and non-overlap phase behavior are demonstrated |
| 2B | CELL-02 control cell | `VALID/READY` neither loses nor duplicates tokens during blocking, recovery, reset, or stepping |
| 3 | 10-trit channel | Full N/Z/P, alternating, random, and long-blocking sequences remain stable |
| 4 | Single-trit full adder | All 27 input truth-table cases are correct and tolerance windows do not overlap |
| 5 | CTN0/CTN1/CTN2 standard nodes | Function, output backpressure, and error freeze are correct |
| 6 | ASN-C 3x3 prototype | `READ/WRITE/ROW_NEG`, same-address `ROW_NEG`, and response backpressure are correct |
| 7 | 9x9 ASN-C and backplane | Addressing, storage retention, two-phase skew, and long-line loading pass |
| 8 | First complete-machine program | `IN0 + IN1 -> ADD -> NEG -> FORK2 -> OUT/HALT` completes and freezes |

## Minimum SPICE Coverage

CELL-01 Rev.B and the full adder must cover DC operating points, N/Z/P transients, actual device models, temperatures `-10/25/60 C`, resistor tolerances, beta variation, `+-5%` supply variation, load variation, and worst-case switching. All waveforms and `.meas` results belong in `verification/`; untested items must not be marked `PASS`.

## Exit Conditions

If a single-trit link loses a token, a holding drifts, full-adder threshold windows overlap, `φT/φX` overlap, an ASN `READ` corrupts storage, or the estimated BOM exceeds 6000, stop expanding toward the complete machine and return to the standard-cell stage.
