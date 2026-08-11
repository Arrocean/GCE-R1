# Hardware Verification Entry Point

This directory records hardware verification material only and does not contain runtime software models.

Verification order:

1. CELL-01 single trit: DC operating points and N/Z/P transients;
2. CELL-01: temperature, resistor-tolerance, and transistor-beta Monte Carlo;
3. CELL-01 physical board: hold, load, levels, P/N interlock, and worst-case switching;
4. CELL-02: `VALID/FULL/READY` blocking, recovery, reset, and single stepping;
5. Ten CELL-01 instances in parallel: complete 10-trit link and backplane load.

CELL-01 acceptance conditions and candidate netlists are described in `docs/circuits/cell-01.md`, `circuits/spice/cells/cell01_revA/README.md`, and `circuits/spice/cells/cell01_revB/README.md`. No SPICE or physical test is currently claimed to have passed.
