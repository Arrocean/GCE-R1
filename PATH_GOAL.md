```
gce-r1/
|-- README.md
|-- README.zh_CN.md
|-- LICENSE
|-- CHANGELOG.md
|-- CONTRIBUTING.md
|-- CONTRIBUTING.zh_CN.md
|
|-- docs/
|   |-- architecture/
|   |   |-- overview.md
|   |   |-- design-goals.md
|   |   |-- terminology.md
|   |   |-- dataflow-model.md
|   |   |-- memory-model.md
|   |   |-- execution-model.md
|   |   `-- limitations.md
|
|   |-- specification/
|   |   |-- ternary-representation.md
|   |   |-- data-types.md
|   |   |-- instruction-format.md
|   |   |-- token-format.md
|   |   |-- routing-protocol.md
|   |   |-- timing.md
|   |   `-- electrical-spec.md
|
|   |-- microarchitecture/
|   |   |-- processing-element.md
|   |   |-- alu.md
|   |   |-- register-cell.md
|   |   |-- router.md
|   |   |-- memory-node.md
|   |   |-- scheduler.md
|   |   `-- clock-reset.md
|
|   |-- circuits/
|   |   |-- ternary-logic.md
|   |   |-- transistor-model.md
|   |   |-- inverter.md
|   |   |-- gates.md
|   |   |-- mux.md
|   |   |-- latch.md
|   |   `-- arithmetic.md
|
|   |-- diagrams/
|   |   |-- architecture/
|   |   |-- microarchitecture/
|   |   |-- circuits/
|   |   `-- timing/
|
|   `-- decisions/
|       |-- 0001-balanced-ternary.md
|       |-- 0002-dataflow-architecture.md
|       `-- 0003-static-routing.md
|
|-- rtl/
|   |-- core/
|   |-- alu/
|   |-- memory/
|   |-- interconnect/
|   `-- common/
|
|-- simulation/
|   |-- rtl/
|   |-- architecture/
|   |-- workloads/
|   `-- results/
|
|-- circuits/
|   |-- spice/
|   |   |-- models/
|   |   |-- cells/
|   |   |-- alu/
|   |   `-- memory/
|
|   `-- schematics/
|       |-- logic/
|       |-- arithmetic/
|       `-- storage/
|
|-- fpga/
|   |-- boards/
|   |-- constraints/
|   `-- scripts/
|
|-- verification/
|   |-- spice/
|   |-- standard-cells/
|   |-- hardware/
|   |-- vectors/
|   `-- reports/
|
|-- tools/
|   |-- assembler/
|   |-- simulator/
|   |-- graph-compiler/
|   `-- scripts/
|
|-- examples/
|   |-- add/
|   |-- fibonacci/
|   `-- matrix/
|
`-- references/
    |-- papers.md
    |-- books.md
    `-- related-projects.md
```

Current implementation priorities:

1. `circuits/spice/cells/cell01_revA/`: external CELL-01 Rev.A design archive;
2. `circuits/spice/cells/cell01_revB/`: active CELL-01 TX/interlock candidate, testbench, and acceptance checklist;
3. `docs/`: frozen architecture, interfaces, electrical constraints, device budget, and verification plan;
4. `verification/`: SPICE, standard-cell, and physical-board verification records;
5. `circuits/spice/cells/cell02/`, complete CTN/ASN PCBs, and hardware test material will proceed after CELL-01 acceptance.

The `fpga/`, `rtl/`, and tool directories are not part of the current discrete-transistor board deliverable and should be enabled only if future hardware verification requires them.
