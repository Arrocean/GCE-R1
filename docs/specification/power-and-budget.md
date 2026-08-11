# Power and Device Budget

Board supplies are `+5 V/0 V/-5 V/+3 V/-3 V`. The recommended source is an isolated low-voltage `+-9 V` or `12-0-12 V` input, regulated into logic and data supplies with Zener diodes, series-pass transistors, and current-limiting resistors. Logic boards must not handle mains voltage directly.

| Module | Target transistor count |
|---|---:|
| CTN0 | 1000--1350 |
| CTN1 | 500--750 |
| CTN2 | 450--700 |
| ASN-C | 1250--1650 |
| I/O and general-link peripherals | 350--550 |
| System control, clock, error, and debug | 350--550 |
| Target total | 3900--5550 |

The PCB release gate is an actual BOM of no more than 5700 transistors; 5701--6000 requires review; more than 6000 blocks release. Handshake, error latches, reset, and state observation must not be cut.
