# System Controller

## Operating Modes

```text
RESET -> CONFIG -> ARM -> RUN -> HALT
                         \-> ERROR
```

`RESET` clears `FULL`, `VALID`, `PENDING`, error latches, and incomplete ASN transactions; `CONFIG` writes CTN operations, CTN2 constants/initial values, and the ASN image; `ARM` loads initial `DELAY` tokens and checks the error lines; `RUN` enables `φT/φX`; `HALT` or `ERROR` disables later phases and preserves the state.

## Watchdog

Only a completed link transfer, a node commit during `φX`, an ASN state change, or a response handshake counts as `PROGRESS`. If tokens, pending outputs, or incomplete transactions exist and no progress occurs for 4096 complete cycles, latch `DEADLOCK_SUSPECT`. `WAIT_EXTERNAL` pauses the count while a panel program legitimately waits for human input.

## Error Freeze

Error lines include `ARITH_ERROR`, `TRIT_STATE_ERROR`, `CONTROL_FORMAT_ERROR`, `ADDRESS_FORMAT_ERROR`, `MERGE_CONFLICT`, `ASN_ERROR`, `DEADLOCK_SUSPECT`, and `CLOCK_FAULT`. Errors freeze the system after the current `φT` or `φX` completes rather than cutting off a narrow pulse midway.
