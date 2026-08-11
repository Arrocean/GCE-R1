# Routing and Handshake

A general link contains 10 DATA wires, one source-to-destination `VALID`, and one destination-to-source `READY`. While `VALID=1` and no handshake has completed, the source must keep DATA unchanged; `READY=1` means that the destination can accept one token.

The passive patch board provides point-to-point connections only and no electronic fan-out. Each source may connect to at most one destination; two destinations require CTN2 `FORK2`. Unused sources connect to `DISCARD`, otherwise they may wait forever for `READY`.
