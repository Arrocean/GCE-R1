# Architecture Overview

GCE-R1 is a fully ternary, three-node heterogeneous, synchronous elastic dataflow coarse-grained array with static physical routing and near-memory computation.

| Node | Fixed capabilities |
|---|---|
| CTN0 | `ADD`, `SUB`, `TMIN`, `TMAX`, `CMP` |
| CTN1 | `NEG`, `PASS`, `SHL`, `SHR`, `MEM_READ`, `MEM_WRITE`, `MEM_NEG` |
| CTN2 | `FORK2`, `SWITCH`, `MERGE_EXCL`, `DELAY`, `CONST_TRIG` |
| ASN-C | `READ_ROW`, `WRITE_ROW`, `ROW_NEG` |

Data tokens contain 10 trits. A general link contains 10 ternary wires plus `VALID` and `READY`. The system has no program counter, instruction register, or runtime electronic router; a program consists of node configuration, passive patching, initial tokens, and an ASN image.

CELL-01 covers RX, P/N HOLD, and TX for one ternary data line. A 10-trit link uses ten CELL-01 instances in parallel, with an independent CELL-02 handling binary handshake control. The transistor-level implementation still requires SPICE and physical validation.
