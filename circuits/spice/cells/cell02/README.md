# CELL-02 Rev.A Plan

CELL-02 handles the `VALID/FULL/READY` state for one 10-trit channel and does not include the analog ternary receiver or output driver. Its external timing interface is frozen by `docs/circuits/cell-02.md`; the transistor-level topology, gate count, and SPICE netlist are not complete.

Do not start the CELL-02 PCB until CELL-01 completes the following items: three-state voltage windows, P/N interlock, CAP hold, actual loading, and worst-case switching from P to N.

The next physical sub-step is `FULL1`, followed by a gate-level CELL-02 and then a transistor-level SPICE candidate. `CAP` must be generated from the phase-qualified `TRANSFER` event, while `OE` remains a static output-driver enable and is never derived directly from `VALID`.
