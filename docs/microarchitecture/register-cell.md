# Trit Register Cell

A stored trit uses two binary latches for P and N: `00=Z`, `10=P`, `01=N`, and `11=invalid`. A write must exclusively set one latch or reset both latches at once; an invalid state feeds into `TRIT_STATE_ERROR`.
