# CTN0 ALU

`ADD` uses a 10-stage balanced-ternary ripple full adder with a Z carry-in at the least significant position. A non-zero carry from the most significant position sets `ARITH_ERROR`; the low 10-trit output is still retained and the system freezes after the phase.

`SUB` swaps the P/N rails of B and reuses the adder. `TMIN/TMAX` operate trit by trit and do not compare the magnitude of the complete 10-trit integer. `CMP` searches from the most significant trit to the least significant trit for the first difference and outputs `DATA[9:1]=Z`, `DATA[0]=N/Z/P`.
