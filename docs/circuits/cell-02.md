# CELL-02 VALID/FULL/READY Control Cell

CELL-02 is an independent binary control standard cell and does not decode `-3/0/+3 V` data. It should provide a one-deep source holding, a one-deep destination holding, and `φT` capture control:

```text
O_VALID = O_FULL
I_READY = NOT I_FULL
TRANSFER = O_VALID AND I_READY
```

During `φT`, when TRANSFER is true, the destination captures ten data lines and sets `I_FULL`, while the source clears `O_FULL`. Source data must remain stable until transfer. The first-revision CELL-02 gate-level and transistor-level topology is not frozen; this file must not be treated as a completed netlist.

## `FULL1` primitive

The first binary building block is a one-bit `FULL1` latch:

```text
SET   -> FULL=1
CLR   -> FULL=0
RESET -> FULL=0
EMPTY = NOT FULL
```

CELL-02 uses one `FULL1` for the source `O_FULL` and one for the destination `I_FULL`. The event equations are:

```text
TRANSFER = φT AND O_FULL AND NOT I_FULL
O_CLEAR  = TRANSFER
I_SET    = TRANSFER
CAP      = TRANSFER
O_SET    = φX AND PRODUCE
I_CLEAR  = φX AND CONSUME
```

The non-overlap requirement for `φT` and `φX` prevents normal operation from asserting SET and CLR on the same `FULL1` latch at once. Reset has priority during `RESET` and must clear both latches.
