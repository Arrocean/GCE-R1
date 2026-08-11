# SPICE Material

Current archives:

- `cells/cell01_revA/`: CELL-01 Rev.A candidate netlist, schematic source, PDF, and original documentation;
- `cells/cell01_revB/`: CELL-01 Rev.B candidate TX revision, interlock netlist, testbench, and acceptance checklist;
- `models/gce_r1_candidate_models.lib`: candidate model copy for future independent testbenches.

Rev.A is retained as design history. Rev.B addresses the negative-driver bias fault and adds hard P/N output inhibits, but it is also a candidate topology. Neither revision represents an acceptance result. Formal results belong in `verification/spice/` and must record simulator version, device model, temperature, tolerance, and load.
