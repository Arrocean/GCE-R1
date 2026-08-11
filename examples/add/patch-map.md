# ADD Example Patch Map

| Source port | Destination port | Description |
|---|---|---|
| `IN0.OUT` | `CTN0.A` | First addend |
| `IN1.OUT` | `CTN0.B` | Second addend |
| `CTN0.O` | `CTN1.A` | Addition result |
| `CTN1.O` | `CTN2.A` | Negation input |
| `CTN2.O0` | `OUT.IN` | Result display |
| `CTN2.O1` | `HALT.IN` | Halt trigger |

Unused CTN2 B and CTN1 B inputs, and every unused source, must connect to `DISCARD` according to the actual backplane rules or be shown during configuration review never to produce a token. A source must never connect directly to two destinations.
