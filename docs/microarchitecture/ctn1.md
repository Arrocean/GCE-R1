# CTN1 Conversion and Memory Node

## Ports

CTN1 has three general 10-trit ports, `A/B/O`, plus dedicated ASN request and response ports. All ports use holding plus `VALID/READY`.

```text
REQ:  REQ_VALID, REQ_READY, REQ_OP, REQ_SRC, REQ_DST, REQ_WDATA[9:0]
RESP: RESP_VALID, RESP_READY, RESP_DATA[9:0], RESP_STATUS[1:0]
```

CTN1 does not accept another set of memory operands during `WAIT_RESP`. Completing request transfer clears only `REQ_FULL`; it must not return CTN1 to `IDLE` early.

## Pure Conversion Operations

| Operation | Semantics | Error condition |
|---|---|---|
| `NEG` | P/N swap for 10 trits | No overflow |
| `PASS` | Copy A unchanged to O | None |
| `SHL` | `O[9:1]=A[8:0]`, `O[0]=Z` | Set `ARITH_ERROR` when `A[9] != Z` |
| `SHR` | `O[9]=Z`, `O[8:0]=A[9:1]` | Discards `A[0]` without reporting a remainder |

## Memory Operations

For `MEM_READ`, A is an address token; for `MEM_WRITE`, A is data and B is an address; for `MEM_NEG`, A and B are the source and target row addresses. Address tokens must satisfy `DATA[9:2]=Z`, with the two low trits decoded as `N=0/Z=1/P=2`. The write-data guard trit `G=DATA[9]` must be Z.

After ASN accepts a request, CTN1 waits for the response. Successful `MEM_WRITE` and `MEM_NEG` operations produce an all-Z ACK token; `MEM_READ` produces a data token with `G=Z`. Until the response handshake completes, both CTN1 and ASN-C must keep response data and status unchanged.
