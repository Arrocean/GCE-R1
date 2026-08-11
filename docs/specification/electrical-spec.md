# Electrical Specification

The supply rails are `+5 V`, `0 V`, `-5 V`, `+3 V`, and `-3 V`. Control signals use `0/+5 V`, while the data path uses `-3/0/+3 V`. Each supply rail requires local 100 nF decoupling, and each positive/negative supply pair should add 10--47 uF of bulk storage.

CELL-01 Rev.A target windows include: receiver thresholds at `+-1.5 V`, P/N output of at least `+-2.6 V` into a 100 kOhm load, absolute Z output no greater than 0.25 V, and at least 1 second of hold with `CAP=0`. These are acceptance targets, not measured results.
