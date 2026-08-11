# Control Signals

Control signals are binary `0 V/+5 V` and are not part of the ternary data interface.

| Signal | Source | Function |
|---|---|---|
| `φT`, `φX` | System controller | Non-overlapping transfer/execute pulses |
| `RESET` | System controller | Clear runtime state |
| `STEP` | Panel | Produce one complete cycle |
| `VALID` | Source | The source holding contains a token |
| `READY` | Destination | The destination holding can accept a token |
| `OE` | Static channel configuration | Enable the ternary output driver; independent of `VALID` |
| `CAP` | CELL-02 transfer event | Capture DATA only for `TRANSFER` during `φT` |
| `PROGRESS` | Global OR | Watchdog progress event |
| `HALT_SEEN` | HALT sink | A halt token has been received |
| `WAIT_EXTERNAL` | Panel | Pause the watchdog during a legitimate wait for human input |

`OE` must remain asserted during normal operation even when `VALID=0`. A source holding may retain its previous electrical DATA value after `O_FULL` is cleared; the value is invalid until a later `φX` commit produces a new token.
