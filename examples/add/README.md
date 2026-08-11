# First Complete-Machine Program: ADD, NEG, FORK, HALT

This is the first complete-machine verification program defined by the frozen design. It does not access ASN-C or use conditional branching.

```text
IN0 --+
      +-> CTN0.ADD -> CTN1.NEG -> CTN2.FORK2 -+-> OUT
IN1 --+                                         +-> HALT
```

Given two 10-trit values `A` and `B`, OUT should display `-(A+B)`. The same result token must reach OUT and HALT separately; the system freezes immediately after HALT completes reception.

## Fixed Configuration

| Resource | Configuration |
|---|---|
| CTN0 | `ADD` |
| CTN1 | `NEG` |
| CTN2 | `FORK2` |
| ASN-C | Unconnected and unused |

## Acceptance Focus

- `LOAD` is disabled when the IN0/IN1 holdings are full;
- upstream holdings remain stable when ADD and NEG outputs are backpressured;
- FORK2 loses or duplicates nothing when its two outputs are delayed independently;
- residual state after HALT reception remains scannable;
- no Y-shaped wire split is used; all fan-out comes from CTN2.
