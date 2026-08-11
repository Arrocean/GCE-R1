# ADR 0001: Use Balanced Ternary

Status: Accepted

Each physical trit takes `N=-1`, `Z=0`, or `P=+1`. A 10-trit value is interpreted as `sum(x_i * 3^i)`. Internal P/N rails make ternary states observable in discrete BJT logic and allow the invalid `P=N=1` state to be detected.
