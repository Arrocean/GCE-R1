# Routing and Handshake

A general link contains 10 DATA wires, one source-to-destination `VALID`, and one destination-to-source `READY`. While `VALID=1` and no handshake has completed, the source must keep DATA unchanged; `READY=1` means that the destination can accept one token.

The passive patch board provides point-to-point connections only and no electronic fan-out. Each source may connect to at most one destination; two destinations require CTN2 `FORK2`. Unused sources connect to `DISCARD`, otherwise they may wait forever for `READY`.

## `OE` Is Not `VALID`

`OE` is a static channel-enable signal for the ternary output driver. It must not be wired directly to `VALID` or `O_FULL`. Normal operation keeps `OE=1`; `VALID=O_FULL` only declares whether the held DATA is meaningful.

After a `φT` transfer clears `O_FULL`, the source data latch may continue driving the previous ternary value until the next `φX` write. This is intentional: a level-sensitive destination capture window must not see DATA return to Z merely because `VALID` fell.

For CELL-02, the capture event is explicitly phase-qualified:

```text
TRANSFER = φT AND O_FULL AND NOT I_FULL
O_CLEAR  = TRANSFER
I_SET    = TRANSFER
CAP      = TRANSFER
```

`CAP` is not a level copy of `VALID`. `φT` and `φX` are non-overlapping, so source clearing and destination capture cannot race with actor consumption or production.
