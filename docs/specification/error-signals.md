# Error Signals

| Error | Trigger | Freeze point |
|---|---|---|
| `ARITH_ERROR` | Non-zero carry from the most significant ADD/SUB position or loss of a non-zero most significant trit in SHL | After the current `φX` |
| `TRIT_STATE_ERROR` | Both P/N rails are 1 | After the current phase |
| `CONTROL_FORMAT_ERROR` | Invalid SWITCH condition-token format | After the current `φX` |
| `ADDRESS_FORMAT_ERROR` | Non-Z address upper trits or an invalid internal trit | After the request/response phase |
| `MERGE_CONFLICT` | Both MERGE_EXCL inputs are valid at once | After the current `φT` |
| `ASN_ERROR` | ASN reserved operation, invalid state, or transaction error | After the current transaction phase |
| `DEADLOCK_SUSPECT` | No progress for 4096 cycles while the system has active state | At the end of the cycle |
| `CLOCK_FAULT` | `φT/φX` overlap, omission, or phase timeout | When detected by the controller |
