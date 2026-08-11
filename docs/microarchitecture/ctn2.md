# CTN2 Flow-Control and State Node

Each CTN2 configuration implements one actor function and does not switch operations at runtime.

## `FORK2`

One input token must appear exactly once at each output. The node uses shared `DATA_REG` and `PENDING0/PENDING1` to retain incomplete outputs. It accepts a new input only after both pending bits clear; the first revision does not replace the last pending output in the same `φT`, so a one-cycle bubble may occur.

## `SWITCH`

A is data and B is a canonical condition token that must satisfy `B[9:1]=Z`. According to the configured `NEG/ZERO/POS` predicate, the token enters O0 or O1; the unselected output does not assert `VALID`. The data register must not change before the selected output handshakes.

## `MERGE_EXCL`

The two inputs must be provably mutually exclusive. Capture the active input when only one is valid; if both are valid in the same `φT`, deassert `READY` on both sides, retain both tokens, and latch `MERGE_CONFLICT`.

## `DELAY` and `CONST_TRIG`

`DELAY` loads an initial token during `ARM` and permits `POP` and `PUSH` to occur together, directly replacing its state. `CONST_TRIG` does not generate constants continuously on its own; each trigger token produces exactly one configured constant.
