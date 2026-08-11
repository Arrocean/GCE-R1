# ASN-C Memory Node

ASN-C has a capacity of `9 rows x 9 trits`, with separate read and write paths, one `ROW_BUF`, and a local state machine. Only one transaction is allowed at a time.

## State Machine

```text
IDLE -> READ_CAPTURE -> RESP
IDLE -> WRITE_COMMIT -> RESP
IDLE -> READ_CAPTURE -> WRITE_COMMIT -> RESP   (ROW_NEG)
```

During `φT` in `IDLE`, the node accepts a request and latches OP, SRC, DST, and WDATA. `READ_CAPTURE` reads the source row's P/N state into `ROW_BUF`; `WRITE_COMMIT` writes `ROW_BUF` to the target row, swapping P/N first for `ROW_NEG`. `RESP` holds the response until a `φT` with `RESP_VALID && RESP_READY` completes.

## Response Status

```text
00 SUCCESS
01 ADDRESS_FORMAT_OR_TRIT_ERROR
10 WIDTH_ERROR (G != Z on WRITE_ROW)
11 RESERVED_OPERATION_OR_INTERNAL_ERROR
```

`ROW_NEG` with identical source and target rows must use `ROW_BUF`; direct combinational feedback is forbidden.
