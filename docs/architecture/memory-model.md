# Memory Model

ASN-C is a `9 rows x 9 trits` `1R+1W` memory that permits only one transaction at a time. CTN1 issues all runtime memory requests.

Address tokens must satisfy `DATA[9:2]=Z`. The two low trits map from physical levels to an unsigned ternary digit: `N -> 0`, `Z -> 1`, `P -> 2`, giving an address range of 0 through 8. The write token's guard trit `G=DATA[9]` must be `Z`.

`ROW_NEG` first reads the source row into `ROW_BUF`, then swaps the P/N rails before writing the target row. This permits the source and target rows to be identical without feedback contention.
