# CELL-01 Rev.A and Rev.B

CELL-01 covers one ternary data line: `TRIT_RX` decodes `VIN` into P/N, `TRIT_HOLD` writes two cross-coupled binary latches on the `CAP` pulse, and `TRIT_TX` drives `-3/0/+3 V` when `OE=1`.

Rev.A design sources are archived in `circuits/spice/cells/cell01_revA/` as history. Rev.B sources are archived in `circuits/spice/cells/cell01_revB/` and revise only `TRIT_TX`: the negative sink is referenced to `VN3`, and positive/negative driver inhibit transistors force a safe output when `PL=NL=1`. Both revisions use generic NPN/PNP candidate models and provisional resistor values; Rev.B must pass DC, N/Z/P transient, temperature, resistor-tolerance, beta Monte Carlo, fault-current, and physical tests before entering the 10-trit replication stage.

`TRIT_STATE_ERROR` remains asserted for `PL=NL=1` while the hardware inhibit forces the electrical output toward Z. `OE` is a static channel enable and must not be wired directly to `VALID` or `O_FULL`; this prevents a level-sensitive destination `CAP` window from seeing a data transition when `VALID` falls after `φT`.

CELL-02 handles binary `VALID/FULL/READY` separately; the handshake state machine is not mixed into the first-revision CELL-01 analog data plane.
