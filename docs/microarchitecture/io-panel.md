# I/O Panel

The panel provides two input holdings, `IN0` and `IN1`, plus the `OUT`, `HALT`, and `DISCARD` sinks.

- Each input trit uses a three-position switch for N/Z/P; `LOAD` writes only when the holding is not full;
- after receiving during `φT`, `OUT` immediately reasserts `READY`; display registers use green for P, off for Z, and red for N;
- after receiving a token, `HALT` completes the current `φT`, latches `DONE`, and disables later `φX` phases and the clock;
- `DISCARD` is always ready for unused sources and intentionally discarded outputs;
- `CLEAR` clears only the OUT display and does not undo a completed handshake.
