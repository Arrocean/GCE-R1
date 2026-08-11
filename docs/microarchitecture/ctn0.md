# CTN0 Arithmetic Node

CTN0 provides two inputs, `A` and `B`, and one output, `O`; each port is a 10-trit holding plus `VALID/READY`. Internal state consists of `A_HOLD/A_FULL`, `B_HOLD/B_FULL`, `O_HOLD/O_FULL`, and an OP configuration register.

```text
EXEC0 = A_FULL AND B_FULL AND NOT O_FULL
```

When `EXEC0=1` during `φX`, CTN0 computes the result for OP, writes `O_HOLD`, sets `O_FULL`, and clears `A_FULL/B_FULL`. R1 does not consume an old O and write a new O directly in the same `φX`; the downstream node must receive the old O during `φT` first.

`ADD/SUB` set `ARITH_ERROR` when the most significant carry is non-Z. `TMIN/TMAX` operate trit by trit; `CMP` compares integer magnitude from `DATA[9]` through `DATA[0]` and outputs a canonical condition token.
