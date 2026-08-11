# Control Signals

Control signals are binary `0 V/+5 V` and are not part of the ternary data interface.

| Signal | Source | Function |
|---|---|---|
| `φT`, `φX` | System controller | Non-overlapping transfer/execute pulses |
| `RESET` | System controller | Clear runtime state |
| `STEP` | Panel | Produce one complete cycle |
| `VALID` | Source | The source holding contains a token |
| `READY` | Destination | The destination holding can accept a token |
| `PROGRESS` | Global OR | Watchdog progress event |
| `HALT_SEEN` | HALT sink | A halt token has been received |
| `WAIT_EXTERNAL` | Panel | Pause the watchdog during a legitimate wait for human input |
