# GCE-R1

GCE-R1 is a fully ternary, three-node heterogeneous experimental computer based on a synchronous elastic dataflow architecture. The project currently follows the frozen interfaces in *GCE-R1 Complete Design v1.0* and focuses on validating:

- the `-3 V / 0 V / +3 V` ternary data path;
- `VALID/READY` synchronous elastic links;
- the two-phase `φT` transfer and `φX` execute cycle model;
- the CTN0 arithmetic, CTN1 conversion/memory, and CTN2 flow-control nodes;
- the ASN-C `9 x 9` ternary memory and `ROW_NEG` near-memory operation.

The first stage starts with a single-trit standard cell. CELL-01 Rev.A in `circuits/spice/cells/cell01_revA/` is a candidate transistor-level topology. It has not passed SPICE or physical validation and must not be treated as production circuitry.

## Documentation

See `docs/` for the architecture, interfaces, electrical constraints, device budget, and verification boundaries. SPICE candidates are in `circuits/spice/`; CELL-01 Rev.A history and the Rev.B candidate are archived in `circuits/spice/cells/cell01_revA/` and `circuits/spice/cells/cell01_revB/`.

Chinese documentation: [README.zh_CN.md](README.zh_CN.md). Chinese contribution guide: [CONTRIBUTING.zh_CN.md](CONTRIBUTING.zh_CN.md).

## Current Stage

1. CELL-01 Rev.A: preserved as the original candidate topology;
2. CELL-01 Rev.B: candidate `TRIT_TX` revision with `VN3` negative control and hard P/N inhibit;
3. Next: Rev.B SPICE acceptance sweeps, then `FULL1` and CELL-02 design.

This project does not promise a modern operating system, binary ISA, dynamic scheduling, or MHz-class performance. 6000 transistors is the absolute limit of the frozen architecture.
