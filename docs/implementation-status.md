# Implementation Status

| Item | Status | Notes |
|---|---|---|
| Architecture and external interfaces | Organized | Split into `docs/` according to the frozen design |
| CELL-01 Rev.A material | Archived | SPICE, LaTeX, PDF, and documentation are in the repository |
| CELL-01 SPICE acceptance | Not validated | `ngspice` is unavailable in the current environment, and the original netlist is marked as a candidate topology |
| CELL-02 | Interface defined | Transistor-level topology and physical board are not complete |
| CTN0/CTN1/CTN2 | Architecture defined | Transistor-level implementations and PCBs are not complete |
| ASN-C | Architecture defined | The 9x9 array circuit and PCB are not complete |
| System control/I/O | Interface defined | Clock, error, scan-chain, and panel circuits are not complete |
| Complete machine | Not started | Must progress incrementally through the verification stages |

"Organized" or "defined" does not mean that transistor-level hardware has been built or passed testing.
