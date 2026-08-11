# Execution Model

Each complete cycle consists of two non-overlapping narrow pulses:

1. `φT` (Transfer): every link with `VALID && READY` completes one token transfer. The destination latches the data and sets `FULL`; the source clears its output occupancy.
2. Wait for combinational logic to settle.
3. `φX` (Execute): actors with complete inputs and available output space commit their results and clear consumed inputs.

The controller does not issue execution commands one by one. Local conditions such as `A_FULL && B_FULL && !O_FULL` determine whether a node commits during `φX`.

## Holding Invariants

- When output `FULL=1` and the output has not transferred, the data must remain unchanged;
- when input `FULL=1`, the destination asserts `READY=0`;
- backpressure must not lose or duplicate tokens;
- `φT` does not execute actors, and `φX` does not retransmit the same output;
- errors freeze the system after the phase completes, avoiding a partially written state.

This timing is a design constraint for the hardware controller and node state machines. Software tools are outside the scope of the current hardware-design repository deliverable.
