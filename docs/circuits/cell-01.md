# CELL-01 Rev.A

CELL-01 covers one ternary data line: `TRIT_RX` decodes `VIN` into P/N, `TRIT_HOLD` writes two cross-coupled binary latches on the `CAP` pulse, and `TRIT_TX` drives `-3/0/+3 V` when `OE=1`.

Design sources are archived in `circuits/spice/cells/cell01_revA/`. The current netlist uses generic NPN/PNP candidate models and provisional resistor values; it must complete DC, N/Z/P transient, temperature, resistor-tolerance, beta Monte Carlo, and physical tests before entering the 10-trit replication stage.

CELL-02 handles binary `VALID/FULL/READY` separately; the handshake state machine is not mixed into the first-revision CELL-01 analog data plane.
