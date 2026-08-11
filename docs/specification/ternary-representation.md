# Ternary Representation

The physical data levels are:

| trit | Symbol | Level |
|---:|---|---:|
| -1 | N | -3 V |
| 0 | Z | 0 V |
| +1 | P | +3 V |

The valid input windows are `Vin < -1.5 V -> N`, `-1.5 V <= Vin <= +1.5 V -> Z`, and `Vin > +1.5 V -> P`. Internally, mutually exclusive P/N rails are used: `00=Z`, `10=P`, `01=N`, and `11=invalid`.
