# ASN-C Interface

Requests are driven by CTN1:

```text
REQ_VALID, REQ_READY
REQ_OP[1:0]       READ / WRITE / ROW_NEG / RESERVED
REQ_SRC[1:0]      Ternary address trits
REQ_DST[1:0]      Ternary address trits
REQ_WDATA[9:0]    Complete write data
```

Responses are driven by ASN-C:

```text
RESP_VALID, RESP_READY
RESP_DATA[9:0]
RESP_STATUS[1:0]
```

Requests and responses have independent holdings. `REQ_VALID && REQ_READY` or `RESP_VALID && RESP_READY` completes a transaction only during `φT`. ASN-C does not accept a second incomplete request.
